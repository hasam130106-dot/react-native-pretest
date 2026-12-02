 BÀI THỰC HÀNH – ỨNG DỤNG GHI NHỚ NHANH

1. Giới thiệu

Ứng dụng Ghi nhớ nhanh được xây dựng bằng React Native và Expo.

Ứng dụng cho phép người dùng nhập nội dung, lưu nội dung và xóa nội dung khi cần.

2. Chức năng

- Hiển thị tiêu đề Ghi nhớ nhanh.
- Nhập nội dung bằng TextInput.
- Nhấn Lưu để lưu nội dung.
- Không lưu nội dung rỗng hoặc chỉ có khoảng trắng.
- Nhấn Xóa để xóa nội dung đã nhập và kết quả.
- Sử dụng useState để quản lý dữ liệu.

3. Giao diện ứng dụng

<img width="321" height="344" alt="image" src="https://github.com/user-attachments/assets/9fca6628-55fe-4479-b379-d659cb4dff68" />


4. Kết quả kiểm thử

- Nhập nội dung hợp lệ và nhấn Lưu.
<img width="334" height="281" alt="image" src="https://github.com/user-attachments/assets/5044f023-0a7b-448e-9c65-3bc41aacbb77" />


- Thử lưu nội dung rỗng.
<img width="326" height="280" alt="image" src="https://github.com/user-attachments/assets/137cf133-6ddb-4a9d-878b-d297c121d214" />


- Thử lưu nội dung chỉ có khoảng trắng.
<img width="321" height="306" alt="image" src="https://github.com/user-attachments/assets/cdbe1893-d0ab-40bd-bd19-2f73067fbc11" />


- Nhấn Xóa để kiểm tra chức năng xóa.

<img width="333" height="278" alt="image" src="https://github.com/user-attachments/assets/8b700105-d5ff-4443-8c4b-fed5246e2619" />


5. Công nghệ sử dụng

- React Native
- Expo Snack
- JavaScript
- useState

6. Cấu trúc thư mục

```text
GhiNhoNhanh/
├── App.js
├── README.md
└── images/
    ├── giao-dien.png
    └── ket-qua.png
```
Link expo: https://snack.expo.dev/@sam79vs/baikt45p

7. Kết luận

Ứng dụng giúp thực hành cách sử dụng State, xử lý sự kiện và cập nhật giao diện trong React Native.
