# Báo cáo cá nhân — DoHuyKien-2A202603216 (Khúc 4 — STT 4)

## 1. Thông tin thành viên

- Họ tên: Đỗ Huy Kiên (Khúc 4)
- MSSV: `2A202603216`
- Email: `dohuykienkansy@users.noreply.github.com`
- STT trong nhóm (khớp `<số>.json`): `4`
- Khúc phụ trách (frame): `15–24`
- Vai trò trong nhóm: QC kiêm viết báo cáo & kiểm hướng/kích thước (duy trì `KIEM_CHEO.md`, kiểm định toàn chuỗi, tổng hợp `group_report.md` và gán khúc `15–24`)

## 2. Phần việc phụ trách

Đảm nhận khúc cuối dài nhất chuỗi (`Frame 15–24`, gồm 10 frame), thực hiện kiểm định chất lượng chéo (QC) về kích thước, hướng, cao độ mặt đường và tính liên tục màu sắc (`Color by → Instance`) cho toàn bộ 25 frame, duy trì biên bản `KIEM_CHEO.md` và biên soạn báo cáo tổng hợp `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Phát hiện và ghi nhận vào `QUYET_DINH.md` hiện tượng cao độ mặt đường `Z` tăng dần từ `-1,75 m` lên `+0,55 m` trong đoạn `Frame 15–24`, cũng như trường hợp hai người đứng sau xe Opel Corsa thứ tư (`Frame 22–24`) bị chắn tia LiDAR (< 5 điểm) không đủ điều kiện gán.
- **Phase 1 (cuboid):** Vẽ 88 cuboid chế độ `Shape` trên 10 frame `15–24`, bám sát mặt phẳng đường thay đổi theo từng frame; bắt đầu gán xe `Car` đỗ thứ tư Opel Corsa (`gid=19`) và người đi bộ mặc đồ đen từ xa (`gid=20`) ngay khi đạt đủ ≥ 10 điểm LiDAR trong bán kính ≤ 40 m từ Frame 18.
- **Kiểm chéo & sửa lỗi:** Lập biên bản 8 hạng mục kiểm chéo cho cả Phase 1 và Phase 2 trong `KIEM_CHEO.md`; bổ sung `gid=13` cho khối `CUBOID SHAPE` 1-frame tại Frame gối 15 của `nop_bai/p2/4.json`, đưa cả `khac_biet_p1.csv` và `khac_biet_p2.csv` từ 4 dòng bất đồng ban đầu về `0` dòng lỗi.
- **Phase 2 (tracking & `gid`):** Xử lý tình huống che khuất phức tạp nhất bài lab khi xe `Van` (`gid=5`) chạy ngang che khuất hoàn toàn xe Mercedes SLK (`gid=17`) suốt 4 frame `17–20` (gộp chung một Track `gid=17` và bật `Occluded (Q)` cho `Frame 17..20`); bật `Occluded (Q)` cho `gid=20` tại Frame 19 và `gid=18` tại Frame 22 khi bị cột biển báo/cột đèn che thoáng qua; đặt `Outside (O)` cho `gid=6, 7` (Frame 19), `gid=2` (Frame 20), `gid=5` (Frame 23), `gid=18` (Frame 24); cấp mới `gid=19` và `gid=20` (`nguoi_cap=4`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: Toàn bộ biên bản `KIEM_CHEO.md`, báo cáo `report/team/group_report.md`, các quyết định `#5, #7, #8` trong `QUYET_DINH.md` và các dòng `gid=19, 20` trong `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

Đoạn `Frame 15–24` kiểm chứng rõ nhất hai kỹ năng cốt lõi của gán nhãn chuỗi 3D: một là không bao giờ dùng cứng cao độ `Z` từ frame đầu mà phải căn lại đáy khối theo điểm mặt đường thực tế trên Side/Front View của từng frame; hai là phân biệt rạch ròi giữa cờ trạng thái `Occluded (Q)` trên thẻ Track (dùng cho frame nội suy 0 điểm khi vật bị xe Van hoặc cột đèn che khuất hoàn toàn rồi hiện lại) với thuộc tính `occlusion = 0/1/2` và cờ `Outside (O)` khi vật rời hẳn vùng gán.
