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

Dữ liệu đầu vào: Nội dung người dùng nhập vào ô nhập liệu, bao gồm văn bản, nội dung rỗng hoặc chỉ chứa khoảng trắng
Kết quả giao diện: Hiển thị nội dung đã lưu sau khi loại bỏ khoảng trắng đầu và cuối. Nếu nội dung rỗng thì giữ kết quả cũ. Khi nhấn Xóa, ô nhập được làm trống và kết quả trở về trạng thái chưa lưu nội dung

### 1.2. Các state và vai trò

State 1: quản lý nội dung đang được người dùng nhập vào ô textInput. Giá trị ban đầu là chuỗi rỗng

State 2: quản lý nội dung đã lưu để hiển thị ở vùng kết quả. Giá trị ban đầu là chưa lưu nội dung

### 1.3. Luồng nhập / Lưu / Xóa

-Nhập: Nội dung được lưu vào ô nhập liệu
-Nhấn lưu: Nếu có nội dung thì hiển thị nội dung đã nhập
-Nhấn xóa: Xóa nội dung nhập và đưa kết quả về trạng thái ban đầu

### 1.4. Đầu vào không hợp lệ và cách xử lý

Tình huống: Người dùng để trống ô nhập liệu nhưng nhấn nút lưu
Cách xử lý: Kiểm tra dữ liệu trước khi cập nhật state. Nếu dữ liệu không hợp lệ thì không cập nhật kết quả đã lưu và hiển thị phản hồi phù hợp cho người dùng

## PHẦN 2 — LẬP TRÌNH (35 ĐIỂM)

- Mã nguồn React Native: xem `App.js` cùng repository
- Link Expo Snack (nếu có): https://snack.expo.dev/@sam79vs/baikt45p

### Ghi chú triển khai

[Chưa trả lời]

## PHẦN 3 — PHÁT HIỆN VÀ SỬA LỖI (25 ĐIỂM)

### 3.1. Dòng / biểu thức lỗi

Hàm increase() bị gọi ngay khi component hiển thị thay vì chờ người dùng nhấn nút, điều này làm state count thay đổi không đúng thời điểm và có thể khiến ứng dụng cập nhật liên tục

### 3.2. Nguyên nhân và hiện tượng có thể xảy ra

Truyền hàm increase vào onPress để hàm chỉ được thực hiện khi người dùng nhấn nút và setCount cập nhật state và giao diện hiển thị giá trị mới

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

hấn nút Xóa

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
