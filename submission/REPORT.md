# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Hoàng Phát · MSSV: 2A202603536 · Mã học viên (`--team`): `2A202603536` (`submission/race-config.json`, dòng 1)

Máy đo: CPU Apple M5, số lõi 10, RAM 16 GB, hệ điều hành macOS 27.0.1, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Nhận request, TLS, xác thực, mạng | 10 | Chi phí cố định của API gateway và mạng nội bộ |
| Đọc hồ sơ và đặc trưng khách hàng | 20 | Truy vấn feature store theo khóa chính |
| Tra vector | ≤ 25 (p99) | Khoảng 25% ngân sách; đủ cho ANN (A3) và giữ tổng luồng ≤ 100 ms |
| Mô hình chấm điểm gian lận | 25 | Suy luận mô hình trên đặc trưng + điểm hàng xóm gần nhất |
| Luật nghiệp vụ, hạn mức, quyết định | 15 | Kiểm tra danh sách đen, hạn mức, quy tắc cứng |
| Ghi log kiểm toán và dự phòng | 5 | Đẩy bất đồng bộ vào hàng đợi + biên dao động mạng |

Vì sao SLO đặt trên p99 chứ không phải trung bình: giao dịch bị chậm vẫn là một khách hàng đứng chờ ở quầy hoặc một giao dịch bị rơi sang giám sát bất đồng bộ, và các bước nối tiếp cộng đuôi trễ với nhau. Trung bình che mất đuôi. Ví dụ ở `results/ramp.csv`, `conc=16` (dòng 6) có `mean_ms=3.97` nhưng `p99_ms=10.91`, và `conc=32` (dòng 7) có `mean_ms=7.43` nhưng `p99_ms=25.11` (vượt ngưỡng 25 ms).

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, `70 119` dòng × 10 chiều): `p50 = 4.014 ms`, `p99 = 7.175 ms`. Ở quy mô này exact search đã nằm dưới 25 ms nên chưa bắt buộc ANN. Ngưỡng bắt buộc: exact là quét tuyến tính nên thời gian tăng gần như tỉ lệ thuận với số vector. Từ `p99 = 7.175 ms`, nếu tăng khoảng `25 / 7.175 ≈ 3,5` lần (~245 000 dòng cùng 10 chiều) là chạm ngưỡng 25 ms (ngoại suy tuyến tính, chưa đo); nếu số chiều tăng (như 768 chiều) ngưỡng này còn thấp hơn nữa. Ở 100 triệu giao dịch thì bắt buộc phải có index ANN.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: nằm ở `conc=8` (`qps=4230.6`, `p99_ms=4.18`, `server_cores=3.67`, dòng 5). Ở `conc=16` (dòng 6) QPS giảm xuống `4030.9` trong khi `p99_ms` tăng lên `10.91 ms` (`server_cores=3.9`), tức đã qua đầu gối; ở `conc=32` (dòng 7), `p99_ms=25.11`, vượt ngân sách 25 ms.

Kiểm `L = X * R` so với `conc` (cột `littles_L` trong `results/ramp.csv`): `conc=1` → `1.0`; `conc=2` → `2.0`; `conc=4` → `4.01`; `conc=8` → `8.0`; `conc=16` → `16.0`; `conc=32` → `32.01`; `conc=64` → `63.98`. Sai lệch tối đa 0,02 (< 0,1%), xác nhận vòng đo kín đúng định luật Little.

Số replica cho 2 000 TPS giờ cao điểm: một replica tại đầu gối (`conc=8`) đạt `4230.6 QPS` (`p99 = 4.18 ms`). Chừa 30% dư địa an toàn thì mỗi replica gánh bền vững khoảng `0,7 × 4230.6 ≈ 2961 QPS`, về thông lượng cần `2000 / 2961 ≈ 0,68 → 1` replica. Để đảm bảo chịu lỗi N+1 khi bảo trì hoặc rớt 1 node, triển khai **2 replica** (mỗi node gánh ~1 000 QPS, nằm sâu trước đầu gối).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (nguồn `results/sweep.csv`; kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | (mặc định) | 42.0 | 371.1 | 879.3 | `ef_search=20` | 0.9039 | 5929.4 |
| `pg-vchordrq` | (mặc định) | 8.0 | 394.4 | 894.5 | `probes=10` | 0.9053 | 3431.4 |
| `qd-int8` | (mặc định) | 4.0 | 1693.0 | 1026.0 | `ef=32` | 0.9033 | 8414.6 |

(Nguồn: `pg-hnsw` ở `results/sweep.csv` dòng 3; `pg-vchordrq` dòng 13; `qd-int8` dòng 18. Dung lượng đĩa `1693.0 MB` của `qd-int8` phản ánh bộ lưu trữ trên đĩa của Qdrant gồm cả vector gốc float32 để chấm lại và payload/WAL/segment.)

VectorChord so với HNSW: build `8.0 s` so với `42.0 s`, nhanh hơn `5,25` lần. Cái giá phải trả: tại mức `recall ≈ 0,905`, `pg-vchordrq` chỉ đạt `3431.4 QPS` (`p99 = 8.43 ms`) so với `5929.4 QPS` (`p99 = 2.98 ms`) của `pg-hnsw`, và dung lượng index lớn hơn (`394.4 MB` so với `371.1 MB`). VectorChord đánh đổi thông lượng truy vấn lấy tốc độ build nhanh.

`halfvec`: chưa đo thực nghiệm trong `results/sweep.csv` (chỉ chạy 3 cấu hình bắt buộc ở trên). Về cơ chế, `float16` dùng 2 byte/chiều thay vì 4 byte/chiều của `float32`, giúp giảm dung lượng lưu trữ vector và index khoảng 50%; QPS có thể tăng vì nhiều trang index nằm vừa trong bộ nhớ đệm và giảm băng thông RAM cần đọc khi tính khoảng cách.

**B2.** Ba lần chạy lại cùng một điểm (`pg-hnsw`, `ef_search=40`, `results/sweep.csv` dòng 4, 8, 9):
- `QPS`: `3921.5`, `3896.2`, `3323.4` (trung bình `3713.7`; biên độ dao động `598.1`, tức khoảng `16,1%` so với trung bình).
- `recall`: `0.9524` ở cả 3 lần chạy (dao động `0`).
- Khác biệt tối thiểu đáng tin giữa hai cấu hình: về QPS phải chênh lệch trên `~16–20%` mới vượt khỏi nhiễu đo giữa các lần chạy trên cùng máy; về recall thì ổn định hơn nhiều.

**B3.** Bảng PaySim (`results/fraud.csv`, dòng 2–16):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 7.175 |
| `hnsw` | `m=16,ef_construction=64`, `ef_search=5` | 0.4762 | 0.5003 | 0.8582 | 0.9610 | 0.363 |
| `hnsw` | `m=16,ef_construction=64`, `ef_search=10` | 0.9496 | 1.0000 | 0.8637 | 0.9761 | 0.391 |
| `hnsw` | `m=16,ef_construction=64`, `ef_search=20` | 0.9568 | 1.0000 | 0.8725 | 0.9774 | 0.378 |
| `hnsw` | `m=16,ef_construction=64`, `ef_search=40` | 0.9638 | 1.0000 | 0.8849 | 0.9784 | 0.420 |
| `hnsw` | `m=16,ef_construction=64`, `ef_search=100` | 0.9727 | 1.0000 | 0.8880 | 0.9787 | 0.806 |
| `hnsw` | `m=4,ef_construction=16`, `ef_search=5` | 0.4337 | 0.5007 | 0.8593 | 0.9554 | 0.362 |
| `hnsw` | `m=4,ef_construction=16`, `ef_search=10` | 0.8072 | 1.0000 | 0.8511 | 0.9724 | 0.378 |
| `hnsw` | `m=4,ef_construction=16`, `ef_search=20` | 0.8224 | 1.0000 | 0.8566 | 0.9740 | 0.339 |
| `hnsw` | `m=4,ef_construction=16`, `ef_search=40` | 0.8336 | 1.0000 | 0.8604 | 0.9746 | 0.552 |
| `ivfflat` | `lists=265`, `probes=1` | 0.8782 | 1.0000 | 0.8915 | 0.9783 | 0.648 |
| `ivfflat` | `lists=265`, `probes=2` | 0.9762 | 1.0000 | 0.8924 | 0.9791 | 0.480 |
| `ivfflat` | `lists=265`, `probes=4` | 0.9984 | 1.0000 | 0.8913 | 0.9796 | 0.635 |
| `ivfflat` | `lists=265`, `probes=8` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 1.063 |
| `ivfflat` | `lists=265`, `probes=32` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 3.619 |

- **B3a.** Cấu hình có `fill < 1`: `hnsw m=16, ef_search=5` (`fill=0.5003`, `fraud.csv` dòng 3) và `hnsw m=4, ef_search=5` (`fill=0.5007`, dòng 8). Lý do: `ef_search=5 < k=10`, nên hàng đợi ứng viên của HNSW chỉ giữ tối đa 5 phần tử và trả về ~5/10 kết quả yêu cầu. Lỗi này **không phát sinh exception**: hệ thống âm thầm trả thiếu dòng. Trong production phải theo dõi metric tỉ lệ số dòng trả về trên `k` (`fill`, hoặc tỉ lệ truy vấn có `len(results) < k`) và đặt cảnh báo khi `fill < 1`.
- **B3b.** (i) Ở `m=16, ef_search=5`, `recall` tụt mạnh từ `1.0000` xuống `0.4762` (giảm `0.5238`), nhưng `catch@1%` chỉ giảm từ `0.8915` xuống `0.8582` (giảm `0.0333`). (ii) Ở `m=4, ef_search=10`, `recall = 0.8072` (giảm `0.1928`) còn `catch@1% = 0.8511` (giảm `0.0404`). Cơ chế: `recall` đòi hỏi đúng đủ 10 hàng xóm gần nhất theo khoảng cách, còn `catch@1%` chấm điểm theo trung bình có trọng số `1/(d + 0.001)` của nhãn các hàng xóm tìm được; các cụm gian lận thường tụ lại gần nhau nên dù thiếu hoặc lệch vài hàng xóm xa hơn, các hàng xóm gần nhất vẫn giữ được tín hiệu nhãn. Kết luận cho hội đồng: cần đặt SLO trên **cả hai** — `recall@k` (và `fill`) để kiểm soát chất lượng tìm kiếm kỹ thuật, và `catch@FPR` (như `catch@1%`) để bảo vệ mục tiêu nghiệp vụ bắt gian lận.
- **B3c.** Trên 70K dòng PaySim, exact đã đạt `p99 = 7.175 ms` (< 25 ms), nhưng ANN (`hnsw m=16, ef_search=40`) vẫn giảm `p99` xuống `0.420 ms` (nhanh hơn ~17×) trong khi giữ `catch@1% = 0.8849` gần sát exact (`0.8915`). Ở quy mô **100 triệu giao dịch**, quét tuyến tính exact sẽ có `p99` lên tới hàng chục giây (ngoại suy tuyến tính từ `7.175 ms` ở 70K dòng), vượt xa ngân sách 25 ms, nên ANN là bắt buộc.
- **B3d.** Trong dữ liệu PaySim (`data/paysim/paysim-stats.json`), tỉ lệ gian lận tăng mạnh theo tuần (`week 0: 0.00225`, `week 1: 0.00149`, `week 2: 0.00335`, `week 3: 0.01881`, `week 4: 0.02815`). Nếu bộ nhớ tra cứu "già" đi và không cập nhật các thủ đoạn gian lận mới xuất hiện ở tuần sau, các giao dịch mới sẽ thiếu hàng xóm gian lận tương ứng trong bộ nhớ, làm `catch@1%` giảm dù `recall` với bộ nhớ cũ vẫn cao. Đây là lý do Phần D bắt buộc cam kết độ tươi `insert_lag_p99_s ≤ 2 s`.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, dòng 2–22):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` | 0.39 | 0.3727 | 1.331 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-strict` | 1.00 | 0.9343 | 1.101 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-relaxed` | 1.00 | 0.9427 | 2.196 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` | 1.00 | 1.0000 | 5.619 | 0 | btree bitmap + sort |
| 1 (9,78%) | `rls` | 0.39 | 0.3727 | 2.064 | 0 | HNSW index scan |
| 1 (9,78%) | `rls-iterative` | 1.00 | 0.9343 | 3.165 | 0 | HNSW index scan |
| 1 (9,78%) | `qdrant` | 1.00 | 1.0000 | 2.287 | 0 | qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors |
| 18 (1,04%) | `post-filter` | 0.047 | 0.0457 | 0.723 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-strict` | 1.00 | 0.9137 | 12.867 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-relaxed` | 1.00 | 0.9550 | 6.084 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` | 1.00 | 1.0000 | 5.179 | 0 | btree bitmap + sort |
| 18 (1,04%) | `rls` | 0.047 | 0.0457 | 3.530 | 0 | HNSW index scan |
| 18 (1,04%) | `rls-iterative` | 1.00 | 0.9137 | 40.262 | 0 | HNSW index scan |
| 18 (1,04%) | `qdrant` | 1.00 | 1.0000 | 2.828 | 0 | qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors |
| 95 (0,20%) | `post-filter` | 1.00 | 1.0000 | 1.970 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-strict` | 1.00 | 1.0000 | 2.290 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-relaxed` | 1.00 | 1.0000 | 1.883 | 0 | btree bitmap + sort |
| 95 (0,20%) | `exact-btree` | 1.00 | 1.0000 | 2.876 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls` | 1.00 | 1.0000 | 5.381 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls-iterative` | 1.00 | 1.0000 | 5.750 | 0 | btree bitmap + sort |
| 95 (0,20%) | `qdrant` | 1.00 | 1.0000 | 3.742 | 0 | qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors |

- **C1.** Fill kỳ vọng tính tay: `fill ≈ (ef_search × tỉ lệ chi nhánh) / k` với `ef_search=40, k=10`:
  - Chi nhánh 1 (`9,78%`): `(40 × 0,0978) / 10 ≈ 0,391` → khớp số đo `0.39` ở `post-filter` và `rls`.
  - Chi nhánh 18 (`1,04%`): `(40 × 0,0104) / 10 ≈ 0,042` → khớp số đo `0.047` ở `post-filter` và `rls`.
  - Chi nhánh 95 (`0,20%`): nếu đi qua HNSW chỉ kỳ vọng `0,008`, nhưng thực tế đo được `1.0` vì planner bỏ HNSW chuyển sang `btree bitmap + sort`.
  - Giao dịch viên ở chi nhánh 1% khi dùng `post-filter` hoặc `rls` thường chỉ thấy 0–1 giao dịch tương tự thay vì 10 (màn hình trống/thiếu dữ liệu). Kiểm thử chỉ đếm `foreign_rows = 0` chưa đủ vì truy vấn trả về rỗng vẫn có `foreign_rows = 0`, phải kiểm đồng thời `fill = 1.0` và `recall`.
- **C2.** Ở chi nhánh nhỏ nhất (95, `0,20%`), mọi chế độ Postgres đều chọn `btree bitmap + sort` (`fill=1.0`, `recall=1.0`, `p99=1.88–5.75 ms`). Ở chi nhánh 10% (`1`), `exact-btree` tốn `p50=3.059 ms`, `p99=5.619 ms` (`branch.csv` dòng 5). Luật chọn đường theo kích thước chi nhánh: nếu số bản ghi khớp chi nhánh nhỏ hơn ngưỡng `~2 500–3 000` dòng (hoặc `< ~1–2%` bảng) thì quét `exact-btree` (nhanh và `recall=1.0`); lớn hơn ngưỡng đó thì dùng ANN với `iterative scan` (`relaxed_order` kèm sắp xếp ngoài, hoặc Qdrant filtered HNSW).
- **C3.** `iterative-strict` so với `iterative-relaxed`: ở chi nhánh 1%, `strict` giữ thứ tự khoảng cách chặt nhưng phải quét sâu qua nhiều ứng viên bị loại nên `p99 = 12.867 ms` (`rls-iterative` lên tới `40.262 ms`, vượt ngưỡng 25 ms), còn `relaxed` đạt `recall = 0.9550` và `p99 = 6.084 ms`. Vì `relaxed` cho phép thứ tự kết quả hơi lệch khi quét đồ thị, bắt buộc phải gói trong CTE `MATERIALIZED` và `ORDER BY` khoảng cách ở truy vấn ngoài trước khi `LIMIT k`; nếu quên thì top-k trả về có thể bị sai thứ tự hàng xóm gần nhất.
- **C4.** Kết quả `leak` (`results/leak-20261207-171646.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | Cấu hình đúng, RLS hoạt động an toàn |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: không có ngữ cảnh thì trả 0 dòng |
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh qua kết nối dùng lại trong pool |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | Rò toàn bộ: view chạy bằng quyền chủ view, bỏ qua RLS |
| `view security_invoker=true` | 1864 | 0 | Đã sửa đúng: view chạy bằng quyền người gọi |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Rò: hàm chạy bằng quyền owner, trả top-k toàn ngân hàng |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã sửa đúng: hàm chạy bằng quyền người gọi |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. **Connection pool (`SET` session)**: chỉ dùng `SET LOCAL app.branch_id` trong transaction (hoặc `RESET ALL` khi trả connection); CI chạy 2 request liên tiếp trên cùng connection (request 2 không đặt branch) và assert `visible = 0, foreign = 0`.
  2. **View thường**: khai báo `WITH (security_invoker = true)`; CI truy vấn `pg_class` / `pg_options_to_table(reloptions)` kiểm mọi view trên bảng có RLS đều bật `security_invoker=true`.
  3. **Hàm `SECURITY DEFINER`**: dùng mặc định `SECURITY INVOKER` (hoặc ép kiểm tra `app.branch_id` bên trong); CI quét `pg_proc` để chặn `prosecdef = true` ngoài danh sách ngoại lệ.
  4. **Role `BYPASSRLS`**: role ứng dụng (`analyst`) phải là `NOBYPASSRLS` và không phải superuser; CI quét `pg_roles` kiểm `rolbypassrls = true` hoặc `rolsuper = true` chỉ thuộc danh sách audit cho ETL/admin.
- **C5.** Trên Qdrant (`branch.csv` dòng 8, 15, 22), chi nhánh 1 (`17 605` điểm > `full_scan_threshold ~2 560`) dùng `filtered HNSW`, còn chi nhánh 18 (`1 864` điểm) và 95 (`358` điểm) chuyển sang `payload-index scan (exact)` — tương tự luật chuyển sang `exact-btree` đề xuất ở C2. Vì Qdrant không có RLS, áp dụng cơ chế **API gateway / service trung gian bắt buộc chèn filter `branch_id`** trích từ JWT claim đã xác thực (không nhận từ client), kèm payload index trên `branch_id`. Cái giá: an toàn phụ thuộc hoàn toàn vào code lớp ứng dụng (thiếu filter ở 1 endpoint là rò dữ liệu), thêm dịch vụ phải audit bảo mật, và payload index tốn thêm RAM.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 2): `team=2A202603536`, `engine=qd-int8`, `params=ef=64`, `qps=5576.2`, `p99_ms=11.36`, `recall=0.9519`, `ghosts=0`, `slo_met=True`, `score=5576.2`. Tệp tương ứng: `results/race-2A202603536-qd-int8-20261207-172712.json`.

`insert_lag_p99_s`: `0.118` · `erasure_lag_p99_s`: `0.099` · `write_ratio`: `0.996`

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Chọn `qd-int8` vì tại mức `recall ≥ 0.90`, `results/sweep.csv` (dòng 18) cho `8414.6 QPS`, cao hơn `pg-hnsw` (`5929.4 QPS`, dòng 3) và `pg-vchordrq` (`3431.4 QPS`, dòng 13).
2. Chọn `ef=64` (`recall = 0.9494` ở `sweep.csv` dòng 19; `0.9519` trong `race`) thay vì `ef=32` (`0.9033`) để có biên an toàn lớn hơn ngưỡng `0.90`, tránh rủi ro trượt ngưỡng khi chạy lại như dao động ~16% đã thấy ở B2.
3. Trong lượt đua 16 client, `p99 = 11.36 ms` giữ thoải mái dưới ngân sách `25 ms` đặt ở A1 (so với `pg-hnsw` ở A3 đã chạm `10.91 ms` ở `conc=16` khi chưa có luồng ghi/xoá).
4. Thông lượng ghi đạt `write_ratio = 0.996` (≥ 0.95), `insert_lag_p99_s = 0.118 s` (≤ 2 s) giúp tránh tụt hiệu quả phát hiện do trôi dữ liệu theo tuần ở B3d, và `erasure_lag_p99_s = 0.099 s` với `ghosts = 0`.
5. Phần C5 cho thấy Qdrant tự chuyển giữa `filtered HNSW` (chi nhánh 10%) và `exact payload-index scan` (chi nhánh 1%, 0,2%) để giữ `fill = 1.0`, nhưng vì không có RLS như Postgres (C4) nên khi triển khai thực tế phải đi kèm API gateway ép filter `branch_id`.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** **Qdrant tách riêng (`qd-int8`, `ef=64`) kết hợp Postgres sẵn có làm nguồn dữ liệu gốc và bảng lineage `customer_id`** (hưởng thông lượng/độ trễ của Qdrant và giữ đối soát giao dịch trên Postgres).

1. **Số đo:** `qd-int8` (`ef=64`) đạt `p99 = 11.36 ms` (< 25 ms) và `5576.2 QPS` khi vừa đọc vừa ghi/xoá (`race-*.json`), tại `recall ≥ 0.90` trên `sweep.csv` đạt `8414.6 QPS` (`ef=32`, `recall=0.9033`). Trên PaySim, ANN HNSW (`ef_search=40`) đạt `catch@1% = 0.8849` (sát exact `0.8915`); trên dữ liệu chi nhánh 1% (`branch.csv` dòng 9–15), Qdrant đạt `fill = 1.00`, `recall = 1.0000`, `p99 = 2.828 ms` (trong khi `post-filter`/`rls` trên pgvector chỉ đạt `fill = 0.047`).
2. **Cô lập chi nhánh:** Ở tầng ứng dụng, API gateway trích `branch_id` từ JWT đã xác thực và ép filter bắt buộc lên Qdrant kèm payload index (`0` dòng lạ ở C5). Với Postgres (nếu dùng `rls-iterative` dự phòng), đã kiểm thử đủ 8 kịch bản C4 (4 đường lách: connection pool session `SET`, view `security_invoker=false`, hàm `SECURITY DEFINER`, role `BYPASSRLS`). Rủi ro còn lại: Qdrant không có RLS nội tại nên phụ thuộc kỷ luật code gateway; Postgres thì cần CI quét liên tục 4 đường lách trên.
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Nghị định 356/2025/NĐ-CP** (Điều 4 khoản 1 điểm k), thông tin thẻ và lịch sử giao dịch là dữ liệu nhạy cảm. Theo **Luật 91/2025/QH15** (Điều 4 khoản 1 điểm d; Điều 14 khoản 1, 3, 5), chủ thể có quyền yêu cầu xoá bằng biện pháp an toàn; thời hạn xử lý theo **NĐ 356/2025** (Điều 5 khoản 4) là phản hồi trong 02 ngày làm việc và thực hiện trong 20 ngày. Cơ chế xoá thực hiện theo `customer_id` qua bảng lineage: `erasure_lag_p99_s = 0.099 s` (`ghosts = 0`), nút thắt nằm ở quy trình xác minh nghiệp vụ chứ không ở kỹ thuật. Trên đĩa, `VACUUM` (Postgres) / optimizer gộp segment (Qdrant) chịu trách nhiệm xoá vật lý vector khỏi đĩa để không thể khôi phục trái phép. Ngân hàng được giữ lại hồ sơ khi thuộc trường hợp phòng, chống tội phạm/vi phạm pháp luật hoặc nghĩa vụ luật chuyên ngành (**Luật 91/2025**, Điều 14 khoản 2 và Điều 19 khoản 1 điểm b), khi đó vector phải được cách ly khỏi index tra cứu thông thường hoặc khử nhận dạng (Điều 2 khoản 1).
4. **Vận hành theo TT 09/2020/TT-NHNN:** Luồng phê duyệt thẻ chạy 24/7 nên hệ thống đạt tối thiểu **cấp độ 3** (Điều 5 khoản 4 điểm c; hoặc cấp độ 4 nếu ≥ 10 triệu khách hàng). Vector giao dịch xếp vào **thông tin cá nhân / thông tin bí mật** (Điều 4 khoản 3–4), phải mã hoá khi lưu trữ và có DLP (Điều 8 khoản 3–4). Tuân thủ sao lưu tự động 24h, lưu ngoài cơ sở, diễn tập khôi phục hằng năm (Điều 22); log truy cập và hiệu năng lưu trực tuyến tập trung ≥ 3 tháng, sao lưu ≥ 1 năm (Điều 26); mỗi người một tài khoản, tài khoản dịch vụ gắn trách nhiệm cá nhân, phân quyền tối thiểu (Điều 28, 30). Vì thêm Qdrant làm hệ thống thứ hai, phải tách môi trường prod, kiểm tra an toàn định kỳ, thiết kế dự phòng thảm hoạ RTO ≤ 4 giờ (Điều 49–52) và quản trị phân quyền riêng cho Qdrant.
5. **Rollback:** Giữ index/collection cũ song song theo version alias (blue-green). Nếu `catch@1%` hoặc `fill` giảm sau triển khai, chuyển alias về collection/index cũ ngay trong < 1 phút (tuân thủ Điều 41 TT 09/2020 về phương án khôi phục khi thay đổi thất bại).
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng; Cohere 100K là proxy độ khó (văn bản Wikipedia, không phải feature giao dịch); bài đo dùng closed loop nên đánh giá thấp đuôi độ trễ so với open loop thực tế; toàn bộ 100K vector nằm gọn trong RAM (16 GB), khác với quy mô đĩa và bộ nhớ hàng chục triệu giao dịch thật.

## Ghi chú dùng AI
Trợ lý AI chỉ hỗ trợ giải thích khái niệm, rà soát lệnh chạy, tổng hợp bảng số liệu từ `results/` và kiểm tra lỗi hình thức theo rubric. Toàn bộ con số trong báo cáo đã được tôi tự kiểm chứng trực tiếp với `results/fraud.csv`, `results/ramp.csv`, `results/sweep.csv`, `results/branch.csv`, `results/leak-20261207-171646.json`, `results/leaderboard.csv`, `results/race-2A202603536-qd-int8-20261207-172712.json` và lệnh `python -m labkit`.
