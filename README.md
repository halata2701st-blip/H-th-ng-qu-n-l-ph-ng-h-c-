# Quản lý phòng học (CSDL `quan`)

Phần việc: thiết kế CSDL, menu phải, CRUD thiết bị, kiểm tra form bằng JavaScript.

## 1. Sơ đồ thực thể liên kết (ERD)

```mermaid
erDiagram
    TOA_NHA ||--o{ PHONG_HOC : "có"
    PHONG_HOC ||--o{ THIET_BI : "trang bị"
    PHONG_HOC ||--o{ LICH_MUON_PHONG : "được mượn"
    NGUOI_DUNG ||--o{ LICH_MUON_PHONG : "đăng ký"

    TOA_NHA {
        varchar ma_toa PK
        varchar ten_toa
        int so_tang
    }
    PHONG_HOC {
        varchar ma_phong PK
        varchar ten_phong
        varchar ma_toa FK
        int suc_chua
        varchar loai_phong
        varchar trang_thai
    }
    THIET_BI {
        int ma_thiet_bi PK
        varchar ten_thiet_bi
        int so_luong
        varchar tinh_trang
        varchar ma_phong FK
    }
    NGUOI_DUNG {
        int id_nguoi_dung PK
        varchar ten_dang_nhap UK
        varchar mat_khau
        varchar ho_ten
        varchar vai_tro
        varchar don_vi
        varchar email
    }
    LICH_MUON_PHONG {
        int ma_lich PK
        varchar ma_phong FK
        int id_nguoi_dung FK
        date ngay_su_dung
        int tiet_bat_dau
        int tiet_ket_thuc
        varchar muc_dich
        varchar trang_thai_duyet
    }
```

> Trên phpMyAdmin: chọn database `quan` → tab **Designer** để xem/chụp sơ đồ (đã có đủ 4 khóa ngoại trong file SQL).

## 2. Lược đồ cơ sở dữ liệu quan hệ

```
TOA_NHA(ma_toa, ten_toa, so_tang)
PHONG_HOC(ma_phong, ten_phong, ma_toa*, suc_chua, loai_phong, trang_thai)
THIET_BI(ma_thiet_bi, ten_thiet_bi, so_luong, tinh_trang, ma_phong*)
NGUOI_DUNG(id_nguoi_dung, ten_dang_nhap, mat_khau, ho_ten, vai_tro, don_vi, email)
LICH_MUON_PHONG(ma_lich, ma_phong*, id_nguoi_dung*, ngay_su_dung, tiet_bat_dau, tiet_ket_thuc, muc_dich, trang_thai_duyet)
```
Gạch chân = khóa chính, dấu `*` = khóa ngoại:
- `PHONG_HOC.ma_toa` → `TOA_NHA.ma_toa`
- `THIET_BI.ma_phong` → `PHONG_HOC.ma_phong`
- `LICH_MUON_PHONG.ma_phong` → `PHONG_HOC.ma_phong`
- `LICH_MUON_PHONG.id_nguoi_dung` → `NGUOI_DUNG.id_nguoi_dung`

## 3. Đặc tả chi tiết 5 bảng

### 3.1 `nguoi_dung` – Người dùng
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| id_nguoi_dung | INT | PK, AUTO_INCREMENT | Mã người dùng |
| ten_dang_nhap | VARCHAR(50) | NOT NULL, UNIQUE | Tên đăng nhập |
| mat_khau | VARCHAR(255) | NOT NULL | Mật khẩu (nên lưu dạng hash) |
| ho_ten | VARCHAR(100) | NOT NULL | Họ tên |
| vai_tro | VARCHAR(50) | NOT NULL | Vai trò (admin, giảng viên...) |
| don_vi | VARCHAR(100) | NULL | Đơn vị/khoa |
| email | VARCHAR(100) | NULL | Email |

### 3.2 `toa_nha` – Tòa nhà
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ma_toa | VARCHAR(10) | PK | Mã tòa |
| ten_toa | VARCHAR(100) | NOT NULL | Tên tòa |
| so_tang | INT | NULL | Số tầng |

### 3.3 `phong_hoc` – Phòng học
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ma_phong | VARCHAR(20) | PK | Mã phòng |
| ten_phong | VARCHAR(50) | NOT NULL | Tên phòng |
| ma_toa | VARCHAR(10) | FK → toa_nha | Thuộc tòa |
| suc_chua | INT | NOT NULL | Sức chứa |
| loai_phong | VARCHAR(50) | NULL | Loại (lý thuyết, máy tính...) |
| trang_thai | VARCHAR(50) | NULL | Trạng thái phòng |

### 3.4 `thiet_bi` – Thiết bị
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ma_thiet_bi | INT | PK, AUTO_INCREMENT | Mã thiết bị |
| ten_thiet_bi | VARCHAR(100) | NOT NULL | Tên thiết bị |
| so_luong | INT | NOT NULL | Số lượng (ứng dụng ép > 0) |
| tinh_trang | VARCHAR(50) | NULL | Tốt / Đang sử dụng / Đang sửa chữa / Hỏng |
| ma_phong | VARCHAR(20) | FK → phong_hoc, NULL | Phòng đặt thiết bị |

### 3.5 `lich_muon_phong` – Lịch mượn phòng
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ma_lich | INT | PK, AUTO_INCREMENT | Mã lịch |
| ma_phong | VARCHAR(20) | FK → phong_hoc | Phòng được mượn |
| id_nguoi_dung | INT | FK → nguoi_dung | Người mượn |
| ngay_su_dung | DATE | NOT NULL | Ngày sử dụng |
| tiet_bat_dau | INT | NOT NULL | Tiết bắt đầu |
| tiet_ket_thuc | INT | NOT NULL | Tiết kết thúc |
| muc_dich | VARCHAR(255) | NULL | Mục đích |
| trang_thai_duyet | VARCHAR(50) | NULL | Chờ duyệt / Đã duyệt / Từ chối |

Quan hệ: 1 tòa – n phòng; 1 phòng – n thiết bị; 1 phòng – n lịch mượn; 1 người dùng – n lịch mượn.

## 4. Cài đặt trên Laragon
1. Chép thư mục này vào `C:\laragon\www\quanlyph`.
2. Start All → mở phpMyAdmin → tạo database `quan` (utf8mb4_0900_ai_ci) → Import `database/quanlyph.sql`.
3. (Tùy chọn) Import `database/seed_demo.sql` để có dữ liệu mẫu.
4. Truy cập `http://localhost/quanlyph/thiet_bi/index.php`.
5. Nếu MySQL có mật khẩu hoặc đổi tên thư mục: sửa `config/db.php` (`BASE_URL`, user/pass).

## 5. Cấu trúc & chức năng
```
config/db.php            kết nối, session, hàm tiện ích, validate phía server
includes/header|footer   khung trang (footer nhúng menuright.php)
menuright.php            tìm kiếm nhanh (GET ?q=), trạng thái tài khoản (SESSION), thống kê nhanh
thiet_bi/index.php       SEARCH + danh sách
thiet_bi/create.php      CREATE form + INSERT
thiet_bi/edit.php        UPDATE
thiet_bi/delete.php      DELETE (POST)
assets/js/validate_thiet_bi.js   không bỏ trống tên, số lượng > 0
```
Menu phải đọc các khóa SESSION: `id_nguoi_dung`, `ho_ten`, `vai_tro` (phần đăng nhập do bạn làm module người dùng set vào SESSION).
Dùng prepared statement (chống SQL injection) và `htmlspecialchars` (chống XSS).

## 6. Đẩy lên GitHub
```bash
git init
git add .
git commit -m "Thêm CSDL, menu phải, CRUD thiết bị, validate JS"
git branch -M main
git remote add origin <link-repo>
git push -u origin main
```
