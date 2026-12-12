# Báo cáo cá nhân — DoHuyKien-2A202603216 (Khúc 2 — STT 2)

## 1. Thông tin thành viên

- Họ tên: Đỗ Huy Kiên (Khúc 2)
- MSSV: `2A202603216`
- Email: `dohuykienkansy@users.noreply.github.com`
- STT trong nhóm (khớp `<số>.json`): `2`
- Khúc phụ trách (frame): `4–9`
- Vai trò trong nhóm: Giữ guideline (duy trì `QUYET_DINH.md` và phụ trách gán khúc `4–9`)

## 2. Phần việc phụ trách

Phụ trách duy trì sổ quyết định `QUYET_DINH.md` cho toàn bộ các tình huống biên của chuỗi 25 frame, thực hiện gán 3D Cuboid (Phase 1) và nối Track / kế thừa `gid` (Phase 2) trên khúc `Frame 4–9` gồm 2 biên gối quan trọng là Frame 4 (nối với khúc 1) và Frame 9 (nối với khúc 3).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tổng hợp và chuẩn hóa các quy ước vào `QUYET_DINH.md`, bao gồm quy tắc phân lớp `Truck` cho xe buýt lớn, loại trừ xe đạp dựng không người ở gốc cây `X≈19,5 m`, và quy tắc dừng gán ngay khi đối tượng rời khỏi khung nhìn camera RGB.
- **Phase 1 (cuboid):** Vẽ 85 cuboid chế độ `Shape` trên các frame `4–9`; theo dõi chính xác thời điểm nhóm người đi bộ bên phải lần lượt chạm mép phải ảnh (`gid=11` rời sau Frame 6, `gid=10` rời sau Frame 8, `gid=9` chạm mép ở Frame 9) và phát hiện xe Mercedes SLK đỗ thứ ba (`gid=17`) bắt đầu đạt ngưỡng ≥ 10 điểm LiDAR (24 điểm) tại Frame 9.
- **Kiểm chéo & sửa lỗi:** Kiểm tra biên gối `1–2` và `2–3`; chỉnh lại góc hướng `rz = -3,09 rad` cho người đi bộ ngược chiều ở giữa (`gid=15`) tại Frame 9 bị lệch ~18,9° ở bản gốc `goc/2.json`.
- **Phase 2 (tracking & `gid`):** Kế thừa chính xác 15 `gid` từ khúc 1 chuyển sang (`gid=1..11, 13..16`), đồng bộ các keyframe `Occluded (Q)` tại Frame 4 và Frame 9 cho `gid=13`, đặt `Outside (O)` cho `gid=11` (Frame 7) và `gid=10` (Frame 9), đồng thời cấp mới `gid=17` (`nguoi_cap=2`) cho khối `CUBOID SHAPE` 1-frame của xe Mercedes SLK mới xuất hiện tại đúng Frame gối 9.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: Các quyết định `#1, #2, #4` trong `QUYET_DINH.md`, dòng cấp mới `gid=17` trong `SO_ID.csv` và biên bản kiểm chéo khúc 2 trong `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Bài học quan trọng nhất ở khúc `4–9` là xử lý đối tượng mới xuất hiện đúng tại frame gối cuối khúc (`gid=17` tại Frame 9) và đối tượng bị che khuất thoáng qua đúng tại frame gối (`gid=13` tại Frame 4 và Frame 9). Với vật chỉ hiện 1 frame trong khúc, bắt buộc giữ dạng `CUBOID SHAPE` và điền `gid` trong `DETAILS` để công cụ ghép tự nối liền mạch với Track của khúc kế tiếp.
