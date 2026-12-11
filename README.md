# Hệ dựa trên ràng buộc cho bài toán gợi ý khóa học trực tuyến cho sinh viên

Mã nguồn đi kèm báo cáo cuối kỳ học phần **Hệ khuyến nghị** (mã đề tài tham khảo: D1).

- **Sinh viên:** Nguyễn Thế Anh – MSSV 23174600024
- **Lớp:** DHKL17A1HN – Khoa Khoa học ứng dụng, Trường Đại học Kinh tế - Kỹ thuật Công nghiệp (UNETI)
- **Giảng viên hướng dẫn:** Trần Bảo Trung

## Giới thiệu

Hệ thống gợi ý khóa học theo ba bước: (1) lọc bằng ràng buộc cứng, (2) xếp hạng bằng hàm hữu dụng đa thuộc tính 5 tiêu chí, (3) nới lỏng ràng buộc có kiểm soát bằng tập xung đột tối thiểu khi số khóa hợp lệ ít hơn K. Hệ thống được so sánh với 5 mô hình cơ sở (Random, Top-rated, Popularity-train, Content-based, Constraint-only).

## Dữ liệu

- Bộ dữ liệu: *Student Course Recommendation Dataset* (Kaggle, tác giả Dharmik)
  https://www.kaggle.com/dharmik9999/student-course-recommendation-dataset
- Tệp sử dụng: `Course_Recommendation_System_for_Students.csv` (5 000 bản ghi, 31 cột), đã có sẵn trong kho mã, cùng thư mục với notebook. Có thể tải lại từ trang Kaggle ở trên nếu cần.
- Dữ liệu không được chỉnh sửa; xem báo cáo (Mục 3) về các kiểm định chất lượng nhãn.

## Cách chạy

**Cách 1 – Google Colab (khuyến nghị)**

1. Mở notebook `BT_lon_HKN.ipynb` bằng nút "Open in Colab" hoặc liên kết Colab trong báo cáo.
2. Tệp CSV đã có sẵn trong kho mã, cùng thư mục với notebook. Nếu Colab báo không tìm thấy tệp, tải CSV từ trang Kaggle ở trên rồi tải lên phiên làm việc Colab.
3. Chọn **Runtime → Run all**.

**Cách 2 – Chạy cục bộ**

```bash
git clone https://github.com/03-NguyenTheAnh/he_khuyen_nghi_BT_Lon.git
cd he_khuyen_nghi_BT_Lon
pip install numpy pandas scipy matplotlib
jupyter notebook BT_lon_HKN.ipynb
```

Đặt tệp CSV cùng thư mục với notebook, rồi chạy toàn bộ các ô từ đầu đến cuối.

## Tái lập kết quả

- Môi trường tham chiếu: Python 3.12.3.
- Hạt giống ngẫu nhiên cố định `SEED = 42`, nên các bảng kết quả (Bảng 12–16 và Phụ lục B trong báo cáo) được tái lập.
- Đánh giá: 5-fold chia theo sinh viên, trọng số tiêu chí được tinh chỉnh trên tập kiểm định.

## Lưu ý về kết quả

Nhãn của bộ dữ liệu gần như độc lập với hồ sơ sinh viên và nhiều khả năng là dữ liệu tổng hợp, nên độ chính xác (Precision@5, NDCG@5) của mọi mô hình xấp xỉ mức ngẫu nhiên và **không thể khái quát sang hành vi học thực**. Điểm mạnh của phương pháp là đảm bảo ràng buộc (tỷ lệ vi phạm bằng 0) và khả năng giải thích. Chưa thử nghiệm trên dữ liệu thật (ví dụ MOOCCubeX, Coursera reviews).

## Cấu trúc kho mã

```
.
├── BT_lon_HKN.ipynb   # notebook chính: tiền xử lý, mô hình, thực nghiệm
├── README.md
└── (tùy chọn) Course_Recommendation_System_for_Students.csv
```
