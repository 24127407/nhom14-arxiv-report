# Đồ án arXiv — Báo cáo Nhóm 14

Báo cáo tổng hợp kết quả thực hiện **Milestone 1** và **Milestone 2** cho đồ án môn học **Introduction to Data Science**: xây dựng kho ngữ liệu mã nguồn LaTeX đầy đủ của **20.000 bài báo arXiv** (`29.654` phiên bản), phân tích cấu trúc tài liệu, chuẩn hóa nội dung và tài liệu tham khảo làm nền tảng cho bài toán ghép nối (reference matching) ở Milestone 3.

## Thông tin chung

- **Nhóm thực hiện:** Nhóm 14
- **Kho mã nguồn:** [Harryyy603002/arxiv-project](https://github.com/Harryyy603002/arxiv-project)
- **Môi trường benchmark:** Google Colab (CPU-only, 2 vCPU, 12,7 GB RAM, Python 3.13)
- **Phạm vi dữ liệu được giao:** 20.000 arXiv ID phân bố trên 5 khối tháng (`2512.23231`–`2512.25075`, `2601.00001`–`2601.03155`, `2602.04870`–`2602.09869`, `2603.00580`–`2603.05579`, `2606.20734`–`2606.25733`)
- **Tính tái lập của báo cáo:** Toàn bộ bảng số liệu và biểu đồ tương tác Plotly trong sách được **sinh động lúc biên dịch Jupyter Book** từ dữ liệu tổng hợp trong thư mục `data/`, không dùng ảnh chụp tĩnh.

## Tổng quan kết quả chính

| Hạng mục | Milestone 1 — Crawling | Milestone 2 — Parsing |
|---|---|---|
| Quy mô đầu vào | `20.000` bài (`29.654` version kỳ vọng) | `20.000` bài (`29.654` version) |
| Tỷ lệ thành công | `19.886 / 20.000` bài (**99,43%**) · `29.530 / 29.654` version (**99,58%**) | `20.000 / 20.000` bài (**100,0%**) · parse TeX đạt **99,99%** |
| Kết quả thu / chuẩn hóa | Giảm **95,7%** dung lượng sau khi bỏ hình (`7,19 MB -> 309,4 KB`/bài); crawl reference đạt **99,22%** (`375.096` dòng có arXiv ID) | `9.757.558` elements (`-25,39%`), `13.049.551` cạnh hierarchy, `3.569.662` BibTeX (`-31,64%`), `13.964.568` cặp ứng viên M3 |
| Thời gian xử lý (wall-clock) | `43,92 giờ` (5 phiên Colab, TB `9,860 s/bài`) | `12,43 giờ` (TB `2,993 s/bài`, gồm giai đoạn `export`) |
| Bộ nhớ & Lưu trữ | Peak RAM `1.075,7 MB` · Corpus cuối `7.708,0 MB` (`7,53 GB`) | Peak RAM `2.206,9 MB` · 3 bảng Parquet chỉ `818,4 MiB` (nén **32,9×** so với JSON) |

## Nội dung các phần trong báo cáo

1. **[Milestone 1 - Crawling](./m1_crawling.ipynb)** — Thiết kế pipeline thu thập qua arXiv API (`arxiv.py` 4.x), tải mã nguồn `/src/{id}vN`, lọc hình ảnh giữ `.tex`/`.bib`, crawl reference qua Semantic Scholar API, thống kê độ bao phủ version, dung lượng trước/sau, phân tích lỗi `HTTP 429` và hiệu năng thời gian/RAM/đĩa qua 5 phiên Colab.
2. **[Milestone 2 - Parsing](./m2_parsing.ipynb)** — Phân tích cây phân cấp tài liệu LaTeX, chuẩn hóa 7 loại thành phần nội dung (`elements`), trích xuất & chuyển đổi `\bibitem` sang BibTeX, khử trùng lặp qua các version, sinh tập ứng viên cho bước ghép nối, xuất bảng Parquet và đo hiệu năng đa tiến trình.
3. **Milestone 3 - Matching** *(không nằm trong Jupyter Book này)* — Huấn luyện và đánh giá mô hình ghép nối tài liệu tham khảo theo độ đo `MRR@5`, được nộp riêng cùng mã nguồn, bộ dữ liệu Parquet trên Hugging Face và poster báo cáo.

## Các bảng dữ liệu đầu ra qua hai Milestone

| Milestone | Bảng (`*.parquet`) | Số dòng xuất bản | Vai trò chính |
|---|---|---|---|
| Milestone 1 | `papers` | `20.000` | Metadata cấp bài (`arxiv_id`, `title`, `authors`, `submission_date`, `revised_dates`, `venue`) |
| Milestone 1 | `references` | `375.096` | Các tài liệu tham khảo từ Semantic Scholar có gắn `externalIds.ArXiv` |
| Milestone 2 | `elements` | `9.757.558` | Các thành phần nội dung chuẩn hóa duy nhất sau khi khử trùng lặp qua version |
| Milestone 2 | `hierarchy` | `13.049.551` | Quan hệ cha–con `element_id -> parent_id` tái dựng cây cấu trúc theo từng version |
| Milestone 2 | `bibtex` | `3.569.662` | Tập mục BibTeX chuẩn hóa (từ `.bib` và `\bibitem`) sau khi khử trùng lặp theo bài |
