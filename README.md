<div align="center">

# 📊 Phân tích ABC sản phẩm E-commerce

**Nhóm hàng nào cần ưu tiên tồn kho, bán chéo và rà soát chiết khấu?**

<img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
<img src="https://img.shields.io/badge/pandas-2.2.3-150458?logo=pandas&logoColor=white" alt="pandas 2.2.3">
<img src="https://img.shields.io/badge/NumPy-2.4.6-013243?logo=numpy&logoColor=white" alt="NumPy 2.4.6">
<img src="https://img.shields.io/badge/Matplotlib-3.10.0-11557C" alt="Matplotlib 3.10.0">
<img src="https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white" alt="Google Colab">

[Xem notebook](ABC_Analysis.ipynb) · [Kết quả](#-kết-quả-chính) · [Khuyến nghị](#-khuyến-nghị) · [Cách chạy](#-cách-chạy)

</div>

## 🎯 Tổng quan

Dự án phân nhóm 18 subcategory sản phẩm làm đẹp và chăm sóc cá nhân theo **sản lượng bán**, dựa trên 51.290 dòng đơn hàng.

| Sản lượng | Doanh số | Lợi nhuận | Subcategory |
|:---:|:---:|:---:|:---:|
| **277.778** | **6.517.674** | **1.065.414** | **18** |

## 📈 Kết quả chính

<p align="center">
  <img src="images/abc_chart.svg" alt="Đường sản lượng tích lũy của 18 subcategory theo ba vùng A, B, C" width="850">
</p>

| Nhóm | Số subcategory | Sản lượng | Doanh số | Lợi nhuận | Chiết khấu TB |
|---|---:|---:|---:|---:|---:|
| 🟢 **A** | 11 | 220.942 (79,5%) | 5.170.264 (79,3%) | 857.949 (80,5%) | 14,21% |
| 🟡 **B** | 3 | 37.597 (13,5%) | 950.926 (14,6%) | 150.307 (14,1%) | 14,45% |
| 🔴 **C** | 4 | 19.239 (6,9%) | 396.484 (6,1%) | 57.157 (5,4%) | 14,86% |

- **Nhóm A là nhóm cốt lõi**, tạo ra khoảng 80% sản lượng và lợi nhuận. Dẫn đầu là Nail care products (11,1% sản lượng).
- **Sản lượng phân bổ khá đều:** cần 11/18 subcategory (61%) để đạt 80% sản lượng, nên dữ liệu ở cấp subcategory không tập trung theo tỷ lệ 80/20.
- **Nhóm C có chiết khấu trung bình cao nhất**, nhưng chỉ hơn nhóm A khoảng 0,65 điểm phần trăm.

<details>
<summary><b>Xem chi tiết 18 subcategory</b></summary>

| # | Subcategory | Sản lượng | Tỷ trọng | Lũy kế | Nhóm |
|---:|---|---:|---:|---:|:---:|
| 1 | Nail care products | 30.869 | 11,1% | 11,1% | 🟢 A |
| 2 | shampoos and conditioners | 24.311 | 8,8% | 19,9% | 🟢 A |
| 3 | bath oils, bubbles and soaks | 22.529 | 8,1% | 28,0% | 🟢 A |
| 4 | hand creams | 22.317 | 8,0% | 36,0% | 🟢 A |
| 5 | body moisturizers | 21.107 | 7,6% | 43,6% | 🟢 A |
| 6 | vitamins and supplements | 18.977 | 6,8% | 50,4% | 🟢 A |
| 7 | Eye shadows and pencils | 18.530 | 6,7% | 57,1% | 🟢 A |
| 8 | face moisturizing products | 17.232 | 6,2% | 63,3% | 🟢 A |
| 9 | face masks and exfoliators | 16.794 | 6,0% | 69,4% | 🟢 A |
| 10 | brushes and applicators | 14.386 | 5,2% | 74,5% | 🟢 A |
| 11 | Accessories | 13.890 | 5,0% | 79,5% | 🟢 A |
| 12 | hair colors and toners | 13.705 | 4,9% | 84,5% | 🟡 B |
| 13 | foundations and concealers | 12.478 | 4,5% | 89,0% | 🟡 B |
| 14 | candles, sprays, diffusers | 11.414 | 4,1% | 93,1% | 🟡 B |
| 15 | Body soaps and washes | 9.951 | 3,6% | 96,7% | 🔴 C |
| 16 | Lipsticks | 5.911 | 2,1% | 98,8% | 🔴 C |
| 17 | fragrances | 3.368 | 1,2% | 100,0% | 🔴 C |
| 18 | Other | 9 | 0,0% | 100,0% | 🔴 C |

</details>

## 💡 Khuyến nghị

| Nhóm | Hành động |
|---|---|
| 🟢 **A** | Ưu tiên quản trị tồn kho, tối ưu chuỗi cung ứng để tránh đứt hàng |
| 🟡 **B** | Đẩy mạnh bán chéo (cross-selling) cùng sản phẩm nhóm A |
| 🔴 **C** | Rà soát chiết khấu, loại bỏ dần các sản phẩm lưu kho quá lâu |

## 🔍 Phương pháp

```mermaid
flowchart LR
  A[Kiểm tra dữ liệu] --> B[Ghép EcomSales và Product]
  B --> C[Tổng sản lượng theo subcategory]
  C --> D[Tính tỷ trọng lũy kế]
  D --> E[Gán nhóm A, B, C]
  E --> F[So sánh doanh số, lợi nhuận, chiết khấu]
```

Ngưỡng theo tỷ trọng sản lượng lũy kế: **A** đến 80%, **B** từ trên 80% đến 95%, **C** trên 95%.

## 🗂️ Dữ liệu

| Bảng | Số dòng | Nội dung |
|---|---:|---|
| EcomSales | 51.290 | Đơn hàng: ngày, khách hàng, phân khúc, khu vực, số lượng, doanh số, chiết khấu, lợi nhuận |
| Product | 28.356 | Danh mục: mã sản phẩm, tên, category, subcategory |

Hai bảng không có dòng trùng lặp hay giá trị thiếu. Mã sản phẩm không khớp với danh mục được gán nhãn Other (9 đơn vị sản lượng). Repo không kèm file dữ liệu.

## 🚀 Cách chạy

1. Mở ABC_Analysis.ipynb bằng Google Colab.
2. Đặt hai file CSV vào MyDrive/Dataset/, hoặc sửa đường dẫn trong cell đọc dữ liệu.
3. Chọn **Runtime > Run all**.

Nếu chạy trên máy cá nhân, bỏ cell mount Google Drive, sửa đường dẫn CSV và cài thư viện:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 👤 Tác giả

**Nguyen Thanh Lat** · [GitHub](https://github.com/thanhlat2005) · [LinkedIn](https://www.linkedin.com/in/nguyenthanhlat2k5)
