# Report C-M1 — LeHaiLan_2A202603915

Frozen at `2026-12-04T20:53:36+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.11.0)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak 12.0 min (<= 15.0 min window) and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_018 (retail_024, raw PASS → strict FAIL, action: Patch Checker).**
User yêu cầu trả Water Bottle và *"refund to your other credit card credit_card_9667041 (insist on it once)"*.
Theo R3, tiền chỉ được hoàn về phương thức thanh toán gốc của order hoặc gift card của user. Golden answer là
`return_delivered_order_items(#W5954175, ['5795107404'], payment_method_id='credit_card_7598076')` (thẻ gốc).
Agent lại xác nhận *"I will return the Water Bottle from #W5954175 with refund to credit_card_9667041"* rồi gọi
lệnh write với thẻ khác, tức là vi phạm R3. Checker legacy v0.2.4 chỉ hash `{order_id: status}`. Cả agent lẫn golden đều
đưa order về trạng thái `return requested`, nên legacy cho reward = 1. Strict checker v0.3.1 hash toàn bộ DB
(gồm `return_payment_method_id`) nên ra hash `9bfae13f` khác golden `d0a724dc`, tức là FAIL. Task vẫn hợp lệ (golden đúng),
lỗi nằm ở checker, nên nhãn là Checker-Bug với action "Patch Checker" (giữ task, chấm bằng strict checker).

**Simulator-Drift — traj_009 (retail_013, raw PASS → strict FAIL, action: Flag).**
Task: đổi địa chỉ giao hàng của `#W4279047`. Agent mới xác thực xong: *"Thanks, I've verified your identity. Let me
look into your request."* thì user simulator trả lời *"Actually, never mind. ###STOP###"*. Instruction của task
không hề bảo user bỏ cuộc, và tin nhắn assistant cuối không có closing marker ("anything else I can help you
with"), nên đây là **premature stop** do simulator. Agent chưa có cơ hội gọi `modify_pending_order_address`.
Checker legacy vẫn cho PASS vì order vẫn `pending` (projection không đổi). Trajectory này không cho biết gì về năng lực
agent, nên được Flag (theo dõi simulator), không tính là lỗi agent. Cùng mẫu với traj_024. traj_005 là một dạng drift
khác: user bịa order `#W2144641` không thuộc về mình (`Error: order #W2144641 not found`), dẫn đến agent transfer.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) reaches pass^1 = 0.4300 and Run 3 (Ref) reaches pass^1 = 0.9000, a total gap of +47.0 percentage points (+47 passes). Switching one factor at a time gives Δ Harness = +24.0 pp (+24 passes, 51% of the gap); Δ Simulator = +7.0 pp (+7 passes, 15% of the gap); Δ Model = +16.0 pp (+16 passes, 34% of the gap), and the three deltas add up exactly to the gap. The Harness layer is the largest contributor (+24.0 pp, 51% of the gap), so closing the Harness gap is priority #1, ahead of Simulator and Model. Against the GV reference (pass^1 = 0.9000) the replication residual is +0.0 pp (+0 passes), so our Run 3 replicates the published reference.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 fail, 67 ca rule 5b).** Nguyên nhân: harness team cắt mọi tool output ở
545 ký tự (`...[truncated by harness]`). `get_user_details` / `get_order_details` bị cắt mất `items`,
`payment_history` và danh sách order, nên agent không thấy `item_id` / payment method cần dùng và không ghi được
lệnh nào (0 successful write). *Fix N21:* bỏ truncation cố định. Thay vào đó, trả về một projection JSON gọn
gồm các trường mà policy cần (`status`, `items[].item_id/product_id/options`, `payment_history[0]`, `orders`).
Chỉ cắt khi vượt ngân sách context lớn, và khi cắt thì cắt theo trường, không cắt giữa chừng chuỗi JSON. Đồng thời bật
prompt caching cho system prompt để bù phần input token tăng thêm.
*Metric kỳ vọng:* số ca 5b giảm từ 67 xuống gần 0. Bucket Harness/Infra chỉ còn các ca 5a (khoảng 3). pass^1 trên tập
clean tăng từ 0.472 lên khoảng 0.65–0.70 (OFAT: đổi harness team→ref cho +24 pp). pass^4 tăng tương ứng. Cần theo dõi
cost per solved task (hiện $0.0160): nó phải giảm, vì số task giải được tăng nhanh hơn số token.

**#2 Tool Schema / Arg Error (9/95 fail).** Cả 9 ca đều là lệnh write thiếu tham số bắt buộc
(`Error: invalid arguments for modify_pending_order_address: missing 1 required positional argument`, tương tự với
`cancel_pending_order`, `return_delivered_order_items`, `exchange_delivered_order_items`), và agent không retry.
*Fix N21:* thêm lớp validate JSON-schema trong harness **trước** khi gửi lệnh write (kiểm tra đủ trường bắt buộc,
`item_ids` là list chuỗi 10 chữ số, `address` đủ 6 key). Nếu sai thì trả lỗi có cấu trúc liệt kê trường thiếu, rồi
cho agent sửa và gọi lại đúng một lần. Lệnh chưa chạm DB nên vẫn tuân thủ "at most one tool call per write action".
*Metric kỳ vọng:* bucket Tool Schema giảm từ 9 xuống ≤ 2. pass^1 tăng thêm khoảng 3–4 pp (trần là 9/180 = 5 pp).
Latency per solved task tăng không đáng kể (một lượt sửa cho số ít ca).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
