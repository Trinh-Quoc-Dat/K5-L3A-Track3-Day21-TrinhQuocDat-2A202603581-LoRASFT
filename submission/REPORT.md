# LAB 21 — Báo cáo cá nhân

**Trịnh Quốc Đạt — 2A202603581 — L3A.** Repo: `K5-L3A-Track3-Day21-TrinhQuocDat-2A202603581-LoRASFT` · Đường LogiX · Model `Qwen/Qwen3-0.6B` · RTX 3060 Laptop GPU 6 GB · Adapter **live**, tự train. Thành viên và đóng góp: [TEAM.md](../TEAM.md). Công cụ AI đã dùng: ChatGPT (đọc mã, xử lý môi trường, hỗ trợ viết báo cáo). Link adapter: [n21-lora-adapter.zip](https://drive.google.com/file/d/1Rydfrh-tEgFnbKQO6_gYqdJfWg7J2PbJ/view?usp=drivesdk). GGUF: [Q8_0](https://drive.google.com/file/d/1gUkXDqijda1_wPcTJi0PrHHk4uYrU6do/view?usp=drive_link), [Q4_K_M](https://drive.google.com/file/d/1Cd6uPxn1OoQxoafapiD2KcpHDPz2xi9Q/view?usp=drive_link). [Thư mục Drive](https://drive.google.com/drive/folders/14HtyS8yt9MzG2xXu9txtoqdcXEXwIyeB).

## 1 — Mask audit

Dòng A-0002, quyết định 3/4: **37/1.194 token (3,1%)** mang loss, chỉ gồm tool call `assign_vehicle` cuối và `<|im_end|>`. Context trước đó và tool result không mang loss: kết quả công cụ là quan sát từ môi trường, không phải lời model cần tự tạo. Mode `everything` tính loss trên cả 1.194 token, gồm cả tool result; inference prompt là prefix của dòng train khi tách một dòng cho mỗi quyết định. Xem `submission/mask_audit.md` và `results/mask_audit.json`.

## 2 — Dữ liệu và train

Pool 1.058 trajectory → 782 verdict PASS → 727 sau khử trùng; contract tool sinh **1.040 dòng quyết định** từ task train, được kiểm tra không trùng dev `task_id` (360 train / 60 dev cho mỗi contract). LoRA `r=16`, `alpha=32`, dropout 0,05, `all-linear`, learning rate `2e-4`, 1 epoch, effective batch 8, batch thiết bị 1, seed 21, bf16; **10.092.544 tham số train**, 130 optimizer step, **1.069,3 giây (17,8 phút)**. Loss train từ 0,6803 ở step 5 còn 0,0056 ở step 130; nó không chứng minh model giải đúng task dev.

## 3 — Base vs adapted, cùng 20 dev task IDs mỗi contract, k=3

| Run | Prompt | pass^k | Token / lượt PASS | Nhãn |
|---|---|---:|---:|---|
| Base tốt nhất (tool) | few (4 ví dụ train) | **0,40** | **10.069** | live |
| Adapted (tool) | zero | **1,00** | **3.052** | live |
| Regression SQL, base → adapted | few → few | **0,10 → 0,40** | 1.781 → 1.177 | live |

Base tool zero-shot đạt pass^k 0,15 nên few-shot là baseline mạnh nhất trong hai prompt đã thử. Adapter thắng baseline đó **0,60 điểm pass^k** trên slice đo này; SQL là contract không train và **không giảm** trong cùng phép đo, mà tăng 0,30. Token/lượt PASS tính cả các lượt thất bại. Chi tiết từng trial và mẫu lỗi ở `results/base-*.json`, `results/adapted-*.json`; phép tổng hợp ở `results/compare.json`.

Giá trị pass^k trong JSON lần lượt là `0.40` (base tốt nhất) và `1.00` (adapted).

## 4 — Export

| File | Dung lượng (MB) | pass^k | pass^1 |
|---|---:|---:|---:|
| Adapted HF trước export | — | **1,00** | 1,00 |
| `n21-f16.gguf` | 1.198,2 | **1,00** | 1,00 |
| `n21-Q8_0.gguf` | 639,4 | **1,00** | 1,00 |
| `n21-Q4_K_M.gguf` | 396,7 | **0,90** | 0,9667 |

Merge → GGUF f16 → Q8_0/Q4_K_M → chạy lại cùng 20 task IDs, k=3 qua `llama-server --jinja` (CPU). Chat template được lưu trong GGUF và tham số `enable_thinking=false` được gửi; `results/export.json` xác nhận `same_task_ids=true`. F16 và Q8_0 không mất điểm trên slice này, còn Q4_K_M giảm 0,10 pass^k so với HF, nên không thể xem mọi bản lượng tử là tương đương.

## 5 — Điều chưa chắc

Phép so sánh chỉ dùng **20/60 dev task mỗi contract**, k=3, một seed train trên một máy; chưa xác lập độ ổn định trên toàn bộ dev hoặc máy khác. HF được đánh giá trên GPU, GGUF được chạy trên CPU với cùng task IDs và prompt; thời gian chạy không phải thước đo trực tiếp giữa hai backend. Adapter và hai bản GGUF đã được tải lên Google Drive, quyền xem bằng liên kết ở thư mục. Chưa xác nhận đã nộp link repo lên LMS.
