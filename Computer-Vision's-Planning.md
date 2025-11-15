### MỤC ĐÍCH:
Tự động trích xuất và điền các trường thông tin sản phẩm (tên, màu sắc, kiểu dáng, hoạ tiết) từ hình ảnh được tải lên, đơn giản hóa quy trình tạo sản phẩm mới, giúp giảm thiểu thao tác thủ công. 
### MỤC TIÊU:
Tạo ra một mô hình (model) có khả năng tự động trích xuất các đặc tính từ hình ảnh và điền các trường thông tin sản phẩm — cụ thể gồm tên sản phẩm, màu sắc, kiểu dáng và hoạ tiết từ ảnh sản phẩm do người dùng tải lên. Về mục tiêu cụ thể, mô hình đạt được: 
- Accuracy ≥ 90% cho phân loại loại sản phẩm trên tập kiểm thử chuẩn.
- Huấn luyện trên dataset ít nhất ≥ 9000 ảnh có nhãn đầy đủ (tên, màu sắc, kiểu, hoạ tiết), đa dạng về góc chụp, nền, độ sáng.
- Cung cấp API / service endpoint để tích hợp dễ dàng với hệ thống hiện có. 
- Tích hợp thành công với ứng dụng của dự án và nhận được phản hồi từ người dùng.

### Ý TƯỞNG:
Mô hình được xây dựng theo hướng Supervised Learning, sử dụng kiến trúc Sequential Model gồm các tầng xử lý nối tiếp nhau. Việc thiết kế và huấn luyện mô hình dựa trên kiến thức từ các môn học Thị giác máy tính (Computer Vision), Đại số tuyến tính (Linear Algebra – phép nhân ma trận, vector hóa dữ liệu), Mạng nơ-ron (Neural Networks).

### CÔNG NGHỆ SỬ DỤNG:
- **Thư viện**: TensorFlow
- **API**: Keras
- **Ngôn ngữ**: Python 

### THỜI GIAN THỰC HIỆN:
Giai đoạn 1 (Tháng 9/2025 – Tháng 10/2025): 
- Tìm hiểu các kiến thức cần thiết 
- Nghiên cứu yêu cầu của khách hàng
- Cài đặt môi trường phát triển 

Giai đoạn 2 (Tháng 11/2025 – Tháng 12/2025): 
- Thu thập dữ liệu 
- Xây dựng mô hình nhận diện màu sắc, huấn luyện và đánh giá kết quả.

Giai đoạn 3 (Tháng 1/2025 – Tháng 3/2025): 
- Thu thập dữ liệu 
- Xây dựng mô hình nhận diện kiểu dáng, huấn luyện và đánh giá kết quả.
- Xây dựng mô hình nhận diện hoạ tiết, huấn luyện và đánh giá kết quả.

Giai đoạn 4 (Tháng 4/2025 – Tháng 5/2025): 
- Deploy mô hình 
- Kết nối với ứng dụng chính 
- Kiểm thử thực tế và đánh giá 
- Báo cáo tổng kết
### CHI PHÍ DỰ KIẾN
Bao gồm cả chi phí host toàn bộ hệ thống: 1.330.000 đồng/năm - sử dụng VPS VN Pro 4 với các thông số dịch vụ như sau: 
* Intel Xeon E5-2696 V4
*  2 vCore
*  4Ram DDR4 ECC
*  30GB SSD Enterprise
*  200 Mbps Port Speed
*  Firewall Port 10 Gbps
*  IPv4/IPv6 Privaty