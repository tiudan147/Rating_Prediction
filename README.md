# Dự đoán điểm đánh giá đơn hàng (E-Commerce Review Score Prediction)

Dự án Machine Learning dự đoán điểm đánh giá (`review_score`) trên bộ dữ liệu [Synthetic U.S. E-Commerce Dataset (1M Orders)](https://www.kaggle.com/datasets/limjeongeun/synthetic-u-s-e-commerce-dataset-1m-orders).

## Cấu trúc thư mục

```text
.
├── data/          # Dữ liệu (không đẩy lên Git)
├── notebooks/     # Notebook EDA và notebook chạy trên Kaggle
├── src/           # Source code xử lý dữ liệu và huấn luyện mô hình
├── outputs/       # Model checkpoints, biểu đồ, kết quả (không đẩy lên Git)
├── PLAN.md        # Kế hoạch triển khai chi tiết
└── README.md
```

## Quy trình làm việc (Local -> GitHub -> Kaggle)

1. Code và cập nhật thay đổi ở máy cá nhân.
2. Push lên GitHub (`git push`).
3. Trên Kaggle Notebook, kéo code về bằng `!git clone <repo-url>` hoặc `!git pull` để chạy trực tiếp với dữ liệu tại `/kaggle/input/...`.

