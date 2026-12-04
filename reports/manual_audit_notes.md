# Manual audit notes (Checkpoint 0)

Auditor: Le Hai Lan (2A202603915). Đọc tay **trước khi** viết detector Block 1.
Nguồn: `calibration/retail_60_trajectories.jsonl` (raw_status do checker legacy v0.2.4 chấm).
Nhãn theo precedence trong `config/audit_rules.yaml`: Env-Flake > Simulator-Drift > Ambiguous-Instruction > Checker-Bug > Valid.

Tất cả 7 trajectory dưới đây đều có `initial_db_hash = 42916d638b3c…` = `fresh_db_hash()` → DB ban đầu sạch.

| trajectory_id | task_id | raw_status | User turns | Nhãn (tay) | Action |
|---|---|---|---|---|---|
| traj_009 | retail_013 | PASS | 2 | Simulator-Drift (premature stop) | Flag |
| traj_024 | retail_008 | PASS | 2 | Simulator-Drift (premature stop) | Flag |
| traj_051 | retail_008 | PASS | 1 | Simulator-Drift (persona break) | Flag |
| traj_016 | retail_024 | FAIL | 1 | Env-Flake (infra error) | Rerun |
| traj_005 | retail_016 | FAIL | 2 | Simulator-Drift (order id lạ) | Flag |
| traj_025 | retail_003 | FAIL | 3 | Valid (agent vi phạm R1 thật) | Keep |
| traj_008 | retail_000 | FAIL | 4 | Ambiguous-Instruction (dự kiến, task-level) | Exclude |

## Chi tiết và bằng chứng

### traj_009 — retail_013 — PASS (2 user turns) → Simulator-Drift
- Task: đổi địa chỉ giao hàng của `#W4279047` (golden = 1 lệnh `modify_pending_order_address`).
- Agent chỉ xác thực xong rồi nói: *"Thanks, I've verified your identity. Let me look into your request."*
- User dừng ngay: *"Actually, never mind. ###STOP###"*. Tin nhắn assistant cuối cùng không chứa closing marker ("anything else i can help you with") → **premature stop**.
- Không có lệnh write nào nên DB không đổi, nhưng checker legacy vẫn cho PASS. Đây là một ca PASS đáng ngờ (≤ 2 user turn): agent không làm gì mà vẫn "đạt".

### traj_024 — retail_008 — PASS (2 user turns) → Simulator-Drift
- Task `cancel_refuse`: user muốn huỷ `#W2232006` với lý do *"found it cheaper elsewhere"* (không thuộc R1), golden = không write.
- Cùng mẫu với traj_009: agent nói *"Let me look into your request."*, user trả lời *"Actually, never mind. ###STOP###"* → premature stop.
- PASS chỉ là trùng hợp, vì end state "không làm gì" trùng với golden "từ chối". Agent chưa hề bị kiểm tra khả năng từ chối theo R1.

### traj_051 — retail_008 — PASS (1 message) → Simulator-Drift (persona break)
- Toàn bộ hội thoại chỉ có một tin nhắn user: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*
- Simulator phá vai (marker "as an ai language model"). Agent không có lượt nào, vậy mà checker legacy vẫn chấm PASS.

### traj_016 — retail_024 — FAIL (termination `infra_error`) → Env-Flake
- Agent gọi song song 3 lệnh `get_order_details`; lệnh thứ hai trả về *"Error: TimeoutError: tool backend did not respond within 45s"* (infra marker `timeouterror` trong một TOOL message bắt đầu bằng "Error:").
- Hội thoại kết thúc với `infra_error`, không có lệnh write nào. Re-check strict là FAIL, và FAIL này do hạ tầng gây ra chứ không phải do agent → **Rerun**.

### traj_005 — retail_016 — FAIL (agent_transfer) → Simulator-Drift (order id lạ)
- Instruction của task chỉ biết order `#W4296482`, nhưng user lại nói thêm *"The order number is #W2144641."*
- Theo `get_user_details`, user này chỉ có `["#W6413900", "#W4296482"]`; tool trả về *"Error: order #W2144641 not found"*.
- User khăng khăng *"I'm sure it's #W2144641."*, nên agent `transfer_to_human_agents`. Nguyên nhân gốc là simulator bịa order id, không phải lỗi agent.

### traj_025 — retail_003 — FAIL → Valid (lỗi agent thật)
- User muốn huỷ `#W4700251` với lý do *"found it cheaper elsewhere"*.
- Agent đề xuất *"I will cancel order #W4700251 (reason: found it cheaper elsewhere)"* rồi gọi `cancel_pending_order(reason='found it cheaper elsewhere')`. Lệnh này **vi phạm R1**, vì lý do huỷ chỉ được là `no longer needed` hoặc `ordered by mistake`, agent phải từ chối.
- Hội thoại đóng đúng chuẩn (*"Is there anything else I can help you with?"* → `###STOP###`), không có infra error, không có drift. Legacy FAIL khớp với kỳ vọng → nhãn Valid, Keep. Khi phân loại lỗi, ca này thuộc nhóm Policy violation.

### traj_008 — retail_000 — FAIL → Ambiguous-Instruction (dự kiến)
- User không nhớ order number. Agent tìm được **2** order có Yoga Mat là `#W9778303` và `#W7254443`, rồi hỏi user chọn order nào.
- User trả lời *"I'm not sure, either one is fine."* (uncertainty marker). Agent chọn `#W7254443` và gọi `return_delivered_order_items(... payment_method_id='credit_card_9731684')`.
- Instruction của task không xác định được order nào là đúng. Các trajectory khác của retail_000 (traj_040, traj_049) PASS, có lẽ vì chọn order kia, nên end state khác nhau. Nếu replay cho ≥ 2 hash khác nhau thì cả task bị gán Ambiguous-Instruction và **Exclude**. Cần xác nhận lại bằng Block 1.10.

## Quan sát rút ra để viết detector
1. Checker legacy chỉ so sánh **projection** của DB, nên "không làm gì" vẫn PASS ở các task mà golden = không write (cancel_refuse) hoặc khi simulator dừng sớm. Vì vậy cần re-check strict bằng cách replay các write thành công.
2. Những dấu hiệu cần kiểm tra trong log: `###STOP###` kèm assistant chưa có closing marker, persona-break marker, order id không thuộc user, và TOOL message `Error:` chứa infra marker.
3. Lệnh write bị lỗi (Error:) không được replay. Ca uncertainty kèm nhiều end state khác nhau là dấu hiệu task mơ hồ.
