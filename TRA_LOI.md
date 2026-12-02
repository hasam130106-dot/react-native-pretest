# PRE-TEST E1 — REACT NATIVE (E1-A)

- Mã sinh viên: CD-CNTT18A24
- Mã lớp: CNTT-K18
- Ngày thực hiện: 2026-12-02
- Môi trường: Expo Snack
- Hình thức: Open-book / No-AI; 45 phút; 100 điểm
- Giáo trình tham khảo: https://hoctructuyencntt.github.io/ltdd.html#bai-0
- Cam kết không dùng AI: Đã xác nhận

## PHẦN 1 — PHÂN TÍCH YÊU CẦU (20 ĐIỂM)

### 1.1. Đầu vào và kết quả hiển thị

Đầu vào: Nội dung nhập vào ô nhập liệu
Kết quả: Hiển thị nội dung đã lưu hoặc chưa lưu nội dung khi nhấn Xóa

### 1.2. Các state và vai trò

State 1: Lưu nội dung đang nhập. Ban đầu là chuỗi rỗng

State 2: Lưu nội dung đã lưu để hiển thị. Ban đầu là chưa lưu nội dung

### 1.3. Luồng nhập / Lưu / Xóa

-Nhập: Nội dung được lưu vào ô nhập liệu

-Nhấn lưu: Nếu có nội dung thì hiển thị nội dung đã nhập

-Nhấn xóa: Xóa nội dung và đưa kết quả về trạng thái ban đầu

### 1.4. Đầu vào không hợp lệ và cách xử lý

Tình huống: Người dùng nhấn Lưu khi ô nhập trống

Cách xử lý: Kiểm tra dữ liệu, nếu trống thì không lưu và giữ kết quả cũ

## PHẦN 2 — LẬP TRÌNH (35 ĐIỂM)

- Mã nguồn React Native: xem `App.js` cùng repository
- Link Expo Snack (nếu có): https://snack.expo.dev/@sam79vs/baikt45p

### Ghi chú triển khai

[Chưa trả lời]

## PHẦN 3 — PHÁT HIỆN VÀ SỬA LỖI (25 ĐIỂM)

### 3.1. Dòng / biểu thức lỗi

Hàm increase() chạy ngay khi mở ứng dụng, thay vì đợi người dùng nhấn nút

### 3.2. Nguyên nhân và hiện tượng có thể xảy ra

Đưa increase vào onPress để chỉ chạy khi nhấn nút. setCount sẽ cập nhật giá trị và hiển thị kết quả mới trên giao diện

### 3.3. Cách sửa

<Button title="Tăng" onPress={increase}/>

## PHẦN 4 — KIỂM THỬ (20 ĐIỂM)

### T1 — Dữ liệu hợp lệ

**Dữ liệu/trạng thái ban đầu:**

Ô nhập đang trống kết quả là chưa lưu nội dung

**Hành động:**

Nhập Xin chào rồi nhấn nút lưu

**Kết quả mong đợi:**

Hiển thị nội dung đã lưu: Xin chào

**Kết quả quan sát:**

Nội dung đã lưu: Xin chào

**Kết luận:** Đạt — đã kiểm chứng

### T2 — Chuỗi rỗng

**Dữ liệu/trạng thái ban đầu:**

Đã lưu nội dung Xin chào, ô nhập trống

**Hành động:**

xóa nội dung ô nhập, nhấn lưu

**Kết quả mong đợi:**

Kết quả cũ vẫn được giữ nguyên

**Kết quả quan sát:**

Kết quả cũ giữ nguyên

**Kết luận:** Đạt — đã kiểm chứng

### T3 — Chỉ có khoảng trắng

**Dữ liệu/trạng thái ban đầu:**

Đã lưu nội dung , ô nhập có vài dấu cách

**Hành động:**

Nhập  rồi nhấn nút lưu

**Kết quả mong đợi:**

Hiển thị nội dung đã lưu

**Kết quả quan sát:**

Nội dung đã lưu:

**Kết luận:** Đạt — đã kiểm chứng

### T4 — Xóa

**Dữ liệu/trạng thái ban đầu:**

Ô nhập có nội dung Xin chào, kết quả đã lưu nội dung

**Hành động:**

Ấn nút Xóa

**Kết quả mong đợi:**

Ô nhập được làm trống, kết quả hiển thị Chưa lưu nội dung

**Kết quả quan sát:**

Ô nhập trống

**Kết luận:** Đạt — đã kiểm chứng

## THÔNG TIN NỘP BÀI

- GitHub repository: https://github.com/hasam130106-dot/react-native-pretest/tree/main
- Commit khi hết giờ: [Chưa trả lời]
- Đã đưa App.js: Có
- Đã đưa TRA_LOI.md: Có
- Đã bổ sung README.md: Có

> Lưu ý: ghi rõ "Chưa kiểm chứng" nếu chưa thực hiện ca kiểm thử thực tế.
