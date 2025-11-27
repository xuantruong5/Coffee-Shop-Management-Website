# Website Quản Lý Quán Cà Phê

Đây là một giải pháp phần mềm toàn diện được thiết kế để hỗ trợ việc vận hành và quản lý quán cà phê một cách hiệu quả. Hệ thống bao gồm Frontend hiện đại, Backend mạnh mẽ và tích hợp Chatbox thông minh.

## 🚀 Tính Năng Chính

*   **Quản Lý Bán Hàng (POS)**: Giao diện order thân thiện, hỗ trợ thanh toán nhanh chóng.
*   **Quản Lý Kho**: Theo dõi số lượng nguyên liệu, nhập xuất kho chi tiết.
*   **Quản Lý Nhân Sự**: Quản lý thông tin nhân viên, phân quyền truy cập.
*   **Thống Kê & Báo Cáo**: Xem báo cáo doanh thu, lợi nhuận, món bán chạy qua các biểu đồ trực quan.
*   **Chatbox AI**: Hỗ trợ trả lời tự động các câu hỏi của khách hàng về menu, giờ mở cửa, v.v.

## �️ Công Nghệ Sử Dụng

Dự án được xây dựng dựa trên các công nghệ hiện đại:

### Frontend (FE)
*   **Framework**: Vue.js 3
*   **Build Tool**: Vite
*   **UI Library**: Bootstrap 5
*   **Charts**: Chart.js, Vue-Chartjs
*   **HTTP Client**: Axios

### Backend (BE)
*   **Framework**: Laravel (PHP)
*   **Database**: MySQL (Mặc định của Laravel)

### Chatbox (AI)
*   **Language**: Python
*   **Libraries**: PyTorch, NLTK
*   **Server**: Flask (dự kiến trong `app.py`)

## ⚙️ Hướng Dẫn Cài Đặt

### 1. Backend (Laravel)

Yêu cầu: PHP >= 8.0, Composer.

```bash
cd BE/be_quanlycf

# Cài đặt các thư viện phụ thuộc
composer install

# Tạo file môi trường
cp .env.example .env

# Cấu hình thông tin Database trong file .env
# DB_DATABASE=...
# DB_USERNAME=...
# DB_PASSWORD=...

# Tạo key cho ứng dụng
php artisan key:generate

# Chạy migration để tạo bảng
php artisan migrate

# Khởi chạy server
php artisan serve
```

### 2. Frontend (Vue.js)

Yêu cầu: Node.js, NPM.

```bash
cd FE/quanlycf

# Cài đặt thư viện
npm install

# Chạy môi trường development
npm run dev
```

### 3. Chatbox (Python)

Yêu cầu: Python 3.x.

```bash
cd TrainChatbox/TrainChatBox

# Cài đặt các thư viện cần thiết (ví dụ)
pip install torch nltk flask

# Huấn luyện mô hình (nếu cần)
python train.py

# Chạy server chatbox
python app.py
```

## 🔮 Hướng Phát Triển

Trong tương lai, dự án dự kiến sẽ được mở rộng với các tính năng sau:

*   **Thanh Toán Online**: Tích hợp cổng thanh toán VNPay, Momo, ZaloPay.
*   **Ứng Dụng Di Động (Mobile App)**: Xây dựng app cho khách hàng đặt món và tích điểm (React Native/Flutter).
*   **Hệ Thống Gợi Ý (AI Recommendation)**: Đề xuất đồ uống dựa trên lịch sử gọi món của khách hàng.
*   **Quản Lý Đa Chi Nhánh**: Đồng bộ dữ liệu giữa nhiều cửa hàng trong chuỗi.
*   **Triển Khai Cloud**: Đưa hệ thống lên AWS/Google Cloud để đảm bảo tính sẵn sàng cao.

## 👥 Tác Giả

*   **Trần Xuân Trường** - *Developer*

---
*Dự án được phát triển với mục đích học tập và thực hành các công nghệ web hiện đại.*
