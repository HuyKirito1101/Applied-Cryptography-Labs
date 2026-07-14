# Applied Cryptography Labs (Tên Môn Học)

[![C++](https://img.shields.io/badge/C++-17-blue.svg)](https://isocpp.org/)
[![Crypto++](https://img.shields.io/badge/Crypto++-8.9-red.svg)](https://cryptopp.com/)
[![OpenSSL](https://img.shields.io/badge/OpenSSL-3.0-brightgreen.svg)](https://www.openssl.org/)

## 📖 Giới thiệu
Đây là repository lưu trữ mã nguồn và báo cáo cho các bài thực hành (Labs) của môn học **[Tên môn học - ví dụ: Mật mã ứng dụng]** tại **Trường đại học Công nghệ Kỹ Thuật (HCMUTE)**. 
Repository bao gồm việc triển khai và kiểm thử các thuật toán mật mã, các giao thức bảo mật sử dụng ngôn ngữ C++.

## 🚀 Công nghệ sử dụng
- **Ngôn ngữ:** C++ (C++17/20)
- **Thư viện mật mã:** [Crypto++](https://cryptopp.com/), [OpenSSL](https://www.openssl.org/)
- **Thư viện phụ trợ:** [nlohmann/json](https://github.com/nlohmann/json) (Xử lý JSON)
- **Unit Test:** [Catch2](https://github.com/catchorg/Catch2)

## 📁 Cấu trúc Repository

Mỗi bài lab được đặt trong một thư mục riêng biệt với mã nguồn, tài liệu và `README.md` hướng dẫn chi tiết:

| Thư mục | Chủ đề / Mô tả ngắn gọn |
|---------|-------------------------|
| [📁 lab1](./lab1) | Cài đặt và sử dụng cơ bản Crypto++, Hash Functions, v.v. |
| [📁 lab3](./lab3) | Block Ciphers (AES, DES), Chế độ hoạt động (ECB, CBC) |
| [📁 lab4](./lab4) | Public Key Cryptography (RSA), Digital Signatures |
| [📁 lab5](./lab5) | Key Exchange (Diffie-Hellman), MAC, HMAC |
| [📁 lab6](./lab6) | Post-Quantum Signatures & Certificates (ML-DSA, ML-KEM)|
| [📁 Testing](./Testing) | Chứa các bài Unit Test với Catch2 |

*(Báo cáo tổng kết 5 bài lab được đính kèm tại file `24162044_All5Lab_report.docx`)*

## ⚙️ Hướng dẫn Build & Chạy (Ví dụ với CMake)

Để biên dịch các bài lab, bạn cần cài đặt **CMake** và một trình biên dịch C++ (như GCC, MSVC).

```bash
# 1. Clone repository
git clone https://github.com/username/Applied-Cryptography-Labs.git
cd Applied-Cryptography-Labs

# 2. Tạo thư mục build
mkdir build
cd build

# 3. Cấu hình CMake và Build
cmake ..
cmake --build .
```

*Lưu ý: Đối với các thư viện bên thứ 3 (OpenSSL, Crypto++), bạn cần cài đặt sẵn trên máy hoặc cấu hình đường dẫn chính xác.*

## 📜 Giấy phép & Cam kết học thuật
- Dự án tuân thủ quy tắc trung thực học thuật (xem `ACADEMIC_HONESTY.md` ở các lab).
- Mã nguồn chỉ mang tính chất tham khảo cho mục đích giáo dục.
