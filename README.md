# Đồ án Cuối kỳ: Khoa học Dữ liệu (CSC17104)

## Đề tài: Phân tích và Khám phá Dữ liệu Game trên Nền tảng Steam

## 1. Thông tin Nhóm

| Họ và tên        | MSSV     |
| ---------------- | -------- |
| Phạm Xuân Duy    | 24120295 |
| Hà Lê Thanh Thúy | 24120461 |
| Lê Thanh Phong   | 24120409 |

> **Giảng viên hướng dẫn:** Giảng viên môn CSC17104 – Lập trình Khoa học Dữ liệu

---

## 2. Dataset

| Thông tin            | Chi tiết                                                                                                                                                                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên dataset**      | Steam Game Clean (`SteamGames.csv`)                                                                                                                                                                                                           |
| **Nguồn**            | [Kaggle — Steam Game Clean](https://www.kaggle.com/datasets/newnguyn/steam-game-clean) (dữ liệu gốc từ [Steam Store](https://store.steampowered.com/), mã nguồn crawler tại [GitHub UIT-Entropy/DS108](https://github.com/UIT-Entropy/DS108)) |
| **Tổ chức thu thập** | Chủ sở hữu: New Nguyễn (`newnguyn`), Tác giả: Le Thi Ha Phuong                                                                                                                                                                                |
| **Ngày thu thập**    | Công bố: 25/05/2026 — Cập nhật gần nhất (mốc cào): 13/06/2026                                                                                                                                                                                 |
| **License**          | MIT License _(mô tả và ảnh thumbnail thuộc về nhà phát triển/Valve, chỉ dùng cho mục đích học tập)_                                                                                                                                           |
| **Số dòng (gốc)**    | 29.931 dòng (29.789 `Appid` duy nhất)                                                                                                                                                                                                         |
| **Số cột**           | 18 cột                                                                                                                                                                                                                                        |
| **Sau làm sạch**     | 29.155 dòng × 22 cột (`SteamGames_Clean_3.csv`)                                                                                                                                                                                               |

**Các cột chính:** `Appid`, `Name`, `Type`, `ReleaseDate`, `Genres`, `Developers`, `Publishers`, `Description`, `price`, `Tags`, `ReviewScore`, `PositiveReview`, `NegativeReview`, `OsRequirement`, `MemoryRequirement`, `CpuRequirement`, `Rank`, `Thumbnail`.

**Notebook/phân tích công khai liên quan:**

- **`02_Cleaning_data_and_imputation` (New Nguyễn):** Tập trung vào pipeline làm sạch cơ bản, xử lý dữ liệu khuyết, chuẩn hóa text cấu hình (RAM, CPU) và dùng LLM chuẩn hóa tag. _Khác biệt:_ Nhóm tập trung vào phân tích thống kê suy luận, kiểm định giả thuyết và xây dựng mô hình học máy chống rò rỉ dữ liệu.
- **`Steam Games Market Analysis & EDA - First Release` (Dat Nguyen):** Thống kê mô tả bề mặt (univariate/bivariate EDA) về phân bố điểm số, giá bán và thể loại phổ biến. _Khác biệt:_ Nhóm đi sâu vào kiểm soát biến gây nhiễu (D4), định lượng độ không chắc chắn (D5) và kiểm tra độ vững (D6).
- **`03_exploratory_data_analysis` (New Nguyễn):** Khám phá tương quan tổng quan giữa giá, tỷ lệ đánh giá tích cực và thể loại/tag. _Khác biệt:_ Nhóm thiết kế các phân tích chuyên sâu hơn như tách hiệu ứng quy mô khỏi xu hướng thời gian (Q3), hồi quy WLS đa biến kèm hiệu chỉnh đa kiểm định FDR (Q4) và dự đoán trên dữ liệu tiền phát hành (Q5, Q6).

---

## 3. Danh sách Câu hỏi Nghiên cứu

> Nhóm có **3 thành viên** → **6 câu hỏi** (2 câu/người), gồm 4 câu phân tích Non-ML (phủ 5/6 tiêu chí D2–D6) và 2 câu Machine Learning.

| #   | Câu hỏi (tiêu đề ngắn)                                                                                                                           | Người phụ trách | Notebook                         | Tiêu chí           |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | -------------------------------- | ------------------ |
| Q1  | Xu hướng cấu hình tối thiểu (`hw_index`) theo quý từ 2014 và tác động đến tỷ lệ đánh giá tích cực khi kiểm soát năm & thể loại                   | Xuân Duy        | `notebooks/02_analysis_q1.ipynb` | D2, D3, D4, D5, D6 |
| Q2  | So sánh lượng review và tỷ lệ đánh giá tích cực giữa game tự phát hành và qua nhà xuất bản khi kiểm soát giá, năm, thể loại & cấu hình           | Xuân Duy        | `notebooks/02_analysis_q2.ipynb` | D3, D4, D5, D6     |
| Q3  | Mức độ tập trung lượt đánh giá (Gini, Top 1%, Top 10%) giai đoạn 2014–2025 sau chuẩn hóa cỡ mẫu và tác động của mốc Steam Direct (2017)          | Thanh Thúy      | `notebooks/02_analysis_q3.ipynb` | D2, D3, D4, D5, D6 |
| Q4  | Thể loại game nào có tỷ lệ đánh giá tích cực cao/thấp hơn đáng kể sau khi kiểm soát giá, năm, F2P, Early Access, quy mô review & nhà phát triển? | Thanh Thúy      | `notebooks/02_analysis_q4.ipynb` | D3, D4, D5, D6     |
| Q5  | Dự đoán game đạt tỷ lệ đánh giá tích cực `pos_rate >= 90%` từ dữ liệu tiền phát hành và xác định nhóm yếu tố ảnh hưởng nhất                      | Thanh Phong     | `notebooks/03_ml_q5.ipynb`       | ML                 |
| Q6  | Dự đoán giá bán game trả phí (`price > 0`) từ đặc điểm tiền phát hành và phân tích các nhóm game bị định giá cao/thấp (_overpriced/underpriced_) | Thanh Phong     | `notebooks/03_ml_q6.ipynb`       | ML                 |

---

## 4. Phân công công việc

| Thành viên  | Nhiệm vụ                                                                |
| ----------- | ----------------------------------------------------------------------- |
| Xuân Duy    | Q1 & Q2                                                                 |
| Thanh Thúy  | Thu thập & khám phá dữ liệu, Q3, Q4                                     |
| Thanh Phong | Pipeline preprocessing (crawler, vectorDB, normalization), Q5 & Q6 (ML) |

---

## 5. Kết quả Chính

- **[Q1 — Xu hướng cấu hình phần cứng (2014–2025)]:** _[Xuân Duy điền kết quả chính từ `02_analysis_q1.ipynb`: tốc độ tăng `hw_index` theo quý và chênh lệch `pos_rate` giữa nhóm cấu hình cao/thấp trong cùng năm & thể loại.]_
- **[Q2 — Tự phát hành vs. Nhà xuất bản bên thứ ba]:** _[Xuân Duy điền kết quả chính từ `02_analysis_q2.ipynb`: chênh lệch lượng review và `pos_rate` giữa game tự phát hành và qua publisher sau khi kiểm soát giá, năm, thể loại & cấu hình.]_
- **Q3 - Mức độ tập trung review (2014–2025):** Dù số lượng game phát hành mỗi năm tăng ~7 lần (từ 629 game năm 2014 lên 4.436 game năm 2025 trên 20.512 game), không có bằng chứng thống kê rõ rệt cho thấy mức độ tập trung review tăng lên sau khi chuẩn hóa quy mô về mẫu con `N = 600` game/năm. Thị trường Steam vốn đã tập trung rất cao từ đầu (Top 10% game luôn chiếm 77%–89% tổng review).
- **Q4 - Mức độ hài lòng theo thể loại:** Trên 19.446 game (`total_reviews >= 10`), sau khi kiểm soát giá, năm phát hành, F2P, Early Access, quy mô review và nhà phát triển kèm hiệu chỉnh đa kiểm định Benjamini–Hochberg ($q < 0{,}05$), chỉ có 3/10 thể loại khác biệt rõ rệt và giữ nguyên dấu ở cả 5 phân khúc giá: Indie cao hơn đáng kể, trong khi Action và Massively Multiplayer thấp hơn.
- **[Q5 & Q6 (ML) — Dự đoán `pos_rate >= 90%` & Định giá game trả phí]:** _[Thanh Phong điền tóm tắt hiệu năng mô hình tốt nhất so với baseline, nhóm đặc trưng quan trọng nhất và nhóm game bị định giá cao/thấp nổi bật từ `03_ml_q5.ipynb` và `03_ml_q6.ipynb`.]_
- **Phát hiện bất ngờ nhất (Q3 - Mốc Steam Direct 2017):** Trái với kỳ vọng phổ biến rằng việc mở cửa Steam Direct (2017) làm lượt quan tâm dồn mạnh hơn vào nhóm siêu phẩm, chênh lệch dương giữa giai đoạn 2017-2025 và 2014-2016 thực chất bị kéo bởi năm 2014 thấp bất thường. Khi bỏ năm 2014 để so 2017-2025 với 2015-2016, chênh lệch đổi dấu sang âm nhẹ trên cả 3 chỉ số, đồng thời khi loại 2 năm gần nhất (2024-2025), xu hướng tăng gần như biến mất ($p \ge 0{,}86$).

**Hạn chế:**

- **Về dữ liệu:** Dữ liệu chỉ là lát cắt tại một thời điểm duy nhất (13/06/2026) nên không theo dõi được số review của các game ở cùng một mốc tuổi. Cột `price` phản ánh giá sau giảm tại thời điểm cào (`price = 0` lẫn giữa Free-to-Play, demo và thiếu giá). Dữ liệu cấu hình phần cứng là văn bản tự do.
- **Về phương pháp:** `total_reviews` chỉ là biến đại diện cho mức độ quan tâm/hiển thị chứ không đo trực tiếp doanh thu, chuỗi thời gian 12 năm còn ngắn khiến kiểm định phi tham số (Mann–Kendall) có công suất thống kê thấp, các phân tích hồi quy và kiểm định chỉ phản ánh mối liên hệ thống kê, không khẳng định quan hệ nhân quả tuyệt đối.
- **Về phạm vi nghiên cứu:** Các phân tích chủ yếu tập trung vào sản phẩm `Type == 'game'` (đã loại DLC, Music, Hardware) giai đoạn 2014–2025 trên cửa hàng Steam (khu vực US), chưa đại diện cho toàn bộ thị trường game PC hoặc các nền tảng khác.

---

## 6. Cài đặt Môi trường

Dự án sử dụng **Conda** để quản lý môi trường (Python 3.12).

### Bước 1 — Tạo môi trường (chạy 1 lần)

```bash
conda env create -f environment.yml
```

### Bước 2 — Kích hoạt và mở Jupyter

```bash
conda activate ds-steam-game
jupyter notebook
```

> **VS Code**: Mở notebook bất kỳ → **Select Kernel** → chọn `Python (ds-steam-game)`

---

## 7. Cài đặt Dịch vụ (ChromaDB + Ollama) — Tùy chọn

Chỉ cần thiết nếu muốn chạy lại pipeline preprocessing từ đầu.

```bash
# Khởi động ChromaDB và Ollama qua Docker
docker compose up -d

# Tải các model cần thiết
docker exec ollama ollama pull nomic-embed-text-v2-moe qwen3.5:2b
```

> **Lưu ý:** `chroma-data/` (vector database đã tính sẵn) được chia sẻ riêng qua Google Drive vì không được commit lên Git. Tải về và đặt vào thư mục gốc dự án trước khi chạy notebook vectorDB.

---

## 8. Hướng dẫn Chạy Notebook theo Thứ tự

```
1. notebooks/01_collection_exploration.ipynb   ← Khám phá dữ liệu gốc
2. notebooks/02_analysis_q1.ipynb              ← Phân tích Q1 (Xuân Duy)
3. notebooks/02_analysis_q2.ipynb              ← Phân tích Q2 (Xuân Duy)
4. notebooks/02_analysis_q3.ipynb              ← Phân tích Q3 (Thanh Thúy)
5. notebooks/02_analysis_q4.ipynb              ← Phân tích Q4 (Thanh Thúy)
6. notebooks/03_ml_q5.ipynb                    ← ML Q5 (Thanh Phong)
7. notebooks/03_ml_q6.ipynb                    ← ML Q6 (Thanh Phong)
```

**Dữ liệu đầu vào chung:** `data/processed/StreamGames_Cleaned_01.csv`

- SHA-256: `7DE4DF5D2C80097DAE14249F22C93F6DDFC192B9E3524D248227DAE1B222EE3E`
- Kiểm tra: `Get-FileHash .\data\processed\StreamGames_Cleaned_01.csv -Algorithm SHA256` (PowerShell)

> **Notebook preprocessing** (`notebooks/preprocessing_experiments/021–024`) là pipeline tạo ra file cleaned trên. Không bắt buộc chạy lại — bắt đầu từ file cleaned dùng chung là đủ.

---

## 9. Cấu trúc Repository

```
NaN_FINALPROJECT_DATASCIENCE/
├── README.md                          ← File này
├── environment.yml                    ← Conda environment
├── LLM_USAGE.md                       ← Log sử dụng LLM của từng thành viên
├── compose.yml                        ← Docker Compose (ChromaDB + Ollama)
├── data/
│   ├── raw/                           ← Dữ liệu gốc (không commit)
│   └── processed/                     ← Dữ liệu đã xử lý (không commit)
├── src/
│   └── preprocess/
│       ├── imputation/                ← Crawler + ChromaDB retrieval
│       └── normalized/                ← Chuẩn hóa CPU, OS, giá, ngày...
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis_q1.ipynb ~ q4.ipynb
│   ├── 03_ml_q5.ipynb ~ q6.ipynb
│   └── preprocessing_experiments/
│       ├── 021_preprocess1_crawler.ipynb
│       ├── 022_preprocess1_vectordb.ipynb
│       ├── 023_preprocess1_norm_impu.ipynb
│       └── 024_preprocess1_deduplicate.ipynb
├── benchmark/
│   └── tags_retrieval.ipynb           ← Đánh giá hiệu năng ChromaDB retrieval
└── slides.pdf                         ← Slide trình bày
```
