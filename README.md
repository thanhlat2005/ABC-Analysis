# Phân tích ABC sản phẩm E-commerce

Phân nhóm 18 subcategory sản phẩm làm đẹp và chăm sóc cá nhân theo **sản lượng bán**, để xác định nhóm hàng cần ưu tiên khi quản lý tồn kho, bán chéo và chiết khấu.

Notebook: [ABC_Analysis.ipynb](ABC_Analysis.ipynb)

## Kết quả chính

| Nhóm | Số subcategory | Sản lượng | Doanh số | Lợi nhuận | Chiết khấu TB |
|---|---:|---:|---:|---:|---:|
| **A** | 11 | 220.942 (79,5%) | 5.170.264 (79,3%) | 857.949 (80,5%) | 14,21% |
| **B** | 3 | 37.597 (13,5%) | 950.926 (14,6%) | 150.307 (14,1%) | 14,45% |
| **C** | 4 | 19.239 (6,9%) | 396.484 (6,1%) | 57.157 (5,4%) | 14,86% |

- **Nhóm A** tạo ra khoảng 80% sản lượng và lợi nhuận. Dẫn đầu là Nail care products (11,1% sản lượng).
- **Nhóm B** gồm hair colors and toners; foundations and concealers; candles, sprays, diffusers.
- **Nhóm C** gồm Body soaps and washes, Lipsticks, fragrances và Other. Nhóm này có chiết khấu trung bình cao nhất, nhưng chỉ hơn nhóm A khoảng 0,65 điểm phần trăm.
- Sản lượng phân bổ khá đều: cần 11/18 subcategory (61%) để đạt 80% sản lượng, nên dữ liệu ở cấp subcategory không tập trung theo tỷ lệ 80/20.

## Khuyến nghị

| Nhóm | Hành động |
|---|---|
| A | Ưu tiên quản trị tồn kho, tối ưu chuỗi cung ứng để tránh đứt hàng |
| B | Đẩy mạnh bán chéo (cross-selling) cùng sản phẩm nhóm A |
| C | Rà soát chiết khấu, loại bỏ dần các sản phẩm lưu kho quá lâu |

## Dữ liệu

| Bảng | Số dòng | Nội dung |
|---|---:|---|
| EcomSales | 51.290 | Đơn hàng: ngày, khách hàng, phân khúc, khu vực, số lượng, doanh số, chiết khấu, lợi nhuận |
| Product | 28.356 | Danh mục: mã sản phẩm, tên, category, subcategory |

Hai bảng không có dòng trùng lặp hay giá trị thiếu. Các mã sản phẩm không khớp với danh mục được gán nhãn Other (9 đơn vị sản lượng). Repo không kèm file dữ liệu.

## Phương pháp

1. Kiểm tra dữ liệu: kiểu dữ liệu, trùng lặp, giá trị thiếu.
2. Ghép EcomSales với Product theo ProductCode (left join).
3. Tính tổng sản lượng theo subcategory, sắp xếp giảm dần, tính tỷ trọng và tỷ trọng lũy kế.
4. Gán nhóm theo tỷ trọng lũy kế: A đến 80%, B từ trên 80% đến 95%, C trên 95%.
5. So sánh doanh số, lợi nhuận và chiết khấu giữa các nhóm.

## Cách chạy

Notebook được viết trên Google Colab và đọc dữ liệu từ Google Drive.

1. Mở ABC_Analysis.ipynb bằng Google Colab.
2. Đặt hai file CSV vào MyDrive/Dataset/, hoặc sửa đường dẫn trong cell đọc dữ liệu.
3. Chọn Runtime > Run all.

Nếu chạy trên máy cá nhân, bỏ cell mount Google Drive và cài thư viện:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Công cụ

Python 3.13, pandas 2.2.3, NumPy 2.4.6, Matplotlib 3.10.0, seaborn, Google Colab

## Tác giả

Nguyen Thanh Lat - [GitHub](https://github.com/thanhlat2005)
