# KhoaDev DDOS Tool v3.0

> ⚠️ **CẢNH BÁO**: Công cụ này chỉ dành cho mục đích nghiên cứu và kiểm thử bảo mật trong môi trường được phép. Tác giả không chịu trách nhiệm về bất kỳ hành vi sử dụng sai mục đích nào.

## 📌 Tổng quan

KhoaDev DDOS là công cụ kiểm thử tải mạnh mẽ với khả năng tấn công đa phương thức, tự động lấy proxy và ẩn IP. Được thiết kế để mô phỏng các cuộc tấn công DDoS trong môi trường kiểm thử an ninh mạng.

### ✨ Tính năng nổi bật

- **Đa phương thức tấn công**: HTTP Flood, Slowloris, UDP Flood
- **Proxy tự động**: Lấy proxy mới nhất từ nhiều nguồn miễn phí
- **Ẩn IP**: Spoof IP qua header X-Forwarded-For và X-Real-IP
- **Tối ưu đa luồng**: Hỗ trợ lên đến 2000+ luồng đồng thời
- **Theo dõi thời gian thực**: Hiển thị tốc độ gói tin (PPS) và trạng thái
- **User-Agent đa dạng**: Giả lập nhiều trình duyệt khác nhau
- **Path random**: Tự động tấn công nhiều đường dẫn khác nhau

## 🚀 Cài đặt

### Yêu cầu hệ thống
- Python 3.6+
- Pip (Python Package Manager)

### Cài đặt thư viện

```bash
pip install requests
