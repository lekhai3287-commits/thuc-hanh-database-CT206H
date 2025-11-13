# thuc-hanh-database-CT206H
project CT206H


create database cua_hang_tap_hoa;

use cua_hang_tap_hoa;

-- 1. BẢNG USER
CREATE TABLE User (
    userID INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(20) UNIQUE NOT NULL,
    password VARCHAR(20) NOT NULL,
    role ENUM('Ad', 'NV', 'KH') NOT NULL
);

-- 2. BẢNG KHÁCH HÀNG
CREATE TABLE KhachHang (
    kh_id INT AUTO_INCREMENT PRIMARY KEY,
    ho_ten VARCHAR(50) NOT NULL,
    sdt VARCHAR(11) NOT NULL,
    dia_chi VARCHAR(100)
);


-- 3. BẢNG DANH MỤC SẢN PHẨM

CREATE TABLE Category (
    loai_id INT AUTO_INCREMENT PRIMARY KEY,
    ten_loai VARCHAR(100) NOT NULL,
    mo_ta VARCHAR(255)
);


-- 4. BẢNG NHÂN VIÊN

CREATE TABLE NhanVien (
    nv_id INT AUTO_INCREMENT PRIMARY KEY,
    ho_ten VARCHAR(100) NOT NULL,
    sdt VARCHAR(11) NOT NULL,
    dia_chi VARCHAR(100),
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES User(userID)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);


-- 5. BẢNG SẢN PHẨM

CREATE TABLE SanPham (
    sp_id INT AUTO_INCREMENT PRIMARY KEY,
    ten_sp VARCHAR(150) NOT NULL,
    gia DECIMAL(10,2) NOT NULL,
    don_vi VARCHAR(20),
    loai_id INT,
    FOREIGN KEY (loai_id) REFERENCES Category(loai_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);


-- 6. BẢNG HÓA ĐƠN

CREATE TABLE HoaDon (
    hd_id INT AUTO_INCREMENT PRIMARY KEY,
    ngay_lap DATETIME NOT NULL,
    tong_tien DECIMAL(12,2),
    nv_id INT,
    kh_id INT,
    FOREIGN KEY (nv_id) REFERENCES NhanVien(nv_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE,
    FOREIGN KEY (kh_id) REFERENCES KhachHang(kh_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);


-- 7. BẢNG CHI TIẾT HÓA ĐƠN

CREATE TABLE ChiTietHoaDon (
    ct_id INT AUTO_INCREMENT PRIMARY KEY,
    hd_id INT,
    sp_id INT,
    so_luong INT NOT NULL,
    don_gia DECIMAL(10,2),
    thanh_tien DECIMAL(12,2),
    FOREIGN KEY (hd_id) REFERENCES HoaDon(hd_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    FOREIGN KEY (sp_id) REFERENCES SanPham(sp_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);


-- 8. BẢNG PHIẾU NHẬP HÀNG ( vui long tao bang ncc trước " bảng số 9 " )
-- on update cascade có tác dụng khi thay đổi giá trị này ở bảng con thì sẽ thay đổi dữ liệu cả bảng liên kết vs nó
-- on delete cascade khi xóa data ở bảng cha thì tất cả các bảng khác liên kết vs nó đều xóa theo (chỉ hàng bị xóa)
CREATE TABLE PhieuNhap (
    pn_id INT AUTO_INCREMENT PRIMARY KEY,
    sp_id INT,
    so_luong INT NOT NULL,
    don_gia DECIMAL(10,2) NOT NULL,
    id_ncc INT,
    ngay_nhap DATE,
    FOREIGN KEY (sp_id) REFERENCES SanPham(sp_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    FOREIGN KEY (id_ncc) REFERENCES NhaCungCap(id_ncc)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);


-- 9. BẢNG NHÀ CUNG CẤP

CREATE TABLE NhaCungCap (
    id_ncc INT AUTO_INCREMENT PRIMARY KEY,
    ten_ncc VARCHAR(100),
    dia_chi VARCHAR(100),
    sdt VARCHAR(15)
);

-- 10. BẢNG HÀNG TỒN KHO

CREATE TABLE TonKho (
    sp_id INT PRIMARY KEY,
    so_luong_ton INT DEFAULT 0,
    ton_kho_min INT DEFAULT 5,
    FOREIGN KEY (sp_id) REFERENCES SanPham(sp_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);


-- 11. BẢNG CHẤM CÔNG

CREATE TABLE ChamCong (
    id_chamcong INT AUTO_INCREMENT PRIMARY KEY,
    nv_id INT,
    ngay DATE,
    gio_vao TIME,
    gio_ra TIME,
    trang_thai VARCHAR(20),
    FOREIGN KEY (nv_id) REFERENCES NhanVien(nv_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);


-- 12. BẢNG CHI PHÍ

CREATE TABLE ChiPhi (
    cp_id INT AUTO_INCREMENT PRIMARY KEY,
    cp_name VARCHAR(100),
    so_tien DECIMAL(12,2),
    ngay DATE
);

-- =========================
-- RÀNG BUỘC BỔ SUNG
-- =========================
-- Cập nhật TonKho khi thêm sản phẩm mới
-- Thêm khóa ngoại (FOREIGN KEY) vào bảng TonKho, để cột sp_id trong TonKho liên kết với cột sp_id trong bảng SanPham.
ALTER TABLE TonKho
    ADD CONSTRAINT fk_tonkho_sanpham FOREIGN KEY (sp_id)
    REFERENCES SanPham(sp_id)
    ON DELETE CASCADE
    ON UPDATE CASCADE;
    
    
-- các hàm chức năng --
-- data cho bảng user --
INSERT INTO User (username, password, role) VALUES
('admin', '123', 'Ad'),
('nhanvien1', '111', 'NV'),
('khachhang1', 'abc', 'KH');

INSERT INTO User (username, password, role)
VALUES
('nv02','nv234','NV'),
('nv03','nv345','NV'),
('nv04','nv456','NV'),
('nv05','nv567','NV'),
('nv06','nv678','NV'),
('nv07','nv789','NV'),
('nv08','nv890','NV'),
('nv09','nv901','NV'),
('nv10','nv012','NV'),
('kh02','kh234','KH'),
('kh03','kh345','KH'),
('kh04','kh456','KH'),
('kh05','kh567','KH'),
('kh06','kh678','KH'),
('kh07','kh789','KH'),
('kh08','kh890','KH'),
('kh09','kh901','KH');
-- data cho bảng khách hàng --
INSERT INTO KhachHang (ho_ten, sdt, dia_chi)
VALUES
('Nguyen Van A', '0911111111', 'Hà Nội'),
('Tran Thi B', '0922222222', 'TP. Hồ Chí Minh'),
('Le Van C', '0933333333', 'Đà Nẵng');

INSERT INTO KhachHang (ho_ten, sdt, dia_chi)
VALUES
('Pham Thi G','0944444444','Hà Nội'),
('Nguyen Van H','0945555555','Hà Nội'),
('Tran Van I','0946666666','Hà Nội'),
('Le Thi J','0947777777','TP.HCM'),
('Pham Van K','0948888888','TP.HCM'),
('Nguyen Thi L','0949999999','TP.HCM'),
('Tran Van M','0950000000','Đà Nẵng'),
('Le Van N','0951111111','Đà Nẵng'),
('Pham Thi O','0952222222','Cần Thơ'),
('Nguyen Van P','0953333333','Cần Thơ'),
('Tran Thi Q','0954444444','Hà Nội'),
('Le Van R','0955555555','Hà Nội'),
('Pham Van S','0956666666','TP.HCM'),
('Nguyen Thi T','0957777777','TP.HCM'),
('Tran Van U','0958888888','Đà Nẵng'),
('Le Thi V','0959999999','Đà Nẵng'),
('Pham Van W','0960000000','Cần Thơ');
-- data cho bảng category --
INSERT INTO Category (ten_loai, mo_ta)
VALUES
('Đồ uống', 'Nước ngọt, nước suối, nước ép'),
('Đồ ăn nhanh', 'Snack, bánh kẹo, mì gói'),
('Gia vị', 'Muối, đường, hạt nêm, dầu ăn');

INSERT INTO Category (ten_loai, mo_ta)
VALUES
('Sữa','Sữa tươi, sữa bột, sữa đặc'),
('Bánh kẹo','Bánh ngọt, kẹo socola, bánh snack'),
('Trái cây','Táo, cam, chuối, nho'),
('Thịt, cá, trứng','Thịt bò, thịt gà, cá tươi, trứng'),
('Rau củ','Rau xanh, cà rốt, khoai tây'),
('Đồ hộp','Thịt hộp, cá hộp, ngũ cốc'),
('Gia vị nấu ăn','Muối, đường, dầu ăn, hạt nêm'),
('Nước ngọt','Coca, Pepsi, nước suối'),
('Nước ép trái cây','Nước ép cam, táo, dứa'),
('Đồ uống đóng chai','Trà, cà phê, nước tăng lực'),
('Snack','Snack khoai tây, snack gạo'),
('Mì gói','Mì Hảo Hảo, Mì Omachi'),
('Bột nêm','Hạt nêm, bột ngọt'),
('Sốt, gia vị chấm','Sốt Mayonnaise, tương ớt'),
('Thực phẩm đông lạnh','Pizza, khoai tây chiên'),
('Ngũ cốc','Ngũ cốc ăn sáng'),
('Bánh mì','Bánh mì tươi, bánh mì sandwich');
-- data cho bảng nhân viên --
INSERT INTO NhanVien (ho_ten, sdt, dia_chi, user_id)
VALUES
('Nguyen Van D', '0944444444', 'Cần Thơ', 1),
('Tran Thi E', '0955555555', 'Hà Nội', 2),
('Le Van F', '0966666666', 'Đà Nẵng', NULL);

INSERT INTO NhanVien (ho_ten, sdt, dia_chi, user_id)
VALUES
('Nguyen Van G','0961111111','Hà Nội',4),
('Tran Thi H','0962222222','Hà Nội',5),
('Le Van I','0963333333','Hà Nội',6),
('Pham Thi J','0964444444','TP.HCM',7),
('Nguyen Van K','0965555555','TP.HCM',8),
('Tran Thi L','0966666666','TP.HCM',9),
('Le Van M','0967777777','Đà Nẵng',10),
('Pham Van N','0968888888','Đà Nẵng',NULL),
('Nguyen Thi O','0969999999','Đà Nẵng',NULL),
('Tran Van P','0970000000','Cần Thơ',NULL),
('Le Thi Q','0971111111','Cần Thơ',NULL),
('Pham Van R','0972222222','Cần Thơ',NULL),
('Nguyen Van S','0973333333','Hà Nội',NULL),
('Tran Thi T','0974444444','TP.HCM',NULL),
('Le Van U','0975555555','Đà Nẵng',NULL),
('Pham Thi V','0976666666','Cần Thơ',NULL),
('Nguyen Van W','0977777777','Hà Nội',NULL);
-- data cho bang sản phẩm --
INSERT INTO SanPham (ten_sp, gia, don_vi, loai_id)
VALUES
('Nước ngọt Coca Cola 1L', 15000, 'Chai', 1),
('Snack Oishi 50g', 8000, 'Gói', 2),
('Dầu ăn Tường An 1L', 55000, 'Chai', 3);

INSERT INTO SanPham (ten_sp, gia, don_vi, loai_id)
VALUES
('Sữa Vinamilk 1L',22000,'Hộp',1),
('Bánh Oreo',15000,'Gói',2),
('Táo Mỹ',30000,'Kg',3),
('Thịt bò Mỹ',200000,'Kg',4),
('Rau cải xanh',10000,'Kg',5),
('Cá hồi',180000,'Kg',4),
('Dầu ăn Neptune 1L',55000,'Chai',7),
('Coca Cola 500ml',12000,'Chai',8),
('Nước ép cam Vfresh',25000,'Chai',9),
('Snack khoai tây Lays',10000,'Gói',11),
('Mì Hảo Hảo gà',5000,'Gói',12),
('Bột ngọt Ajinomoto',15000,'Gói',13),
('Sốt tương ớt',12000,'Chai',14),
('Pizza đông lạnh',60000,'Cái',15),
('Ngũ cốc Kellogg',80000,'Hộp',16),
('Bánh mì sandwich',15000,'Cái',17),
('Nước suối LaVie 500ml',8000,'Chai',8);
-- data cho bảng nhà cung cấp --
INSERT INTO NhaCungCap (ten_ncc, dia_chi, sdt)
VALUES
('Công ty Thực phẩm A', 'Hà Nội', '0977777777'),
('Công ty Thực phẩm B', 'TP. Hồ Chí Minh', '0988888888'),
('Công ty Thực phẩm C', 'Đà Nẵng', '0999999999');

INSERT INTO NhaCungCap (ten_ncc, dia_chi, sdt)
VALUES
('Công ty Thực phẩm D','Hà Nội','0961111111'),
('Công ty Thực phẩm E','Hà Nội','0962222222'),
('Công ty Thực phẩm F','Hà Nội','0963333333'),
('Công ty Thực phẩm G','TP.HCM','0964444444'),
('Công ty Thực phẩm H','TP.HCM','0965555555'),
('Công ty Thực phẩm I','TP.HCM','0966666666'),
('Công ty Thực phẩm J','Đà Nẵng','0967777777'),
('Công ty Thực phẩm K','Đà Nẵng','0968888888'),
('Công ty Thực phẩm L','Đà Nẵng','0969999999'),
('Công ty Thực phẩm M','Cần Thơ','0970000000'),
('Công ty Thực phẩm N','Cần Thơ','0971111111'),
('Công ty Thực phẩm O','Cần Thơ','0972222222'),
('Công ty Thực phẩm P','Hà Nội','0973333333'),
('Công ty Thực phẩm Q','Hà Nội','0974444444'),
('Công ty Thực phẩm R','TP.HCM','0975555555'),
('Công ty Thực phẩm S','Đà Nẵng','0976666666'),
('Công ty Thực phẩm T','Cần Thơ','0977777777');
-- data cho bảng phiếu nhập --
INSERT INTO PhieuNhap (sp_id, so_luong, don_gia, id_ncc, ngay_nhap)
VALUES
(1, 100, 12000, 1, '2025-11-10'),
(2, 200, 6000, 2, '2025-11-11'),
(3, 50, 50000, 3, '2025-11-12');

INSERT INTO PhieuNhap (sp_id, so_luong, don_gia, id_ncc, ngay_nhap)
VALUES
(4, 20, 190000, 4, '2025-11-10'),
(5, 50, 9000, 5, '2025-11-11'),
(6, 30, 170000, 6, '2025-11-12'),
(7, 40, 50000, 7, '2025-11-13'),
(8, 100, 10000, 8, '2025-11-14'),
(9, 60, 24000, 9, '2025-11-15'),
(10, 80, 9000, 10, '2025-11-16'),
(11, 120, 5000, 11, '2025-11-17'),
(12, 70, 14000, 12, '2025-11-18'),
(13, 50, 12000, 13, '2025-11-19'),
(14, 25, 65000, 14, '2025-11-20'),
(15, 35, 85000, 15, '2025-11-21'),
(16, 60, 15000, 16, '2025-11-22'),
(17, 40, 15000, 17, '2025-11-23'),
(1, 30, 12000, 1, '2025-11-24'),
(2, 50, 6000, 2, '2025-11-25'),
(3, 20, 50000, 3, '2025-11-26');
-- data cho bảng tồn kho --
INSERT INTO TonKho (sp_id, so_luong_ton, ton_kho_min)
VALUES
(1, 80, 10),
(2, 150, 20),
(3, 40, 5);

INSERT INTO TonKho (sp_id, so_luong_ton, ton_kho_min)
VALUES
(4, 18, 5),
(5, 45, 10),
(6, 28, 5),
(7, 38, 5),
(8, 95, 10),
(9, 55, 10),
(10, 70, 10),
(11, 115, 10),
(12, 65, 10),
(13, 48, 10),
(14, 22, 5),
(15, 32, 5),
(16, 58, 10),
(17, 38, 5),
(18, 28, 10),
(19, 55, 10),
(20, 18, 5);

-- data cho bảng hóa đơn --
INSERT INTO HoaDon (ngay_lap, tong_tien, nv_id, kh_id)
VALUES
('2025-11-10 09:00:00', 30000, 1, 1),
('2025-11-11 10:00:00', 16000, 2, 2),
('2025-11-12 15:00:00', 55000, 1, 3);

INSERT INTO HoaDon (ngay_lap, tong_tien, nv_id, kh_id)
VALUES
('2025-11-13 09:30:00', 190000, 2, 4),
('2025-11-13 10:00:00', 90000, 3, 5),
('2025-11-14 11:00:00', 170000, 4, 6),
('2025-11-14 12:00:00', 50000, 5, 7),
('2025-11-15 09:00:00', 100000, 6, 8),
('2025-11-15 10:30:00', 24000, 7, 9),
('2025-11-16 11:00:00', 90000, 8, 10),
('2025-11-16 12:15:00', 5000, 9, 11),
('2025-11-17 09:45:00', 14000, 10, 12),
('2025-11-17 10:20:00', 12000, 11, 13),
('2025-11-18 08:50:00', 65000, 12, 14),
('2025-11-18 09:40:00', 85000, 13, 15),
('2025-11-19 11:30:00', 15000, 14, 16),
('2025-11-19 12:10:00', 15000, 15, 17),
('2025-11-20 10:00:00', 12000, 16, 2),
('2025-11-20 11:15:00', 6000, 17, 3),
('2025-11-21 09:00:00', 50000, 1, 4);
-- data cho bảng chitiethoadon --

INSERT INTO ChiTietHoaDon (hd_id, sp_id, so_luong, don_gia, thanh_tien)
VALUES
(1, 1, 2, 15000, 30000),
(2, 2, 2, 8000, 16000),
(3, 3, 1, 55000, 55000);


INSERT INTO ChiTietHoaDon (hd_id, sp_id, so_luong, don_gia, thanh_tien)
VALUES
(4,4,1,200000,200000),
(5,5,5,9000,45000),
(6,6,1,170000,170000),
(7,7,2,50000,100000),
(8,8,5,10000,50000),
(9,9,2,24000,48000),
(10,10,3,9000,27000),
(11,11,1,5000,5000),
(12,12,2,14000,28000),
(13,13,1,12000,12000),
(14,14,1,65000,65000),
(15,15,1,85000,85000),
(16,16,1,15000,15000),
(17,17,1,15000,15000),
(18,1,1,15000,15000),
(19,2,2,8000,16000),
(20,3,1,50000,50000);

-- data cho bảng chấm công --
INSERT INTO ChamCong (nv_id, ngay, gio_vao, gio_ra, trang_thai)
VALUES
(1, '2025-11-10', '07:30:00', '11:30:00', 'Có mặt'),
(2, '2025-11-11', '13:00:00', '17:00:00', 'Có mặt'),
(3, '2025-11-12', '07:30:00', '11:00:00', 'Nghỉ sớm');

INSERT INTO ChamCong (nv_id, ngay, gio_vao, gio_ra, trang_thai)
VALUES
(4,'2025-11-13','07:30:00','11:30:00','Có mặt'),
(5,'2025-11-13','08:00:00','12:00:00','Có mặt'),
(6,'2025-11-14','07:45:00','11:45:00','Có mặt'),
(7,'2025-11-14','08:15:00','12:15:00','Có mặt'),
(8,'2025-11-15','07:30:00','11:30:00','Có mặt'),
(9,'2025-11-15','08:00:00','12:00:00','Có mặt'),
(10,'2025-11-16','07:45:00','11:45:00','Có mặt'),
(11,'2025-11-16','08:15:00','12:15:00','Có mặt'),
(12,'2025-11-17','07:30:00','11:30:00','Có mặt'),
(13,'2025-11-17','08:00:00','12:00:00','Có mặt'),
(14,'2025-11-18','07:45:00','11:45:00','Có mặt'),
(15,'2025-11-18','08:15:00','12:15:00','Có mặt'),
(16,'2025-11-19','07:30:00','11:30:00','Có mặt'),
(17,'2025-11-19','08:00:00','12:00:00','Có mặt'),
(1,'2025-11-20','07:30:00','11:30:00','Có mặt'),
(2,'2025-11-20','08:00:00','12:00:00','Có mặt'),
(3,'2025-11-21','07:45:00','11:45:00','Có mặt');


-- data cho bảng chi phí --
INSERT INTO ChiPhi (cp_name, so_tien, ngay)
VALUES
('Điện nước', 1500000, '2025-11-10'),
('Nhập hàng', 5000000, '2025-11-11'),
('Vận chuyển', 800000, '2025-11-12');

INSERT INTO ChiPhi (cp_name, so_tien, ngay)
VALUES
('Thuê mặt bằng',3000000,'2025-11-13'),
('Nhập hàng',4000000,'2025-11-13'),
('Vận chuyển',1200000,'2025-11-14'),
('Điện nước',1600000,'2025-11-14'),
('Nhân công',2000000,'2025-11-15'),
('Bảo trì','500000','2025-11-15'),
('Quảng cáo','700000','2025-11-16'),
('Sửa chữa','600000','2025-11-16'),
('Chi phí vận chuyển','800000','2025-11-17'),
('Nguyên liệu','1200000','2025-11-17'),
('Thuế','1500000','2025-11-18'),
('Khuyến mãi','900000','2025-11-18'),
('Chi phí khác','500000','2025-11-19'),
('Điện thoại','300000','2025-11-19'),
('Internet','200000','2025-11-20'),
('Bảo hiểm','600000','2025-11-20'),
('Văn phòng phẩm','400000','2025-11-21');
