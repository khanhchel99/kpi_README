# KPI Tracker — Hướng dẫn sử dụng

Hệ thống theo dõi KPI cho nhóm / phòng ban.

---

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Dành cho Admin](#2-dành-cho-admin)
   - [Đăng ký tài khoản](#21-đăng-ký-tài-khoản)
   - [Đăng nhập](#22-đăng-nhập)
   - [Tạo nhóm mới](#23-tạo-nhóm-mới)
   - [Cài đặt nhóm](#24-cài-đặt-nhóm)
   - [Quản lý mục tiêu KPI](#25-quản-lý-mục-tiêu-kpi)
   - [Xem Dashboard](#26-xem-dashboard)
   - [Quên mật khẩu](#27-quên-mật-khẩu)
3. [Dành cho Nhân viên](#3-dành-cho-nhân-viên)
   - [Đăng nhập & khai báo KPI](#31-đăng-nhập--khai-báo-kpi)

---

## 1. Tổng quan

KPI Tracker có **2 vai trò** chính:

| Vai trò | Mô tả |
|---------|-------|
| **Admin** | Tạo nhóm, quản lý nhân viên / phòng / KPI, đặt mục tiêu, xem báo cáo |
| **Nhân viên** | Khai báo kết quả KPI hàng tháng |

Truy cập trang chủ → chọn vai trò phù hợp.

---

## 2. Dành cho Admin

### 2.1. Đăng ký tài khoản

1. Truy cập trang chủ → bấm **"Tôi là Admin, muốn kiểm tra KPI / tạo nhóm"**
2. Bấm **"Đăng ký"** ở cuối trang đăng nhập
3. Điền thông tin:
   - **Email**: Email đăng nhập (dùng làm tài khoản)
   - **Mật khẩu**: Tối thiểu 6 ký tự
   - **Xác nhận mật khẩu**: Nhập lại mật khẩu
   - **Mã PIN khôi phục**: 4–6 chữ số (dùng khi quên mật khẩu, **hãy ghi nhớ mã này**)
   - **Xác nhận mã PIN**: Nhập lại mã PIN
4. Bấm **"Đăng ký"** → hệ thống tự động đăng nhập và chuyển đến trang quản lý

> ⚠️ **Quan trọng:** Ghi nhớ mã PIN khôi phục! Đây là cách duy nhất để lấy lại mật khẩu nếu bạn quên.

### 2.2. Đăng nhập

1. Truy cập trang chủ → bấm **"Tôi là Admin..."**
2. Nhập **Email** và **Mật khẩu**
3. Bấm **"Đăng nhập"**

### 2.3. Tạo nhóm mới

Sau khi đăng nhập, bạn sẽ thấy trang quản lý admin:

1. Ở mục **"Tạo nhóm mới"**, nhập:
   - **Tên nhóm**: Ví dụ: `Phòng Kinh doanh`
   - **Mã nhóm**: Mã ngắn gọn, không dấu. Ví dụ: `kinhdoanh`
     - Mã nhóm dùng để nhân viên đăng nhập, nên chọn mã dễ nhớ
2. Bấm **"Tạo nhóm"**
3. Nhóm mới xuất hiện trong danh sách → bấm vào tên nhóm để vào quản lý

### 2.4. Cài đặt nhóm

Bấm vào nhóm → chọn tab **"Cài đặt"**. Có 3 phần:

#### a) Quản lý Nhân viên

1. Bấm **"+ Thêm"** để mở form
2. Nhập thông tin:
   - **Mã NV**: Mã nhân viên (ví dụ: `NV001`). Nhân viên sẽ dùng mã này để đăng nhập khai báo KPI
   - **Tên nhân viên**: Họ tên đầy đủ
   - **Phòng**: Chọn phòng ban (cần tạo phòng trước)
3. Bấm **"Thêm"**
4. Để vô hiệu hóa nhân viên nghỉ việc, bấm **"Vô hiệu hóa"** ở cột Hành động

#### b) Quản lý Phòng ban

1. Bấm **"+ Thêm"** để mở form
2. Nhập **Tên Phòng** (ví dụ: `Kế toán`, `Kinh doanh`)
3. Bấm **"Thêm"**

> 💡 **Tạo phòng trước, rồi mới thêm nhân viên**, vì khi thêm nhân viên cần chọn phòng.

#### c) Định nghĩa KPI

1. Bấm **"+ Thêm"** để mở form
2. Nhập thông tin:
   - **Mã KPI**: Mã ngắn gọn (ví dụ: `revenue`, `orders`)
   - **Tên KPI**: Tên hiển thị (ví dụ: `Doanh thu`, `Số đơn hàng`)
   - **Đơn vị**: Tùy chọn (ví dụ: `VNĐ`, `đơn`, `%`)
3. Bấm **"Thêm"**

### 2.5. Quản lý mục tiêu KPI

Chọn tab **"Tổng quan nhân viên"**:

1. Chọn **tháng** ở góc trên phải (mặc định là tháng hiện tại)
2. Bảng hiển thị tất cả nhân viên × KPI
3. Ở cột **Mục tiêu**, nhập giá trị mục tiêu cho từng nhân viên / KPI
4. Khi có thay đổi, thanh thông báo vàng xuất hiện → bấm **"Lưu mục tiêu"**
5. Cột **Kết quả** hiển thị giá trị nhân viên đã khai báo
6. Cột **% HT** hiển thị tỉ lệ hoàn thành (Kết quả / Mục tiêu × 100%)

### 2.6. Xem Dashboard

Chọn tab **"Dashboard"** để xem biểu đồ trực quan:

- **Tỉ lệ hoàn thành** theo nhân viên và KPI
- **So sánh** mục tiêu vs kết quả
- Chọn tháng để xem dữ liệu các tháng khác nhau

Chọn tab **"Chi tiết theo KPI"** để xem dữ liệu theo từng chỉ tiêu KPI.

### 2.7. Quên mật khẩu

1. Ở trang đăng nhập, bấm **"Quên mật khẩu?"**
2. Nhập **Email** đã đăng ký và **Mã PIN khôi phục** (đã tạo lúc đăng ký)
3. Nhập **Mật khẩu mới** và **Xác nhận mật khẩu mới**
4. Bấm **"Đặt lại mật khẩu"**

---

## 3. Dành cho Nhân viên

### 3.1. Đăng nhập & khai báo KPI

1. Truy cập trang chủ → bấm **"Tôi là Nhân Viên, muốn khai báo KPI"**
2. Nhập thông tin đăng nhập:
   - **Mã nhóm**: Mã nhóm do admin cung cấp (ví dụ: `demo`)
   - **Mã nhân viên**: Mã NV do admin cung cấp (ví dụ: `NV001`)
3. Bấm **"Tiếp tục"**
4. Chọn **tháng** cần khai báo
5. Nhập **giá trị thực tế** cho từng KPI
6. Bấm **"Gửi báo cáo KPI"**
7. Hệ thống xác nhận thành công ✓

> 💡 Nhân viên có thể gửi lại nhiều lần — giá trị mới nhất sẽ được ghi nhận.

---

## Quy trình sử dụng nhanh

```
Admin đăng ký → Tạo nhóm → Tạo phòng → Tạo KPI → Thêm nhân viên → Đặt mục tiêu
                                                                          ↓
                                                    Nhân viên khai báo KPI hàng tháng
                                                                          ↓
                                                    Admin xem Dashboard & báo cáo
```

