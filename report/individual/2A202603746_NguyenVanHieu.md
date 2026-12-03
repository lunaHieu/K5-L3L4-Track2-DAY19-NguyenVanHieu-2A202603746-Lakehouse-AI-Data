# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Văn Hiếu.
- MSSV: 2A202603746.
- Lớp: L3 · Track 2.
- Repo bài nộp: [K5-L3L4-Track2-DAY19-NguyenVanHieu-2A202603746-Lakehouse-AI-Data](https://github.com/lunaHieu/K5-L3L4-Track2-DAY19-NguyenVanHieu-2A202603746-Lakehouse-AI-Data).
- Commit code và bằng chứng: [023a616](https://github.com/lunaHieu/K5-L3L4-Track2-DAY19-NguyenVanHieu-2A202603746-Lakehouse-AI-Data/commit/023a616).
- Môi trường thực tế: Windows, Python 3.11.9, NumPy 2.0.2, pytest 8.4.2; sử dụng môi trường ảo `.venv`.

## 2. Tóm tắt cách làm

Bài làm triển khai TODO 1–7 trong [template.py](../../lab/src/template.py), gồm năm milestone core và stretch S1. M1 ghi run manifest để ghim snapshot cùng cấu hình model, dimension, prompt và index, sau đó đọc lại snapshot từ manifest trên đĩa. M2 đối chiếu quyền đọc/ghi qua direct path và catalog. M3 theo dõi dữ liệu và file qua logical delete, expire snapshot và orphan cleanup. M4 dùng khóa `(chunk_hash, model_id, dimension)` để tái sử dụng vector và giữ các dimension cùng tồn tại. M5 ghi dữ liệu theo nhóm bưu cục để quan sát partition pruning. S1 nâng bảng v2 lên v3 và kiểm tra time travel sau khi xóa một chunk.

Engine được cấp lưu metadata bằng JSON, dữ liệu bằng JSONL và mô phỏng deletion vector bằng sidecar JSON. Embedder tạo vector xác định bằng hash, không tải model Qwen và không đánh giá chất lượng embedding ngữ nghĩa. Warehouse mô phỏng không phải bảng Iceberg chuẩn để mở trực tiếp bằng DuckDB hoặc Spark.

## 3. Kết quả và bằng chứng

Code: [lab/src/template.py](../../lab/src/template.py).

Trong các lệnh dưới đây, `python` là `.\.venv\Scripts\python.exe`, chạy tại root repo.

Các lệnh kiểm tra tổng hợp và lưu log đã thực hiện trong PowerShell:

```powershell
python lab/tools/check_frozen.py
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch" 2>&1 | Tee-Object -FilePath lab/results/pytest-core.txt
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q 2>&1 | Tee-Object -FilePath lab/results/pytest-edge.txt
python lab/tools/test_lab.py lab/tests/autograder -m stretch -q 2>&1 | Tee-Object -FilePath lab/results/pytest-stretch.txt
```

| Kiểm tra             | Kết quả đã chạy                 | Bằng chứng                                                 |
| -------------------- | ------------------------------- | ---------------------------------------------------------- |
| Core M1–M5           | 8 passed, 2 deselected in 0.72s | [pytest-core.txt](../../lab/results/pytest-core.txt)       |
| Edge cases và FROZEN | 20 passed in 2.97s              | [pytest-edge.txt](../../lab/results/pytest-edge.txt)       |
| Stretch S1           | 2 passed, 8 deselected in 0.28s | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |

Kiểm tra toàn vẹn file khóa trên terminal trả về `FROZEN OK: 17/17 protected files match.`

### M1 — Time Travel và Run Manifest

`build_run_manifest` trả về đủ bảy trường của hợp đồng tái lập. `run_time_travel_proof` nạp corpus v1 và tính hash từng chunk, ghi manifest, cập nhật corpus v2 rồi đọc lại manifest từ đĩa để lấy snapshot lịch sử.

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -v`. Kết quả đã chạy: 2 passed, 8 deselected in 0.21s.

Các assertion đã đạt xác nhận chính sách COD ở snapshot cũ chứa `1.5%`, latest chứa `2.0%`, có tám hash lịch sử và snapshot hiện tại vẫn là snapshot v2. Thao tác đọc time travel không rollback bảng.

[run_manifest.json](../../lab/results/run_manifest.json) được tạo từ lần chạy M1 và sao chép nguyên trạng, có nội dung:

```json
{
  "run_id": "run-20261202-1610-001",
  "table": "logix.policy_chunks",
  "snapshot_id": 1001,
  "model_id": "Qwen3-Embedding-0.6B-LocalZeroKey",
  "dimension": 64,
  "prompt_version": "ops-assistant-v2.3",
  "index_version": "cosine-mrl64-v1"
}
```

Bằng chứng kiểm thử được lưu trong [log core](../../lab/results/pytest-core.txt).

### M2 — Direct Path và Catalog

Hàm nạp tám chunk vào bảng rồi tạo `DirectPathTableReader` từ metadata path. Thử ghi qua direct reader được bắt bằng `except PermissionError`. Sau đó bảng được mở lại bằng catalog và append thêm một chunk.

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -v`. Kết quả đã chạy: 1 passed, 9 deselected in 0.24s.

Các assertion đã đạt xác nhận direct path đọc tám dòng và từ chối ghi; catalog ghi được dòng thứ chín, snapshot sau ghi lớn hơn snapshot trước ghi. Việc commit được thực hiện bằng API catalog của engine, không ghi trực tiếp vào metadata.

Bằng chứng: [log core](../../lab/results/pytest-core.txt).

### M3 — Delete-But-Still-There

Chunk `CHUNK-RECALL-01` được append bằng commit riêng để nằm trong file vật lý riêng. Các trạng thái được ghi nhận ngay sau từng thao tác bằng `read_rows` và `Path.exists()`.

| Giai đoạn                 | Latest có chunk thu hồi | Snapshot trước delete đọc được | File thu hồi còn tồn tại |
| ------------------------- | ----------------------- | ------------------------------ | ------------------------ |
| Sau logical delete        | Không                   | Có, vẫn chứa chunk             | Có                       |
| Sau expire, trước cleanup | Không                   | Không, đọc gây `KeyError`      | Có                       |
| Sau orphan cleanup        | Không                   | Không                          | Không                    |

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -v`. Kết quả đã chạy: 2 passed, 8 deselected in 0.40s.

Các test xác nhận delete chỉ ẩn dữ liệu khỏi latest; expire loại snapshot khỏi metadata hiện hành; orphan cleanup mới xóa file không còn được snapshot sống tham chiếu.

Bằng chứng: [log core](../../lab/results/pytest-core.txt).

### M4 — Hash-Keyed Incremental Re-Embed

Hàm tạo tập khóa từ embeddings hiện có và sao chép các hàng cũ sang output. Với từng chunk, chỉ gọi embedder khi khóa `(chunk_hash, model_id, dimension)` chưa có, rồi thêm khóa ngay vào tập đã thấy để tránh tính trùng trong cùng lượt.

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -v`. Kết quả đã chạy: 2 passed, 8 deselected in 0.16s.

Các assertion đã đạt xác nhận lượt đầu ở 64d gọi embedder tám lần; cập nhật nội dung ở 64d chỉ gọi hai lần; chuyển sang 128d gọi tám lần. Kết quả giữ tổng cộng 18 hàng vector và đồng thời có dimension 64 và 128. Đây là kiểm chứng cơ chế tái sử dụng vector theo khóa, không phải đánh giá chất lượng truy hồi.

Bằng chứng: [log core](../../lab/results/pytest-core.txt).

### M5 — Partition Pruning

Bảng được tạo với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Tám chunk được nhóm theo `depot_id` và append từng nhóm riêng để tạo bốn data files. Hàm gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")` và trả số file cùng danh sách chunk ID đã sắp xếp.

Lệnh kiểm tra riêng: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -v`. Kết quả đã chạy: 1 passed, 9 deselected in 0.32s.

Các assertion đã đạt xác nhận tổng bốn file, bỏ qua ít nhất hai file, số file quét nhỏ hơn tổng số file và kết quả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. Bucket của engine dùng MD5 ổn định, không phải thuật toán bucket tương thích Iceberg production.

Bằng chứng: [log core](../../lab/results/pytest-core.txt).

### Stretch S1: v2→v3 (tùy chọn, +5)

Bảng bắt đầu ở format v2 và nạp tám chunk. Sau `upgrade_to_v3()`, hàm logical delete `CHUNK-SLA-04B`, đọc snapshot trước và sau delete, kiểm tra `_row_id` trong các hàng mới và sự tồn tại của file `puffin/dv-*.json`.

Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q`. Kết quả lưu log: 2 passed, 8 deselected in 0.28s.

Các test xác nhận format sau nâng cấp là 3, snapshot cũ đọc tám dòng, snapshot mới đọc bảy dòng, có row ID và sidecar JSON. Sidecar mô phỏng deletion vector, không phải Puffin binary chuẩn. Chưa chạy đối chiếu bằng DuckDB thật.

Bằng chứng: [log stretch](../../lab/results/pytest-stretch.txt). Phần này được đối chiếu riêng theo bonus tối đa +5, ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

Ở M4, sử dụng khóa ghép `(chunk_hash, model_id, dimension)` thay vì chỉ dùng `chunk_id`. Đầu vào là các chunk và embeddings đã có; đầu ra là toàn bộ hàng cũ cùng các vector còn thiếu. Khi nội dung thay đổi, hash mới tạo khóa mới; khi đổi model hoặc dimension, cấu hình mới cũng tạo khóa mới.

Cách này tránh gọi embedder cho nội dung và cấu hình đã có, đồng thời giữ vector 64d khi bổ sung 128d. Đánh đổi là số hàng lưu trữ tăng vì các phiên bản cũ được giữ lại. Bài thực hành chưa triển khai chính sách dọn vector cũ sau cutover.

## 5. Khó khăn và cách xử lý

Trong các lượt kiểm thử đã ghi nhận, chưa phát sinh lỗi thực thi sau khi triển khai từng milestone.

Quá trình triển khai được chia lần lượt M1 đến M5 rồi S1. Sau mỗi phần, tôi chạy test với bộ lọc tương ứng trước khi chuyển sang phần tiếp theo. Cuối cùng tôi chạy lại toàn bộ core, edge/FROZEN và stretch, lưu log riêng cho từng nhóm.

## 6. Tự đánh giá và sử dụng AI

| Checkpoint | Đối chiếu tiêu chí                                  | Trạng thái theo bằng chứng hiện có           |
| ---------- | --------------------------------------------------- | -------------------------------------------- |
| CP0        | Setup và toàn vẹn file khóa                         | Môi trường chạy được test; FROZEN 17/17 khớp |
| CP1 / M1   | Time travel và run manifest, 25 điểm                | Hai test M1 đạt; có manifest                 |
| CP2 / M2   | Direct path và catalog, 10 điểm                     | Test M2 đạt                                  |
| CP3 / M3   | Delete, expire và cleanup, 25 điểm                  | Hai test M3 đạt                              |
| CP4 / M4   | Incremental re-embed và vector coexistence, 25 điểm | Hai test M4 đạt                              |
| CP5 / M5   | Partition pruning, 15 điểm                          | Test M5 đạt                                  |
| S1         | Nâng v2→v3, bonus tối đa +5                         | Hai test stretch đạt                         |

Đối chiếu rubric, M1, M3 và M4 đều đạt các assertion bắt buộc; M2 và M5 cũng đạt kiểm thử. Phần chức năng đã hoàn thành đủ năm milestone core và S1. Điểm core được đánh giá trên thang 100; bonus S1 tối đa +5 được tính riêng. Chưa có kết quả chấm điểm hoặc vấn đáp của TA.

Công cụ AI sử dụng: Codex. AI hỗ trợ triển khai TODO 1–7 trong `template.py`, soạn bản báo cáo theo yêu cầu. Học viên trực tiếp chạy các lệnh kiểm thử trên máy, lưu log, tạo manifest và gửi kết quả để đối chiếu. Phần mô tả kết quả trong báo cáo dựa trên log thực tế và các assertion của bộ test được cấp.

## 7. Tài liệu tham khảo

- [README](../../README.md): phạm vi dự án và setup.
- [Student Guide](../../docs/student_guide.md), [Exercises](../../docs/exercises.md) và [Checkpoints](../../docs/CHECKPOINTS.md): yêu cầu và các bước triển khai.
- [Rubric](../../docs/RUBRIC.md), [Rules](../../docs/RULES.md) và [Submission](../../docs/SUBMISSION.md): tiêu chí, quy định và sản phẩm nộp.
- [Phạm vi mô phỏng](../../docs/references/README.md): giới hạn của engine và embedder.
- [Engine được cấp](../../lab/src/lakehouse_engine.py) và [autograder](../../lab/tests/autograder/test_lab.py): API và các assertion kiểm chứng hành vi.

Không sử dụng nguồn tài liệu hoặc code bên ngoài repo trong quá trình triển khai đã ghi nhận.
