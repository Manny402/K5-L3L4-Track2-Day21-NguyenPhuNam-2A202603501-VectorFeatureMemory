# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Phú Nam · MSSV: 2A202603501 · Mã học viên (`--team`): 2A202603501

Máy đo: CPU *i5-12500H*, số lõi *16*, RAM *16GB*, hệ điều hành *Windows 11*, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): *compose.yaml*

Quy ước: mọi con số đều trích từ `results/` kèm đường dẫn tệp và dòng/tham số.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, TLS, API Gateway & xác thực JWT | 10 | Định tuyến biên, giải mã/kiểm tra token và ngữ cảnh chi nhánh. |
| Trích xuất & làm giàu feature (Redis/feature store) | 15 | Lấy velocity 24h, trạng thái thẻ, chuẩn hoá vector đầu vào. |
| Tra vector tương tự (ANN) | ≤ 25 (p99) | Chiếm 25% tổng ngân sách; đủ cho HNSW/nén trong RAM nhưng không ăn vào các bước tính điểm/ghi log. |
| Rule engine & mô hình chấm điểm ML | 20 | Chạy tập luật cứng (blacklist, hạn mức) và suy luận mô hình gian lận. |
| Ghi quyết định, audit log đồng bộ & phản hồi | 15 | Ghi nhận quyết định phê duyệt/từ chối và nhật ký kiểm toán. |
| Dự phòng đuôi (tail buffer / GC / jitter mạng) | 15 | Đệm chống tail amplification khi các bước chạy tuần tự. |
| **Tổng** | **100** | Nếu vượt 100 ms, giao dịch rơi sang giám sát bất đồng bộ và gian lận lọt qua. |

Vì sao SLO đặt trên p99 chứ không phải trung bình:
- Phân phối độ trễ dịch vụ luôn lệch phải (heavy tail); trung bình thấp vẫn có thể che giấu 1% giao dịch chậm đột biến (> 100–200 ms).
- Ở lưu lượng 2.000 TPS, 1% giao dịch chậm tương ứng 20 khách hàng/giây bị treo hoặc timeout khi quẹt thẻ.
- Khi một luồng gọi tuần tự nhiều dịch vụ, xác suất dính đuôi chậm tăng theo số bước (tail amplification), nên ngân sách từng thành phần phải khoá theo phân vị cao (p99).

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`): `p50_ms = 13.114 ms`, `p99_ms = 21.042 ms` (trên 70.119 dòng × 10 chiều, 1 client). Ở quy mô ~70.000 dòng × 10 chiều với 1 client, exact search vừa kịp ngưỡng p99 ≤ 25 ms nên chưa bắt buộc dùng ANN về mặt độ trễ đơn lẻ (dù không còn dư địa cho đa luồng). Tuy nhiên, chi phí quét tuần tự tăng tuyến tính theo số dòng: ngưỡng cắt 25 ms ước tính là `70.119 × (25 / 21.042) ≈ 83.300` dòng (~83.000–85.000 dòng); vượt mốc này (hoặc tăng số chiều/số client đồng thời) thì bắt buộc phải dùng ANN.

**A3.** Đầu gối trong `results/ramp.csv` (dòng 9–15, `pg-hnsw, ef_search=40`) và `results/ramp.png`:
- `conc=1`: QPS `473.7`, mean `2.11 ms`, p99 `4.62 ms`, `L=1.00`, `server_cores=0.62`.
- `conc=4`: QPS `1769.8`, mean `2.26 ms`, p99 `3.47 ms`, `L=4.00`, `server_cores=2.42`.
- `conc=8`: QPS `2124.0`, mean `3.77 ms`, p99 `7.85 ms`, `L=8.01`, `server_cores=3.53` (**đầu gối**). Từ `conc=8` sang `conc=16`, CPU chạm trần 4 lõi ghim (`3.53 → 3.92`), QPS gần như đi ngang (`2124.0 → 2138.5`, chỉ +0,7%) trong khi mean latency tăng gần 2× (`3.77 → 7.48 ms`) và p99 tăng >2× (`7.85 → 16.56 ms`).
- `conc=32` (`p99=33.98 ms`) và `conc=64` (`p99=78.30 ms`) đều vượt ngân sách 25 ms trong khi QPS bão hoà quanh `2295–2340`.
- Kiểm định luật Little (`L = X × R` so với `conc` ở `results/ramp.csv` dòng 9–15): `1.00 vs 1`, `1.99 vs 2`, `4.00 vs 4`, `8.01 vs 8`, `16.00 vs 16`, `32.03 vs 32`, `64.16 vs 64` — sai lệch < 0,5%, xác nhận tải closed-loop nhất quán.
- Số replica cho 2.000 TPS giờ cao điểm: mức thông lượng cao nhất còn đạt p99 ≤ 25 ms là `2138.5 QPS` tại `conc=16` (`p99=16.56 ms`), nên theo phép chia thuần túy cần `ceil(2000 / 2138.5) = 1` replica. Tuy nhiên, tại `conc=16` server đã bão hoà 98% CPU (`3.92/4` lõi) và tải thực là open-loop (không có coordinated omission). Để vận hành an toàn dưới 70% công suất đầu gối (`2124 × 0,7 ≈ 1487 QPS/replica`) cần `ceil(2000 / 1487) = 2` replica chịu tải (mỗi bản ~1.000 TPS, p99 ~3 ms), cộng thêm 1 bản dự phòng N+1 thành **2–3 replica** trong production.

## Phần B: index và đánh đổi

**B1.** Bảng 4 cấu hình trên Cohere 100K (`results/sweep.csv`, kèm biểu đồ `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (c=8) | p99 (ms) | nguồn (`results/sweep.csv`) |
|---|---|---:|---:|---:|---|---:|---:|---:|---|
| `pg-hnsw` | mặc định (`m=16,ef_c=64`) | 64.1 | 371.1 | 839.5 | `ef_search=20` | 0.9058 | 2742.1 | 5.71 | dòng 3 |
| `pg-halfvec` | mặc định (`m=16,ef_c=64`) | 73.7 | 185.6 | 855.4 | `ef_search=20` | 0.9043 | 2826.1 | 5.27 | dòng 11 |
| `pg-vchordrq` | mặc định (`lists=300`) | 12.5 | 394.4 | 886.3 | `probes=10` | 0.9081 | 1681.5 | 10.53 | dòng 19 |
| `qd-int8` | mặc định (`m=16,ef_c=64`) | 9.1 | 1071.0 | 1153.0 | `ef=32` | 0.9030 | 2687.2 | 4.24 | dòng 24 |

- **VectorChord (`pg-vchordrq`) so với HNSW (`pg-hnsw`):** thời gian build là `12.5 s` so với `64.1 s` (**nhanh hơn 5,13×**). Cái giá phải trả: tại điểm rẻ nhất đạt recall ≥ 0,90, QPS thấp hơn 38,7% (`1681.5` so với `2742.1`), p99 cao hơn 1,84× (`10.53 ms` so với `5.71 ms`), dung lượng index lớn hơn một chút (`394.4` so với `371.1 MB`), và cơ chế phân cụm IVF nhạy cảm với độ trôi dữ liệu (phải train lại tâm cụm khi phân phối đổi).
- **`pg-halfvec` so với `pg-hnsw`:** giảm dung lượng index đúng **50%** (`371.1 → 185.6 MB`). QPS tăng (`2742.1 → 2826.1` tại `ef_search=20`; `1980.6 → 2103.4` tại `ef_search=40`) và p99 giảm (`5.71 → 5.27 ms`) vì vector float16 chỉ tốn một nửa băng thông bộ nhớ/page Postgres mỗi lần duyệt cạnh HNSW, giúp tỉ lệ trúng CPU cache và `shared_buffers` cao hơn nhiều.

**B2.** Ba lần chạy lại cùng một điểm (`pg-hnsw, ef_search=40`, `results/sweep.csv` dòng 4, 8, 9):
- **QPS:** `1980.6`, `2010.8`, `1994.0` (trung bình `1995.1`, độ lệch chuẩn `15.1` QPS ≈ `0,76%`, biên độ max–min `30.2` QPS ≈ `1,51%`).
- **Recall:** `0.9542`, `0.9542`, `0.9542` (dao động `0.0000` vì đồ thị HNSW cố định và tìm kiếm tất định).
- **Khác biệt tối thiểu đáng tin giữa hai cấu hình:** cần tối thiểu **≥ 5%** về QPS (gấp > 3× biên độ dao động 1,51% khi chạy cùng máy; hoặc ≥ 10% nếu kể thêm nhiễu nền OS/checkpoint) để kết luận một cấu hình nhanh hơn thực sự.

**B3.** Bảng PaySim (`results/fraud.csv`, 70.119 dòng bộ nhớ, 9.526 truy vấn, k=10):

| index | tham số (build / setting) | recall@10 | fill | catch@1% | AUC | p99 (ms) | nguồn (`results/fraud.csv`) |
|---|---|---:|---:|---:|---:|---:|---|
| `none` | `exact` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 21.042 | dòng 2 |
| `hnsw` | `m=16,ef_c=64` / `ef_search=5` (lần 1; lần 2) | 0.4910; 0.4861 | 0.5006; 0.5006 | 0.8853; 0.8836 | 0.9665; 0.9650 | 1.074; 1.016 | dòng 3, 8 |
| `hnsw` | `m=16,ef_c=64` / `ef_search=10` (lần 1; lần 2) | 0.9744; 0.9604 | 1.0000; 1.0000 | 0.8833; 0.8783 | 0.9772; 0.9768 | 1.041; 1.033 | dòng 4, 9 |
| `hnsw` | `m=16,ef_c=64` / `ef_search=40` (lần 1; lần 2) | 0.9803; 0.9670 | 1.0000; 1.0000 | 0.8882; 0.8829 | 0.9784; 0.9774 | 1.166; 1.787 | dòng 6, 11 |
| `hnsw` | `m=4,ef_c=16` / `ef_search=5` (lần 1; lần 2) | 0.4330; 0.4643 | 0.5006; 0.5004 | 0.8639; 0.8712 | 0.9604; 0.9643 | 1.076; 1.096 | dòng 13, 17 |
| `hnsw` | `m=4,ef_c=16` / `ef_search=10` (lần 1; lần 2) | 0.8170; 0.8864 | 1.0000; 1.0000 | 0.8714; 0.8829 | 0.9741; 0.9773 | 1.005; 1.189 | dòng 14, 18 |
| `hnsw` | `m=4,ef_c=16` / `ef_search=40` (lần 1; lần 2) | 0.8469; 0.9099 | 1.0000; 1.0000 | 0.8856; 0.8895 | 0.9779; 0.9792 | 1.058; 1.159 | dòng 16, 20 |
| `ivfflat` | `lists=265` / `probes=1` | 0.8790 | 0.9982 | 0.8864 | 0.9774 | 1.240 | dòng 21 |
| `ivfflat` | `lists=265` / `probes=4` | 0.9983 | 1.0000 | 0.8915 | 0.9795 | 1.622 | dòng 23 |

- **B3a.** Cấu hình có `fill < 1`: `hnsw.ef_search=5` (`fill = 0.5006 / 0.5004`, dòng 3, 8, 13, 17) và `ivfflat.probes=1` (`fill = 0.9982`, dòng 21). Nguyên nhân: HNSW chỉ trả về tối đa `ef_search` ứng viên nên khi `ef_search=5 < k=10` kết quả bị cắt còn 5 dòng; IVFFlat `probes=1` có vài cụm chứa ít hơn 10 dòng. Lỗi này **không phát sinh exception** (SQL vẫn trả 200/OK). Metric production phát hiện: đo tỉ lệ truy vấn thiếu hàng (`pct(returned_rows < k)`) và đặt cảnh báo ngay khi `fill < 0.999` (hoặc `min(returned_rows) < k`).
- **B3b.** So với exact (`recall=1.0`, `catch@1%=0.8915`): (i) `m=16, ef_search=5` làm recall tụt tới **−0.509 / −0.514** (`0.4910 / 0.4861`) nhưng `catch@1%` chỉ giảm **−0.0062 / −0.0079** (`0.8853 / 0.8836`). (ii) `m=4, ef_construction=16` ở `ef_search=10` (đủ `fill=1.0`) chỉ giảm recall **−0.183 / −0.114** (`0.8170 / 0.8864`) nhưng `catch@1%` giảm tới **−0.0201 / −0.0086** (`0.8714 / 0.8829`), và ở `ef_search=5` tụt xuống `0.8639 / 0.8712` (−0.0276 / −0.0203). Đáng chú ý, `m=4` có dao động giữa 2 lần build rất lớn (recall lệch `0.0694`, catch lệch `0.0115` ở `ef_search=10`) do đồ thị thưa phụ thuộc mạnh vào gán tầng ngẫu nhiên. Cơ chế: điểm gian lận có trọng số `1/(d + 0.001)` nên 1–5 hàng xóm gần nhất quyết định hầu hết điểm; `m=16, ef_search=5` vẫn tìm đúng các hàng xóm gần nhất (chỉ mất hàng xóm thứ 6–10), còn `m=4` bị kẹt cực tiểu cục bộ và bỏ sót chính các hàng xóm gần nhất. **Kết luận cho hội đồng:** phải đặt SLO trên **cả hai** — `recall@k` và `fill` làm chỉ số kỹ thuật giám sát trực tuyến (không bị trễ nhãn), còn `catch@1%` làm cổng kiểm soát nghiệp vụ định kỳ trên tập đối soát.
- **B3c.** Dù exact đạt `p99 = 21.042 ms ≤ 25 ms` trên 70K dòng, ANN (`hnsw m=16, ef_search=40`, dòng 6) giảm p99 xuống `1.166 ms` (**nhanh hơn ~18×**) trong khi giữ `catch@1% = 0.8882`, giúp chịu được nhiều client đồng thời. Ở quy mô **100 triệu giao dịch** (~1.426× lớn hơn), exact scan tuyến tính sẽ tốn ~`30 giây` (phá vỡ hoàn toàn SLO 25 ms) và chiếm 4 GB (10 chiều) tới > 300 GB (768 chiều) nên bắt buộc dùng ANN kết hợp phân vùng thời gian/nén hoặc DiskANN.
- **B3d.** Theo `data/paysim/paysim-stats.json`, tỉ lệ gian lận tăng > 12× từ tuần 0 (`0.225%`) lên tuần 3 (`1.881%`) và tuần 4 (`2.815%`). Nếu bộ nhớ gian lận không nạp kịp ca mới xác nhận, hàng xóm quanh kịch bản tấn công mới chủ yếu là giao dịch hợp lệ cũ, làm `catch@1%` tụt âm thầm mà không báo lỗi — đây chính là lý do Phần D áp đặt luật độ tươi `insert_lag_p99_s ≤ 2 s`.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180.000 dòng, 300 truy vấn, `k=10`, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` | 0.387 | 0.3760 | 1.322 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-strict` | 1.000 | 0.9433 | 1.726 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-relaxed` | 1.000 | 0.9487 | 2.136 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` | 1.000 | 1.0000 | 11.066 | 0 | btree bitmap + sort |
| 1 (9,78%) | `rls` | 0.387 | 0.3760 | 3.904 | 0 | HNSW index scan |
| 1 (9,78%) | `rls-iterative` | 1.000 | 0.9433 | 4.549 | 0 | HNSW index scan |
| 1 (9,78%) | `qdrant` | 1.000 | 0.9967 | 5.054 | 0 | qdrant filtered HNSW (17605 > ~2560) |
| 18 (1,04%) | `post-filter` | 0.046 | 0.0457 | 1.323 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-strict` | 1.000 | 0.9283 | 9.517 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-relaxed` | 1.000 | 0.9527 | 6.005 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` | 1.000 | 1.0000 | 3.202 | 0 | btree bitmap + sort |
| 18 (1,04%) | `rls` | 0.046 | 0.0457 | 3.720 | 0 | HNSW index scan |
| 18 (1,04%) | `rls-iterative` | 1.000 | 0.9283 | 9.851 | 0 | HNSW index scan |
| 18 (1,04%) | `qdrant` | 1.000 | 1.0000 | 4.685 | 0 | qdrant payload-index scan exact (1864 < ~2560) |
| 95 (0,20%) | `post-filter` | 1.000 | 1.0000 | 1.255 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-strict` | 1.000 | 1.0000 | 1.369 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-relaxed` | 1.000 | 1.0000 | 1.384 | 0 | btree bitmap + sort |
| 95 (0,20%) | `exact-btree` | 1.000 | 1.0000 | 1.445 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls` | 1.000 | 1.0000 | 4.211 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls-iterative` | 1.000 | 1.0000 | 3.993 | 0 | btree bitmap + sort |
| 95 (0,20%) | `qdrant` | 1.000 | 1.0000 | 6.415 | 0 | qdrant payload-index scan exact (358 < ~2560) |

- **C1.** Fill kỳ vọng tính tay bằng `min(1, ef_search × share / k) = min(1, 4 × share)`:
  - Chi nhánh 1 (`9,78%`): kỳ vọng `0.391` so với đo `0.387` (`post-filter` dòng 2 và `rls` dòng 6).
  - Chi nhánh 18 (`1,04%`): kỳ vọng `0.041` so với đo `0.046` (dòng 9 và 13).
  - Chi nhánh 95 (`0,20%`): nếu post-filter sẽ là `0.008`, nhưng thực tế đạt `1.000` (dòng 16, 20) vì planner tự chuyển sang `btree bitmap + sort`.
  - Ở chi nhánh 1%, giao dịch viên thấy trung bình chỉ ~0,46 kết quả (hầu hết truy vấn trả về **0 giao dịch**). Kiểm thử chỉ đếm "0 dòng chi nhánh khác" báo đạt (`foreign_rows = 0`) dù hệ thống đang hỏng nặng (`fill = 0.046`, `recall = 0.0457`, mất > 95% hàng xóm).
- **C2.** Ở chi nhánh nhỏ nhất (95, 358 dòng), planner Postgres chọn `btree bitmap + sort` ở mọi chế độ, quét hết 358 dòng rồi tính khoảng cách chính xác nên đạt `recall=1.0`, `p99=1.255–4.211 ms`. Ở chi nhánh 10% (17.605 dòng), `exact-btree` tốn `p99 = 11.066 ms` (gấp 6,4× `iterative-strict` `1.726 ms`). Luật chọn đường đề xuất: nếu số dòng chi nhánh `N_b ≤ 2.500–3.000` (như chi nhánh 1% có 1.864 dòng, `exact-btree` chỉ `3.202 ms` nhanh hơn `iterative-strict` `9.517 ms` và đạt `recall=1.0`), dùng `exact-btree`; ngược lại `N_b > 3.000` dùng `HNSW + iterative_scan`.
- **C3.** So `iterative-strict` với `iterative-relaxed`: ở chi nhánh 1% (`results/branch.csv` dòng 10–11), `relaxed` giảm p99 từ `9.517 ms` xuống `6.005 ms` (−37%) và nâng recall từ `0.9283` lên `0.9527` (do nới lỏng ràng buộc thứ tự khi mở rộng đồ thị); ở chi nhánh 10% (dòng 3–4), recall `0.9487 vs 0.9433`, p99 `2.136 vs 1.726 ms` (dao động nhỏ trong ngưỡng 1 client). Đổi lại, `relaxed_order` trả kết quả hơi lệch thứ tự khoảng cách nên bắt buộc bọc trong CTE `MATERIALIZED` và `ORDER BY d + 0` bên ngoài; nếu quên sắp xếp lại, thứ tự top-k bị đảo làm sai trọng số `1/(d+0.001)` hoặc cắt nhầm hàng xóm gần nhất khi áp `LIMIT` phía ngoài.
- **C4.** Kết quả 8 phép thử `leak` (`results/leak-20261207-171531.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn: đúng dữ liệu chi nhánh 18. |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: thiếu ngữ cảnh trả 0 dòng, không rò. |
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh: ngữ cảnh session bám trên connection pool. |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | View mặc định chạy bằng quyền owner (superuser) → bỏ qua RLS. |
| `view security_invoker=true` | 1864 | 0 | Cách sửa: view thực thi bằng quyền người gọi (`analyst`). |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy quyền owner → trả top-k toàn ngân hàng (8/10 dòng lạ). |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Cách sửa: dùng `SECURITY INVOKER` giữ nguyên RLS. |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL nhưng phải kiểm soát chặt và audit. |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. **Connection pool:** luôn bọc truy vấn trong transaction và dùng `SET LOCAL ROLE` + `set_config('app.branch_id', ..., true)` (hoặc `DISCARD ALL` khi trả connection). *CI test:* chạy 2 request liên tiếp trên cùng 1 connection pool (request 1 đặt chi nhánh A, request 2 không đặt) và assert request 2 trả về `0` dòng.
  2. **View thường:** bắt buộc tạo mọi view với `WITH (security_invoker = true)`. *CI test:* quét `pg_views`/`pg_class.reloptions` trên schema ứng dụng, fail build nếu có view không bật `security_invoker=true`, và chạy `SELECT` bằng role `analyst` assert `foreign_rows = 0`.
  3. **Hàm `SECURITY DEFINER`:** mặc định dùng `SECURITY INVOKER`; nếu bắt buộc `DEFINER` phải kiểm tra điều kiện chi nhánh rõ ràng bên trong. *CI test:* truy vấn `pg_proc WHERE prosecdef = true` trong schema ứng dụng và fail nếu nằm ngoài danh sách ngoại lệ được duyệt; chạy thử hàm bằng `analyst` assert `foreign_rows = 0`.
  4. **Role `BYPASSRLS`:** tách riêng role ETL khỏi role ứng dụng, không cấp `BYPASSRLS`/`SUPERUSER` cho tài khoản dịch vụ online. *CI test:* truy vấn `pg_roles WHERE rolbypassrls OR rolsuper` và so khớp chính xác với danh sách allowlist đã phê duyệt.
- **C5.** Trên cột `plan` của `qdrant` (`results/branch.csv` dòng 8, 15, 22; `vlab/txstore.py` đặt `QD_FULL_SCAN_KB = 100` ≈ `2.560` vector 10 chiều): chi nhánh 1 (`17.605 > 2.560`) chạy `filtered HNSW` (`recall=0.9967, p99=5.054 ms`); chi nhánh 18 (`1.864 < 2.560`) và 95 (`358 < 2.560`) tự chuyển sang `payload-index scan (exact)` (`recall=1.0, p99=4.685 / 6.415 ms`) — trùng khớp với luật ngưỡng ~2.500–3.000 dòng đề xuất ở C2. Vì Qdrant không có RLS ở tầng DB, cơ chế bắt buộc filter là đặt **API Gateway/Vector Proxy** xác thực JWT, tự rút claim `branch_id` và tiêm `Filter(must=[branch_id])` ở server (chặn app gọi thẳng Qdrant); cái giá là thêm hop mạng (+1–2 ms), thêm thành phần phải vận hành/kiểm định an toàn, và bảo mật phụ thuộc hoàn toàn vào lớp ứng dụng/proxy thay vì phòng thủ theo chiều sâu ở DB.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 3) và tệp chi tiết `results/race-2A202603501-pg-halfvec-20261207-172859.json`:
`team=2A202603501`, `engine=pg-halfvec`, `build=""` (mặc định `m=16,ef_construction=64`), `params="ef_search=24"`, `qps=3123.1`, `p99_ms=13.33`, `recall=0.9199`, `ghosts=0`, `slo_met=True`, `score=3123.1`.

`insert_lag_p99_s`: `0.512 s` · `erasure_lag_p99_s`: `0.483 s` · `write_ratio`: `0.996` (`2995/3000` inserts, `239/240` erasures)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Từ Phần B1 (`results/sweep.csv`, dòng 3 và 11), `pg-halfvec` giảm một nửa dung lượng index (`371.1 → 185.6 MB`) giúp toàn bộ đồ thị HNSW nằm gọn trong `shared_buffers=1GB` và đạt QPS cao nhất trong các engine ở recall ≥ 0,90 (`2826.1` so với `2742.1` của `pg-hnsw`, `2687.2` của `qd-int8`, và `1681.5` của `pg-vchordrq`).
2. Từ Phần A3 (`results/ramp.csv`, dòng 12–13), ở `conc=16` Postgres đã vào vùng bão hoà 4 lõi nên việc chọn `ef_search=24` giữ được độ trễ đuôi `p99 = 13.33 ms` (dư gần 2× so với ngưỡng 25 ms) và đạt thông lượng `3123.1 QPS`.
3. Từ Phần B2 (`results/sweep.csv`, dòng 4, 8, 9) và cảnh báo dao động giữa các lần build ở B3b, thay vì chọn sát ngưỡng `ef_search=20` (`recall=0.9043`), tôi nâng lên `ef_search=24` để tạo biên an toàn `recall = 0.9199` (+0,02 trên ngưỡng 0,90) tránh trượt khi giảng viên chạy lại trên máy khác.
4. Khi thử nghiệm ghi/xoá song song ở `conc=16`, `qd-int8` (`results/leaderboard.csv`, dòng 2) bị optimizer gộp segment làm nghẽn ghi và trượt độ tươi (`insert_lag_p99_s = 5.121 s > 2.0 s`), trong khi `pg-halfvec` ghi trực tiếp vào Postgres ổn định không gai (`insert_lag_p99_s = 0.512 s`, `erasure_lag_p99_s = 0.483 s`, `ghosts = 0`), đáp ứng tốt yêu cầu chống trôi dữ liệu nêu ở Phần B3d.
5. Từ Phần C (`results/branch.csv` và `results/leak-20261207-171531.json`), chạy `pg-halfvec` ngay trong Postgres cho phép dùng RLS bản địa kết hợp `hnsw.iterative_scan` để cô lập chi nhánh ở tầng cơ sở dữ liệu mà không phải vận hành thêm hệ thống vector thứ hai.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn:** **pgvector (`pg-halfvec` + `hnsw.iterative_scan`) trong PostgreSQL sẵn có.**

1. **Số đo thực nghiệm:** Trên tải giờ cao điểm 16 client kèm ghi +50/s và xoá 4 khách/s (`results/race-2A202603501-pg-halfvec-20261207-172859.json`), `pg-halfvec` (`ef_search=24`) đạt `p99 = 13.33 ms` (≤ 25 ms), `QPS = 3123.1` tại `recall = 0.9199` (≥ 0,90), `0` ghost hit, `insert_lag_p99 = 0.512 s` (≤ 2 s). Trên PaySim (`results/fraud.csv`, dòng 6), HNSW `m=16, ef_search=40` đạt `catch@1% = 0.8882` (gần như tương đương exact `0.8915` với p99 nhanh hơn 18×). Khi lọc chi nhánh 1% (`results/branch.csv`, dòng 14), `rls-iterative` đạt `fill = 1.00`, `recall = 0.9283`, `p99 = 9.851 ms` và `0` dòng rò (chi nhánh < 2.500 dòng dùng `exact-btree` đạt `p99 = 3.202 ms`, `recall = 1.0`).
2. **Cô lập chi nhánh:** Áp dụng `ENABLE` + `FORCE ROW LEVEL SECURITY` với policy fail-closed theo `current_setting('app.branch_id', true)` và chạy bằng role `analyst` (`NOBYPASSRLS`) qua `SET LOCAL` trong từng transaction. Đã kiểm thử 8 phép thử / 4 đường lách (`results/leak-20261207-171531.json`): rò connection pool, view owner, hàm `SECURITY DEFINER`, role `BYPASSRLS`. *Rủi ro còn lại:* lạm dụng tài khoản `etl_job` (`BYPASSRLS`) hoặc DBA/superuser, và lập trình viên tạo mới view/hàm sai chế độ — kiểm soát bằng PAM, kiểm toán định kỳ và cổng kiểm thử CI tự động ở Phần C4.
3. **Dữ liệu nhạy cảm và quyền xoá (Luật 91/2025/QH15 & NĐ 356/2025/NĐ-CP):** NĐ 356/2025/NĐ-CP Điều 4 khoản 1 điểm k xếp thông tin thẻ ngân hàng và lịch sử giao dịch là dữ liệu cá nhân nhạy cảm (Khoản 2 yêu cầu phân quyền chặt và bảo mật; Luật 91 Điều 27, 30 và NĐ 356 Điều 8, 9 yêu cầu quản trị rủi ro AI, ghi log mọi thao tác, báo cáo vi phạm trong 72 giờ). Embedding còn gắn `customer_id` trong bảng lineage nên chưa khử nhận dạng (Luật 91 Điều 2 khoản 1; mã hoá vẫn là dữ liệu cá nhân theo Điều 12 khoản 1). Xoá thực hiện bằng 1 câu lệnh `DELETE` theo `customer_id` qua bảng lineage; `erasure_lag_p99_s = 0.483 s` nhỏ hơn rất nhiều so với hạn phản hồi 02 ngày làm việc và thực hiện 20 ngày (NĐ 356 Điều 5 khoản 4) — nút thắt nằm ở quy trình xác minh/phê duyệt, không phải kỹ thuật. Vì `DELETE` chỉ tạo dead tuple, cần chạy `VACUUM` định kỳ kết hợp mã hoá lưu trữ (TDE/xoá khoá) để đáp ứng xoá bằng biện pháp an toàn, chặn khôi phục trái phép (Luật 91 Điều 14 khoản 3). Khi ngân hàng được giữ hồ sơ dù khách yêu cầu xoá theo Luật 91 Điều 14 khoản 2 và Điều 19 khoản 1 điểm b (phòng chống tội phạm/luật chuyên ngành, thông báo chủ thể theo Điều 14 khoản 5), hồ sơ giao dịch gốc lưu tại kho lưu trữ pháp lý cách ly, còn vector trong bộ nhớ tra cứu online được xoá hoặc tách khỏi luồng phục vụ thường quy.
4. **Vận hành theo TT 09/2020/TT-NHNN** *(cần rà soát văn bản sửa đổi bổ sung hiện hành trước khi ban hành chính thức)*: Hệ thống phê duyệt thẻ chạy 24/7 không chấp nhận ngừng ngoài kế hoạch nên tối thiểu thuộc **Cấp độ 3** (Điều 5 khoản 4 điểm c; lên **Cấp độ 4** nếu ≥ 10 triệu khách theo khoản 5 điểm b; thành phần tra vector mang cấp cao nhất theo khoản 7). Vector giao dịch được xếp loại **thông tin bí mật** (Điều 4 khoản 3, 4) nên bắt buộc mã hoá khi lưu trữ/truyền tải (Điều 8 khoản 3) và có DLP (Điều 8 khoản 4). Vận hành tận dụng hạ tầng Postgres sẵn có: tách môi trường dev/prod (Điều 20), sao lưu tự động 24h đưa ra nơi khác ngày làm việc kế tiếp và diễn tập khôi phục hằng năm (Điều 22), DR chuyển đổi ≤ 4 giờ (Điều 49–52), log tập trung 3 tháng trực tuyến + 1 năm sao lưu, đồng bộ giờ, admin không sửa log (Điều 26), tài khoản dịch vụ gắn cá nhân chịu trách nhiệm và quản trị qua PAM (Điều 28, 30). Nếu thêm Qdrant tách riêng, ngân hàng phải nhân đôi toàn bộ chi phí đánh giá an toàn (Điều 37, 42), sao lưu/DR 4h, mã hoá, PAM và tự xây lớp phân quyền thay RLS.
5. **Rollback (TT 09/2020 Điều 41):** Mọi thay đổi index đều tạo song song bằng `CREATE INDEX CONCURRENTLY` và điều hướng qua feature flag. Nếu giám sát shadow/canary phát hiện `catch@1%` giảm hoặc p99 tăng bất thường, chuyển cờ quay về index cũ hoặc tắt bước tra vector (chạy dự phòng bằng rule engine + mô hình ML sẵn có) trong **< 1–5 phút**, không downtime.
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng mobile money; (ii) Cohere 100K là đoạn văn Wikipedia, chỉ làm proxy độ khó 768 chiều; (iii) bài đo dùng closed-loop (coordinated omission) nên đánh giá thấp p99 so với open-loop thực tế; (iv) 100K vector (`185.6 MB`) nằm gọn trong RAM, ở quy mô 100 triệu giao dịch cần phân vùng thời gian hoặc chỉ mục đĩa (DiskANN); (v) load generator chạy chung máy vật lý với container.

## Ghi chú dùng AI

Đã sử dụng trợ lý AI để hỗ trợ rà soát tiến độ, gỡ lỗi kết nối `localhost` IPv6 trên Windows bằng `PGHOSTADDR=127.0.0.1` (không sửa tệp frozen).