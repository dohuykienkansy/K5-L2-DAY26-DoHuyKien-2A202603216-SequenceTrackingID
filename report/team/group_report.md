# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: `DoHuyKien` (Thực hiện cá nhân đảm nhận trọn bộ 4 khúc theo xác nhận cho phép trên lớp)
- Số thành viên: 1 cá nhân đảm nhận đủ 4 vai trò / 4 phân khúc (`STT 1..4`)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md) (`Đỗ Huy Kiên` — MSSV `2A202603216` — Lớp `L2`)

## 2. Quy trình phối hợp và hiệu chỉnh

Trước khi gán toàn bộ chuỗi 25 frame (`0–24`), bước hiệu chỉnh chuẩn đã được thực hiện trên **Frame 0** và **Frame 12** để khóa chặt tiêu chuẩn phân lớp, ngưỡng khoảng cách 40 m, ngưỡng ≥ 10 điểm LiDAR, cao độ mặt đường và hướng mũi khối:

- **Kết quả rà soát Frame 0 (16 đối tượng hợp lệ):** Gồm 2 xe `Car` đỗ sát lề trái (`gid=1`, `gid=2`), 1 xe buýt/tải thùng lớn phía trước cùng chiều xếp lớp `Truck` (`gid=3`), 1 `Cyclist` đi ngược chiều (`gid=4`), 1 xe `Van` Volkswagen T4 xanh ngọc đi ngược chiều vừa chạm ngưỡng ≤ 40 m với 71 điểm LiDAR (`gid=5`), 2 `Pedestrian` đi cùng chiều trên vỉa hè trái (`gid=6`, `gid=7`), 6 `Pedestrian` trên quảng trường bên phải (`gid=8..13`) và 3 `Pedestrian` đi bộ ngược chiều trên vỉa hè phải (`gid=14..16`). Loại bỏ các xe đạp dựng không người ở gốc cây và bãi xe bên phải, đồng thời chưa gán xe Mercedes SLK thứ ba (`gid=17`) và Opel Corsa thứ tư (`gid=19`) ở Frame 0 do bị hai xe trước che khuất còn dưới 10 điểm LiDAR.
- **Kết quả rà soát Frame 12 (13 đối tượng hiển thị trực tiếp):** Xác nhận xe `Car` đỗ thứ ba (`gid=17`, Mercedes SLK) đã lộ rõ ≥ 24 điểm LiDAR từ Frame 9 (`occlusion=2`), các người đi bộ `gid=9..12` đã lần lượt rời mép phải ảnh camera trước Frame 12 nên dừng gán đúng tại frame khuất khỏi ảnh, còn `gid=1`, `gid=8` đang bị cắt một phần ở mép ảnh nên gắn `truncated=có`.
- Toàn bộ 8 quy ước hiệu chỉnh và xử lý ca biên đã được ghi nhận chi tiết trong [QUYET_DINH.md](../../QUYET_DINH.md).

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng bất đồng thực tế khi chạy `tools/ghep.py` trên bộ tệp gốc trước tự kiểm (`nop_bai/p1/goc/1..4.json` và `nop_bai/p2/goc/1..4.json`) so với sau khi hoàn tất vòng tự kiểm chéo (`nop_bai/p1/1..4.json` và `nop_bai/p2/1..4.json`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 4 | 0 | Ước lượng thiếu chiều dài thật của xe bị khuất một phần tại frame gối (lệch kích thước > 15%) và sót xe đỗ xa ở Frame 9 |
| Phase 2 (`khac_biet_p2.csv`) | 4 | 0 | Quên điền `gid` trong `DETAILS` cho khối đơn lẻ 1-frame (`CUBOID SHAPE`) nằm đúng tại frame gối 9, 15 và lệch nối Track qua frame bị che khuất thoáng qua |

## 4. Ba ca khó nhất

1. **Xe mui trần đen Mercedes SLK đỗ lề trái thứ ba (`gid=17`, Frame 9–24 — bị che khuất hoàn toàn giữa chừng):** Ở đầu chuỗi `Frame 0–8`, xe bị hai xe đỗ phía trước (`gid=1`, `gid=2`) chắn tia LiDAR nên chỉ lọt vào 2–9 điểm (chưa đủ điều kiện gán). Từ `Frame 9–16`, xe lộ rõ sau xe thứ hai với 24–43 điểm (`occlusion=2`). Tuy nhiên tại `Frame 17–20`, chiếc `Van` xanh ngọc (`gid=5`) chạy ngược chiều cắt ngang mặt khiến `gid=17` bị che khuất hoàn toàn (0 điểm LiDAR), rồi mới hiện rõ toàn bộ đầu xe biển số `KA PK 59` ở `Frame 21–24` (46–239 điểm). Cách chốt: Phase 1 chỉ đặt Shape ở `Frame 9–16` và `Frame 21–24`; sang Phase 2 gộp thành **một Track duy nhất `gid=17`** và bật cờ **`Occluded (Q)`** cho 4 frame nội suy `17, 18, 19, 20` theo đúng mục 4 của Guideline.
2. **Xe buýt cỡ lớn phía trước giữa làn (`gid=3`, Frame 0–24 — phân lớp và dựng chiều dài thật khi chỉ thấy mặt đuôi):** Trong cả 25 frame, tia LiDAR chỉ quét trúng mặt phẳng đuôi xe rộng `2,52 m`, cao `2,94 m` (461–540 điểm) mà không thấy mặt đầu xe, đồng thời bộ nhãn chỉ có 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`). Cách chốt: Xếp vào lớp **`Truck`** vì kích thước tiết diện `2,52 × 2,94 m` và chiều dài thân xe buýt đô thị `~10,20 m` tương ứng nhóm xe thương mại cỡ lớn (`Truck từ 6 × 2,3 × 2,8 m`), vượt xa minibus nhỏ của lớp `Van` (`4,8 × 1,9 × 2,0 m`); tâm hộp được đẩy về phía `+X` một khoảng nửa chiều dài (`5,10 m` tính từ mặt đuôi) để ôm đúng thể tích thật thay vì co mỏng theo đám điểm đuôi xe.
3. **Đồng bộ điều kiện dừng Track theo khung nhìn camera, xử lý khối 1-frame tại biên gối và biến thiên cao độ mặt đường (`Z`):** Nhiều đối tượng như `Cyclist` (`gid=4`, rời ảnh sau `Frame 13`) hay nhóm người đi bộ quảng trường bên phải (`gid=8..13`) vẫn còn hàng trăm điểm LiDAR bên hông/sau lưng xe ghi hình sau khi đã khuất khỏi ảnh camera; ngoài ra từ `Frame 15` đến `Frame 24` cao độ mặt đường trong point cloud tăng dần từ `-1,75 m` lên `+0,55 m`. Cách chốt: Bám chặt điều kiện giao của cả 3 tiêu chí (thấy trong ảnh camera + ≤ 40 m + ≥ 10 điểm) để bật `Outside (O)` ngay ở frame đầu tiên vật khuất khỏi camera; mở `DETAILS` gắn đủ `gid` cho mọi `CUBOID SHAPE` 1-frame tại biên gối (`gid=17` ở khúc 2, `gid=9` ở khúc 3, `gid=13` ở khúc 4); đồng thời hiệu chỉnh đáy cuboid trên hình chiếu Side/Front theo mặt phẳng đường thực tế của từng frame.

## 5. Tổng hợp đóng góp

Chi tiết phân khúc, vai trò và bằng chứng thực hiện nằm trong [TEAM.md](../../TEAM.md) cùng bộ báo cáo chi tiết từng khúc trong `report/team/`:
- [2A202603216_DoHuyKien.md](2A202603216_DoHuyKien.md) (Tổng hợp & Khúc 1: Frame 0–4)
- [2A202603216_DoHuyKien_STT2.md](2A202603216_DoHuyKien_STT2.md) (Khúc 2: Frame 4–9)
- [2A202603216_DoHuyKien_STT3.md](2A202603216_DoHuyKien_STT3.md) (Khúc 3: Frame 9–15)
- [2A202603216_DoHuyKien_STT4.md](2A202603216_DoHuyKien_STT4.md) (Khúc 4: Frame 15–24)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Để giảm tối đa sai lệch giữa các khúc và tăng tốc độ kiểm chéo ở các bài gán chuỗi 3D tiếp theo, nên bổ sung 3 quy ước cụ thể vào `GUIDELINE.md`:
1. **Quy ước rõ cho xe buýt đô thị (Bus):** Ghi chú tường minh trong bảng mục 1 rằng xe buýt cỡ lớn (dài > 8 m, cao > 2,6 m) được xếp vào lớp `Truck` khi bộ nhãn không tách riêng lớp `Bus`, kèm chiều dài tham khảo ~10–12 m khi chỉ quan sát thấy mặt đuôi xe.
2. **Quy tắc tại frame gối khi vật bị che khuất thoáng qua đúng vào frame gối:** Hướng dẫn rõ rằng nếu một vật đang được Track xuyên qua hai khúc mà bị cột đèn/xe khác che 0 điểm đúng tại frame gối (như `gid=13` tại Frame 4 và Frame 9), cả hai khúc kề nhau đều cần giữ keyframe nội suy bật `Occluded (Q)` tại frame gối đó để `tools/ghep.py --track` đối chiếu khớp tuyệt đối mà không báo thiếu/thừa khối.
3. **Cảnh báo kiểm tra độ trôi cao độ mặt đường (`Z`) theo thời gian:** Nhắc người gán luôn kiểm tra lại hình chiếu Side/Front khi chuyển qua nửa sau chuỗi frame (Frame 15–24) thay vì sao chép nguyên cao độ `Z` của vật đỗ tĩnh từ đầu chuỗi.
