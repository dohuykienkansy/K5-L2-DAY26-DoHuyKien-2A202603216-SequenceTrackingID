# Báo cáo cá nhân — DoHuyKien-2A202603216 (Khúc 3 — STT 3)

## 1. Thông tin thành viên

- Họ tên: Đỗ Huy Kiên (Khúc 3)
- MSSV: `2A202603216`
- Email: `dohuykienkansy@users.noreply.github.com`
- STT trong nhóm (khớp `<số>.json`): `3`
- Khúc phụ trách (frame): `9–15`
- Vai trò trong nhóm: Giữ sổ ID (quản lý `SO_ID.csv` và phụ trách gán khúc `9–15`)

## 2. Phần việc phụ trách

Quản lý và đối soát tính nhất quán của sổ đăng ký định danh `SO_ID.csv` trên toàn chuỗi 20 đối tượng (`gid=1..20`), trực tiếp gán 3D Cuboid (Phase 1) và thực hiện Tracking + cấp `gid` (Phase 2) cho khúc giữa chuỗi `Frame 9–15`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Trực tiếp sử dụng Frame 12 nằm giữa khúc `9–15` làm mốc đối chiếu kích thước thật của xe `Van` Volkswagen T4 (`4,76 × 1,86 × 1,96 m`), `Cyclist` (`1,76 × 0,68 × 1,68 m`) và các xe đỗ lề trái.
- **Phase 1 (cuboid):** Hoàn thiện 87 cuboid chế độ `Shape` trên 7 frame `9–15`; xử lý chính xác thời điểm `Car` đỗ thứ nhất (`gid=1`) và `Cyclist` (`gid=4`) bị cắt mép trái ở Frame 13 rồi rời khỏi khung nhìn camera ở Frame 14, cũng như người đi bộ từ xa sau biển trạm buýt `H` (`gid=18`) vừa bước vào phạm vi ≤ 40 m (39,6 m, 17 điểm LiDAR) tại Frame 14.
- **Kiểm chéo & sửa lỗi:** Bổ sung cuboid `Car` cho xe Mercedes SLK (`gid=17`) bị sót tại Frame gối 9 và điều chỉnh chiều dài `Truck` (`gid=3`) tại Frame gối 15 từ `8,16 m` lên đúng `10,20 m` theo biên bản `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Kế thừa chuẩn xác các `gid` qua Frame gối 9 (trong đó bổ sung `gid=9` vào `DETAILS` của `CUBOID SHAPE` 1-frame tại Frame 9 sau vòng tự kiểm), đặt `Outside (O)` cho `gid=8` (Frame 13), `gid=1` (Frame 14), `gid=4` (Frame 14), và cấp mới `gid=18` (`nguoi_cap=3`) cho người đi bộ áo trắng đi ngược chiều từ xa.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: Toàn bộ bảng `SO_ID.csv` (20 dòng `gid=1..20`), quyết định `#6` trong `QUYET_DINH.md` và biên bản kiểm chéo khúc 3 trong `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Khúc `9–15` có nhiều biến động ra/vào vùng gán nhất: 4 đối tượng rời khung hình camera (`gid=9, 8, 1, 4`) và 1 đối tượng ở xa mới tiến vào ngưỡng ≤ 40 m (`gid=18` tại Frame 14). Kinh nghiệm rút ra là luôn kiểm tra đồng thời khoảng cách Euclid tới vị trí xe ghi hình ở từng frame và rà kỹ các khối `CUBOID SHAPE` chỉ còn tồn tại đúng 1 frame tại biên đầu khúc để không bỏ sót `gid`.
