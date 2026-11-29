# LLM Usage Log

Record each significant use of an LLM tool (tool, what you asked, how you used or changed the answer).
LLMs are used as a **tutor** only, not to write analysis, answers or reflections.

## Phạm Xuân Duy (24120295) — Q1 & Q2

| # | Tool | What I asked | How I used / changed the answer |
|---|------|--------------|---------------------------------|
| 1 | Gemini| Cách chuẩn hóa dữ liệu phần cứng (`MemoryRequirement`, `CPU_Rank`) và xử lý các giá trị nghi ngờ mặc định (như CPU_Rank = 2500, RAM bất thường) | Tự kiểm tra phân phối thực tế trên dataset (`SteamGames_Clean.csv`), tự chọn ngưỡng lọc (`total_reviews >= 30`, năm `2014–2026`) và viết thêm kịch bản loại các giá trị nghi ngờ ở Mục 6 để tự đối chiếu kết quả. |
| 2 | Gemini | Giải thích trực quan về kiểm soát biến nhiễu theo ô (`year × genre` ở Q1; `era × price_tier × hw_tier × genre` ở Q2), `pos_adj`, Mann-Whitney U và Bootstrap CI 95% | Tham khảo để hiểu bản chất phương pháp và tránh bẫy Simpson's Paradox; tự quyết định bỏ chỉ số Cliff's δ, giữ lại `Δ` (điểm %) và tỷ số `10^Δ` cho sát thực tế, đồng thời tự viết phần phân tích và giải thích cho từng biểu đồ. |
| 3 | Gemini | Gợi ý cú pháp `matplotlib` / `seaborn` vẽ biểu đồ xu hướng theo quý, heatmap theo năm × thể loại và biểu đồ phân khúc giá | Tự tùy chỉnh bố cục, nhãn trục, màu sắc, ngưỡng hiển thị (như bỏ nhãn ô có `< 10` game) và kiểm tra lại số liệu trực tiếp trên từng hình sau khi chạy notebook. |
| 4 | Gemin | Rà soát lỗi kỹ thuật, comment thừa và kiểm tra tính nhất quán số liệu trước khi hoàn thiện slide thuyết trình | Tự đối chiếu lại toàn bộ output trong `02_analysis_q1.ipynb` và `02_analysis_q2.ipynb`, tự biên tập nội dung slide ngắn gọn theo văn phong của mình và chuẩn bị phần trả lời vấn đáp. |
