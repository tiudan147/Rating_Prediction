# Kế hoạch dự án: Dự đoán điểm đánh giá đơn hàng (1M Orders)

- **Bộ dữ liệu**: [Synthetic U.S. E-Commerce Dataset (1M Orders)](https://www.kaggle.com/datasets/limjeongeun/synthetic-u-s-e-commerce-dataset-1m-orders)
- **Mục tiêu**: Xây dựng mô hình dự đoán `review_score` dựa trên dữ liệu đa bảng của sàn thương mại điện tử (~1 triệu đơn hàng, 2019–2025).
- **Quy trình làm việc**: Code ở Local -> Push lên GitHub -> Pull về Kaggle để chạy với toàn bộ dữ liệu.

---

## Giai đoạn 1: Khởi tạo khung dự án & Kết nối GitHub - Kaggle
- [x] Tạo khung thư mục đơn giản (`data/`, `notebooks/`, `src/`, `outputs/`), `.gitignore`, `README.md`, `PLAN.md`.
- [ ] Khởi tạo Git ở local và push lên GitHub.
- [ ] Tạo Kaggle Notebook gắn dataset `limjeongeun/synthetic-u-s-e-commerce-dataset-1m-orders` và kiểm tra luồng `git clone` / `git pull` từ GitHub về Kaggle.

## Giai đoạn 2: Khám phá dữ liệu (EDA trên Kaggle)
- [ ] Kiểm tra 8 bảng CSV (`orders`, `order_items`, `order_reviews`, `order_payments`, `customers`, `products`, `sellers`, `geolocation`), số dòng, cột và mức RAM tiêu thụ.
- [ ] Kiểm tra phân phối biến mục tiêu `review_score` (tỷ lệ 1–5 sao, độ mất cân bằng lớp).
- [ ] Kiểm tra giá trị thiếu (missing values), trùng lặp, và quan hệ 1-nhiều giữa `orders` với `order_items` / `order_payments` / `order_reviews`.
- [ ] Khảo sát các yếu tố liên quan mạnh tới `review_score` (trễ giao hàng, phí ship, giá đơn hàng, khoảng cách, danh mục sản phẩm...).

## Giai đoạn 3: Chốt định nghĩa bài toán & Chiến lược Validation
- [ ] Chốt phạm vi đầu vào: chỉ dùng thông tin đơn hàng & vận chuyển (dự đoán trước khi khách review) hay có dùng thêm text (`review_comment_title`, `review_comment_message`).
- [ ] Chốt dạng bài toán & metric đánh giá (Multi-class Classification, Regression/Ordinal, hay Binary Classification).
- [ ] Chốt chiến lược chia tập Train / Validation / Test (ưu tiên **Time-based split** theo thời gian đặt hàng hoặc Stratified/Group split để tránh rò rỉ dữ liệu).

## Giai đoạn 4: Tiền xử lý & Tạo đặc trưng (Feature Engineering)
- [ ] Tối ưu kiểu dữ liệu (`int32`, `float32`, `category`) khi đọc CSV để tránh tràn RAM trên Kaggle.
- [ ] Aggregate các bảng 1-nhiều (`order_items`, `order_payments`, `geolocation`) về cấp `order_id` trước khi gộp bảng.
- [ ] Xây dựng các nhóm đặc trưng chính:
  - **Thời gian & Giao hàng**: độ trễ giao hàng (`actual - estimated`), thời gian duyệt đơn, thời gian vận chuyển, cờ giao muộn.
  - **Giá & Thanh toán**: tổng giá trị đơn, tổng phí ship, tỷ lệ `freight / price`, số lượng item, loại & số kỳ thanh toán.
  - **Địa lý**: khoảng cách giữa khách hàng và người bán (từ tọa độ ZIP code), cờ cùng bang / khác bang.
  - **Lịch sử (chống leakage)**: thống kê điểm trung bình / tỷ lệ giao trễ quá khứ của `seller_id`, `product_category_name` (tính theo thời gian hoặc out-of-fold).

## Giai đoạn 5: Huấn luyện Baseline & Cải tiến mô hình
- [ ] Dựng mô hình **Baseline** đơn giản để kiểm tra pipeline đầu-cuối và lấy điểm mốc so sánh.
- [ ] Thử nghiệm & so sánh nhiều mô hình (ví dụ: Logistic Regression / Random Forest, LightGBM, CatBoost, XGBoost...).
- [ ] Xử lý mất cân bằng lớp (nếu cần) và tinh chỉnh siêu tham số.
- [ ] Thử nghiệm kết hợp mô hình (Ensemble / Blending) nếu cải thiện rõ rệt trên tập validation.

## Giai đoạn 6: Đánh giá, Giải thích mô hình & Báo cáo
- [ ] Đánh giá cuối cùng trên tập Test (metrics, confusion matrix, phân tích lỗi).
- [ ] Phân tích Feature Importance / SHAP để giải thích yếu tố nào ảnh hưởng mạnh nhất đến điểm đánh giá.
- [ ] Chạy lại toàn bộ pipeline sạch sẽ từ đầu đến cuối trên Kaggle và hoàn thiện tài liệu báo cáo.
