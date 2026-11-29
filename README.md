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
| **Sau làm sạch**     | 29.155 dòng × 22 cột (`SteamGames_Clean.csv`)                                                                                                                                                                                               |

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

- **Q1 — Xu hướng cấu hình phần cứng & đánh giá người chơi (2014–2026):** Yêu cầu cấu hình tối thiểu trên Steam tăng đều suốt 12 năm: chỉ số tổng hợp `hw_index` trung vị tăng hơn **3,4 lần** (từ `0,182` ở `2014Q1` lên `0,623` ở `2026Q1`), RAM tối thiểu đi theo từng nấc `1 GB → 2 GB → 4 GB` (nhóm ghi rõ model CPU lên tới `8 GB` giai đoạn 2025–2026). Khi đặt các game vào cùng năm và cùng thể loại (`121` ô / `15.448` game), nhóm cấu hình nặng có tỷ lệ đánh giá tích cực thấp hơn nhóm nhẹ **−4,30 điểm %** (`95% CI: [−4,50; −4,09]`, $p < 0{,}001$), lặp lại ở `9/10` thể loại và `94,2%` số ô (chênh mạnh nhất ở Racing: `−7,23` điểm %), đặc biệt nới rộng rõ từ năm 2023 trở đi.
- **Q2 — Tự phát hành vs. Nhà xuất bản bên thứ ba:** Khi so sánh công bằng trong cùng 4 điều kiện (`era × price_tier × hw_tier × genre`), game tự phát hành nhìn chung có ít review hơn một chút (**`0,85x`** trên `19.577` game) nhưng lại được khen cao hơn (**`+1,45` điểm %** trên `15.584` game). Điểm đáng chú ý là bức tranh đổi chiều theo tầm giá: ở nhóm dưới `$20`, nhà xuất bản giúp kéo thêm lượng review (`0,78x`–`0,83x`) nhưng game tự phát hành được cộng đồng chấm thoáng tay hơn (`+1,28`–`+1,67` điểm %); còn từ `$20+` trở lên, game tự phát hành lại nhỉnh hơn ở cả lượng review (**`1,22x`**) lẫn tỷ lệ khen (**`+2,13` điểm %**).
- **Q3 — Mức độ tập trung review (2014–2025):** Dù số lượng game phát hành mỗi năm tăng ~7 lần (từ 629 game năm 2014 lên 4.436 game năm 2025 trên 20.512 game), không có bằng chứng thống kê rõ rệt cho thấy mức độ tập trung review tăng lên sau khi chuẩn hóa quy mô về mẫu con `N = 600` game/năm. Thị trường Steam vốn đã tập trung rất cao từ đầu (Top 10% game luôn chiếm 77%–89% tổng review).
- **Q4 — Mức độ hài lòng theo thể loại:** Trên 19.446 game (`total_reviews >= 10`), sau khi kiểm soát giá, năm phát hành, F2P, Early Access, quy mô review và nhà phát triển kèm hiệu chỉnh đa kiểm định Benjamini–Hochberg ($q < 0{,}05$), chỉ có 3/10 thể loại khác biệt rõ rệt và giữ nguyên dấu ở cả 5 phân khúc giá: Indie cao hơn đáng kể, trong khi Action và Massively Multiplayer thấp hơn.
- **Q5 (ML) — Dự đoán game đạt `pos_rate >= 90%` trước khi ra mắt:** Chỉ dùng thông tin có sẵn lúc phát hành (chia tập theo nhà phát triển để tránh rò rỉ dữ liệu), cả `Logistic Regression` (`Test PR-AUC = 0,4954`, `F1 = 0,5274`) và `LightGBM` (`Test PR-AUC = 0,4981`, `F1 = 0,5245`) đều vượt rõ mốc `DummyClassifier` (`PR-AUC = 0,3413`, tăng ~45%). Nhóm chọn `Logistic Regression` để diễn giải vì gọn nhẹ mà hiệu năng gần như ngang bằng. Ba nhóm yếu tố ảnh hưởng mạnh nhất là **Thể loại & loại app (`Genres & Type`)**, **Phần cứng (`Hardware`)** và **Thời điểm phát hành (`Release Time`)** — trong đó game Indie/tự phát hành dễ đạt mốc `>= 90%` hơn, còn RAM yêu cầu cao hoặc thể loại phức tạp (MMO, Strategy, RPG) dễ bị chấm gắt hơn.
- **Q6 (ML) — Dự đoán giá bán game trả phí (`price > 0`) & phân tích lệch giá:** `LightGBM (Tuned)` cho kết quả tốt nhất trên tập Test độc lập với `MAE (log) = 0,5121` (giảm `22,1%` so với `Dummy Median`), $R^2 = 0{,}3692$, sai số thực tế **MAE = `$6,75`** và **Median AE = `$4,04`** (dự đoán sát nhất ở phân khúc phổ thông `$5–$10` với `MAE = $2,91`). Giá bán chịu ảnh hưởng lớn nhất từ **Mô tả game (`Description`)** và **Thể loại (`Genres & Type`)**. Khi soi phần dư, nhóm `Action`, `Violent`, `Gore` có xu hướng định giá thấp hơn dự đoán (`95% CI < 0`); còn các ca đắt bất thường rơi vào game niêm yết giá ảo (*fake price*), phần mềm thương mại bị gắn nhầm nhãn `game` hoặc gói DLC MMO giá cao.
- **Phát hiện bất ngờ nhất (Q3 - Mốc Steam Direct 2017):** Trái với kỳ vọng phổ biến rằng việc mở cửa Steam Direct (2017) làm lượt quan tâm dồn mạnh hơn vào nhóm siêu phẩm, chênh lệch dương giữa giai đoạn 2017-2025 và 2014-2016 thực chất bị kéo bởi năm 2014 thấp bất thường. Khi bỏ năm 2014 để so 2017-2025 với 2015-2016, chênh lệch đổi dấu sang âm nhẹ trên cả 3 chỉ số, đồng thời khi loại 2 năm gần nhất (2024-2025), xu hướng tăng gần như biến mất ($p \ge 0{,}86$).

**Hạn chế:**

- **Về dữ liệu:** Dữ liệu chỉ là lát cắt tại một thời điểm duy nhất (13/06/2026) nên không theo dõi được số review của các game ở cùng một mốc tuổi. Cột `price` phản ánh giá sau giảm tại thời điểm cào (`price = 0` lẫn giữa Free-to-Play, demo và thiếu giá). Dữ liệu cấu hình phần cứng là văn bản tự do.
- **Về phương pháp:** `total_reviews` chỉ là biến đại diện cho mức độ quan tâm/hiển thị chứ không đo trực tiếp doanh thu, chuỗi thời gian 12 năm còn ngắn khiến kiểm định phi tham số (Mann–Kendall) có công suất thống kê thấp, các phân tích hồi quy và kiểm định chỉ phản ánh mối liên hệ thống kê, không khẳng định quan hệ nhân quả tuyệt đối.
- **Về phạm vi nghiên cứu:** Các phân tích chủ yếu tập trung vào sản phẩm `Type == 'game'` (đã loại DLC, Music, Hardware) giai đoạn 2014–2025 trên cửa hàng Steam (khu vực US), chưa đại diện cho toàn bộ thị trường game PC hoặc các nền tảng khác.

---

## 6. Cài đặt Môi trường
Trước khi chạy, hãy lấy dữ liệu từ link Google Drive được cung cấp bên dưới. Thư mục dữ liệu trên Google Drive có dạng
```
data/
|___ data/      # chứa các data cần thiết để chạy
|___ chromadb/  # chứa vectordb
```

Tải nó về **giải nén**, **đặt 2 file trong thư mục đó ở gốc thư mục dự án**. Có thể lựa chọn **chạy từ đầu bao gồm cả tiền xử lý 1**, hoặc **chạy sau khi đã có vectordb** hoặc **bỏ qua tiền xử lý 1 và đi vào nội dung chính** vì đã có file `SteamGames_Clean_3.csv`.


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

**Bước 7 có thể được bỏ qua** qua bằng cách tải các file dữ liệu trực tiếp từ link Google drive cung cấp sẵn ở bên dưới.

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

**Dữ liệu đầu vào:**

1. Tải dữ liệu gốc `SteamGames.csv` từ [Kaggle — Steam Game Clean](https://www.kaggle.com/datasets/newnguyn/steam-game-clean) và đặt vào `data/raw/SteamGames.csv` (dùng cho `01_collection_exploration.ipynb`).
2. Đặt tập dữ liệu đã làm sạch (`29.155` dòng × `22` cột) vào `data/processed/SteamGames_Clean.csv` — toàn bộ 6 notebook phân tích (`Q1`–`Q6`) đều đọc chung từ đường dẫn này.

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
└── slides.pdf                         ← Slide trình bày
```

---

## 10. Tự đánh giá Cá nhân (Individual Reflection)

### Phạm Xuân Duy (24120295) — Q1 & Q2
- **Khó khăn gặp phải:** Dữ liệu phần cứng (`MemoryRequirement`, `CPU_Rank`) có nhiều giá trị bất thường hoặc mặc định (`CPU_Rank = 2500`, RAM sai đơn vị), dễ làm sai lệch kết luận; ngoài ra khi so sánh trực tiếp giữa hai nhóm rất dễ dính bẫy biến gây nhiễu (ví dụ game mới thường nặng hơn hoặc game `$20+` có hành vi khác game giá rẻ).
- **Cách vượt qua:** Chủ động kiểm tra phân phối từng biến, thiết kế bảng ô kiểm soát nhiều chiều (`year × genre` ở Q1 và 4 chiều ở Q2), chuẩn hóa về `pos_adj` / `log_rev_adj` và chạy thêm các kịch bản kiểm tra độ vững (bỏ giá trị nghi ngờ, đổi ngưỡng review, đổi định nghĩa tự phát hành).
- **Bài học rút ra:** Hiểu rõ hơn tầm quan trọng của việc kiểm soát biến nhiễu, không chỉ nhìn `p-value` trên mẫu lớn mà phải đi kèm độ lớn tác động thực tế (`Δ`, tỷ số `10^Δ`) và khoảng tin cậy Bootstrap 95%.
- **Cách sử dụng LLM:** Dùng LLM như gia sư để giải thích bản chất các kiểm định thống kê, gợi ý cú pháp vẽ biểu đồ và rà soát lỗi kỹ thuật trong notebook; tự kiểm chứng toàn bộ số liệu và tự quyết định ngưỡng lọc, chỉ số giữ lại cũng như phần diễn giải kết quả.

### Hà Lê Thanh Thúy (24120461) — Data Collection, EDA, Q3 & Q4
- **Khó khăn gặp phải:** Tập dữ liệu gốc có các điểm dễ gây nhầm lẫn như `price = 0` lẫn giữa game miễn phí và thiếu giá, trùng `Appid` bị ẩn do cột `Rank`, hay xu hướng tăng của chỉ số tập trung ở Q3 thực chất bị kéo bởi quy mô mẫu tăng và năm 2014 thấp bất thường.
- **Cách vượt qua:** Kiểm tra chéo trên dữ liệu thô, tách riêng nhóm `Unknown`, chuẩn hóa cỡ mẫu bằng lấy mẫu con `N = 600` game/năm kèm bootstrap có hoàn lại cho Q3, và áp dụng hồi quy WLS đa biến kèm hiệu chỉnh đa kiểm định Benjamini–Hochberg cho Q4.
- **Bài học rút ra:** Một phát hiện ban đầu tưởng rõ ràng có thể đảo chiều hoàn toàn khi kiểm tra độ nhạy (như mốc Steam Direct 2017); sự chặt chẽ trong bước EDA và kiểm tra độ vững giúp tránh kết luận vội vàng.
- **Cách sử dụng LLM:** Dùng LLM để tham khảo khung phương pháp, rà soát lỗi kỹ thuật (như công thức bootstrap, lỗi trùng cột trong vòng lặp D6) và ôn tập khái niệm thống kê; tự chạy kiểm chứng mọi con số trên dữ liệu thực tế và tự rút gọn mô hình cho dễ thuyết trình.

### Lê Thanh Phong (24120409) — Pipeline Preprocessing, Q5 & Q6 (ML)
- **Khó khăn gặp phải:** Dữ liệu phần cứng và thể loại/tags ở dạng văn bản tự do, thiếu và không đồng nhất; khi làm bài toán ML phải tránh rò rỉ dữ liệu từ các cột hậu phát hành và tránh việc cùng một nhà phát triển xuất hiện ở cả Train lẫn Test.
- **Cách vượt qua:** Xây dựng pipeline chuẩn hóa dạng module trong `src/preprocess/`, kết hợp ChromaDB + Ollama (có benchmark riêng) để xử lý `Genres`/`Tags`, đồng thời dùng `StratifiedGroupKFold` / `GroupShuffleSplit` theo nhà phát triển và đưa toàn bộ tiền xử lý vào `scikit-learn Pipeline`.
- **Bài học rút ra:** Chia tập đúng bản chất dữ liệu và phân tích lỗi (Error Analysis) mang lại nhiều thông tin thực tế hơn việc chỉ tối ưu điểm số — giúp phát hiện ra các ca game niêm yết giá ảo (*fake price*) và phần mềm bị gắn nhầm nhãn `game`.
- **Cách sử dụng LLM:** Dùng LLM để hỗ trợ viết regex chuẩn hóa văn bản, tham khảo cách cài đặt *Grouped Permutation Importance* và kiểm tra *Concept Drift*; tự thiết kế cấu trúc pipeline, tự kiểm thử và tự tổng hợp đánh giá cho hai bài toán ML.


## 11. Đường dẫn

Google Drive chứa data: https://drive.google.com/drive/folders/1Jy80OMhUsyW5hm1OW9ucAydU08tgfJ0Q?usp=drive_link

Link Github repository dự án: https://github.com/thanhThuy0806/NaN_FINALPROJECT_DATASCIENCE.git