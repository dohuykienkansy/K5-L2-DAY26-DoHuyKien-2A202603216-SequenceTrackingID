# Implementation Guide (Bản Cá Nhân) — Lab Day 26: 3D Cuboid & Sequence Tracking ID

> **Dành cho:** Đỗ Huy Kiên — MSSV/MSHV: `2A202603216` — Lớp/Level: `L2`  
> **Repo bài nộp:** `K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID`  
> **URL Repo:** `https://github.com/dohuykienkansy/K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID`  
> **Công cụ:** CVAT **2.81.0** (Docker local tại `http://localhost:8080`) + Python `>= 3.9` + Git  
> **Ghi chú:** Toàn bộ tài liệu gốc của bài Lab (`README.md`, `HUONG_DAN.md`, `PHOI_HOP.md`, `SUBMISSION.md`, `RUBRIC.md`, `CHECKPOINTS.md`, `RULES.md`) được viết cho nhóm 4–6 người. Tài liệu này đã được điều chỉnh thành **quy trình làm việc cá nhân hoàn chỉnh**, đồng thời giữ nguyên cấu trúc thư mục và bằng chứng để tối đa hóa điểm theo `RUBRIC.md`.

---

## Mục lục

1. [Kiểm tra tài nguyên & Các mục CẦN XÁC NHẬN VỚI COACH](#1-kiểm-tra-tài-nguyên--các-mục-cần-xác-nhận-với-coach)
2. [Tổng quan nhiệm vụ, cấu trúc nộp bài & thang điểm](#2-tổng-quan-nhiệm-vụ-cấu-trúc-nộp-bài--thang-điểm)
3. [Quy định bắt buộc & Các lỗi hay mất điểm oan](#3-quy-định-bắt-buộc--các-lỗi-hay-mất-điểm-oan)
4. [Tóm tắt Guideline gán nhãn 3D (Tra cứu nhanh)](#4-tóm-tắt-guideline-gán-nhãn-3d-tra-cứu-nhanh)
5. [Bước 0 — Khởi động và kiểm tra CVAT 2.81.0](#5-bước-0--khởi-động-và-kiểm-tra-cvat-2810)
6. [Bước 1 — Dựng khung Repo, bộ sổ cá nhân & tạo Task `P1` (CP1)](#6-bước-1--dựng-khung-repo-bộ-sổ-cá-nhân--tạo-task-p1-cp1)
7. [Bước 2 — Hiệu chỉnh chuẩn trên Frame 0 & Frame 12 (CP2)](#7-bước-2--hiệu-chỉnh-chuẩn-trên-frame-0--frame-12-cp2)
8. [Bước 3 — Phase 1: Gán Cuboid 3D, Tự kiểm (Self-QC) & Chốt mốc `Phase 1` (CP3)](#8-bước-3--phase-1-gán-cuboid-3d-tự-kiểm-self-qc--chốt-mốc-phase-1-cp3)
9. [Bước 4 — Phase 2: Tracking 3D, Cấp `gid` & Tự kiểm chuỗi 25 frame (CP4)](#9-bước-4--phase-2-tracking-3d-cấp-gid--tự-kiểm-chuỗi-25-frame-cp4)
10. [Bước 5 — Hoàn thiện Sổ sách, Báo cáo, Kiểm tra & Nộp bài lên LMS (CP5)](#10-bước-5--hoàn-thiện-sổ-sách-báo-cáo-kiểm-tra--nộp-bài-lên-lms-cp5)
11. [Phụ lục — Script PowerShell / Python kiểm tra nhanh cho bài làm cá nhân](#11-phụ-lục--script-powershell--python-kiểm-tra-nhanh-cho-bài-làm-cá-nhân)
12. [Checklist chốt trước khi nộp bài](#12-checklist-chốt-trước-khi-nộp-bài)

---

## 1. Kiểm tra tài nguyên & Các mục CẦN XÁC NHẬN VỚI COACH

### 1.1. Tình trạng tệp trong repo hiện tại (Không bị thiếu dữ liệu gốc!)

Đã kiểm tra toàn bộ cây thư mục và nội dung nén bên trong `cvat/d26_nhom_backup.zip`:

| Hạng mục | Đường dẫn | Trạng thái | Ghi chú |
|---|---|---|---|
| Dữ liệu CVAT 3D | `cvat/d26_nhom_backup.zip` | **Đủ (53 file)** | Gồm đủ **25 file `.pcd`** (`000000.pcd`–`000024.pcd`), **25 ảnh camera `rgb.jpg`**, `data/manifest.jsonl`, `task.json` (tên `d26v2-nhom-25`, 5 nhãn + 4 thuộc tính chuẩn), `annotations.json` (rỗng). |
| Giấy phép dữ liệu | `data/NOTICE.md` | **Đủ** | Bắt buộc giữ nguyên, không xóa. |
| Tài liệu đề bài | `README.md`, `GUIDELINE.md`, `HUONG_DAN.md`, `PHOI_HOP.md`, `CHECKPOINTS.md`, `RUBRIC.md`, `RULES.md`, `SUBMISSION.md`, `TEAM.md` | **Đủ** | Đầy đủ hướng dẫn và rubric. |
| Ảnh minh họa | `docs/img/loi-thuong-gap.png`, `gan-id-qua-frame.png`, `nut-track.jpg` | **Đủ** | Minh họa lỗi cuboid, lỗi tracking và 10 nút Track. |
| Mẫu sổ theo dõi | `mau/QUYET_DINH.md`, `mau/SO_ID.csv`, `mau/KIEM_CHEO.md` | **Đủ** | Cần tự copy 3 file này ra **thư mục gốc** ở Bước 1. |
| Mẫu báo cáo | `report/team/group_report.md`, `report/team/MSSV_HoTen.md` | **Đủ** | Cần điền `group_report.md` và tạo bản sao `2A202603216_DoHuyKien.md`. |
| Thư mục nộp JSON | `nop_bai/p1/`, `nop_bai/p1/goc/`, `nop_bai/p2/`, `nop_bai/p2/goc/` | **Đủ** | Đang chờ xuất tệp JSON từ CVAT. |
| Công cụ Python | `tools/ghep.py`, `tools/kiem_tra.py` | **Có nhưng chỉ hỗ trợ 4–6 người** | Xem mục **1.2** bên dưới để xác nhận với Coach. |

> **Kết luận về file thiếu:** **KHÔNG thiếu dữ liệu bài lab nào từ Coach** — bạn đã có đủ 100% point cloud, ảnh camera và tài liệu để làm bài ngay trên CVAT. Tuy nhiên, vì 2 script `tools/ghep.py` và `tools/kiem_tra.py` đang viết cứng (hard-code) cho nhóm 4–6 người, bạn nên xác nhận nhanh với Coach **4 điểm dưới đây**.

### 1.2. 4 điểm quan trọng CẦN XÁC NHẬN VỚI COACH khi làm cá nhân

1. **Tool kiểm tra & ghép file (`tools/kiem_tra.py`, `tools/ghep.py`):**
   - Hiện tại `tools/ghep.py` chỉ chấp nhận đúng `4, 5 hoặc 6` file (`CHIA = {4: ..., 5: ..., 6: ...}`), còn `tools/kiem_tra.py` chỉ chấp nhận `--so-nguoi` là `4, 5 hoặc 6` (bắt buộc đủ `1.json..4.json`, 4 dòng trong `TEAM.md`, 4 báo cáo cá nhân).
   - **Cần hỏi Coach:** Coach có cấp phiên bản `tools/kiem_tra.py` hỗ trợ `--so-nguoi 1` (làm cá nhân) không? Nếu không, làm cá nhân có phải chỉ cần nộp bộ file cho STT `1` (`nop_bai/p1/1.json`, `nop_bai/p1/goc/1.json`, `nop_bai/p1/nhom.json` và tương tự cho `p2`) và bỏ qua bước chạy `ghep.py` không?
2. **Phạm vi frame làm cá nhân:**
   - Chuỗi dữ liệu có **25 frame (`0–24`)** vốn chia cho 4–6 người (mỗi người ~5–10 frame).
   - **Cần hỏi Coach:** Làm cá nhân cần gán **đủ toàn bộ 25 frame (`0–24`)** hay chỉ gán một khúc nhất định? *(Hướng dẫn dưới đây mặc định là làm **đủ toàn bộ 25 frame `0–24`** để đảm bảo chuỗi Tracking trọn vẹn; nếu Coach cho phép giảm khúc, bạn chỉ cần áp dụng đúng quy trình cho dải frame Coach giao.)*
3. **Form nộp Phase 1 & mốc giờ:**
   - `HUONG_DAN.md` yêu cầu nộp [Form Phase 1](https://docs.google.com/forms/d/e/1FAIpQLSfvNA5SqNbL5TdMYUgxN8H1xjijw7CXsfwfcQts3Ve3J_xxMA/viewform) trước phút 130 (gồm họ tên + MSHV trưởng nhóm, MSHV các thành viên, link repo, 7 ký tự đầu mã commit `Phase 1`, tải lên `nhom.json`).
   - **Cần hỏi Coach:** Làm cá nhân vẫn điền Form Phase 1 (điền tên mình ở mục trưởng nhóm, để trống các thành viên khác) và giữ mốc commit `Phase 1` đúng không?
4. **Định dạng vật 1-frame trong `nop_bai/p2/nhom.json`:**
   - Trên CVAT, vật chỉ xuất hiện đúng **1 frame duy nhất** trong cả chuỗi sẽ nằm ở mảng `shapes` (không thể `Merge` thành `tracks` bằng phím `M`). Ở chế độ nhóm, `tools/ghep.py --track` tự động chuyển các `shape` 1-frame có `gid` sang mảng `tracks`.
   - **Cần hỏi Coach:** Bài cá nhân xuất thẳng `annotations.json` từ CVAT làm `nop_bai/p2/nhom.json` là hợp lệ, hay cần dùng script chuyển cả `shape` 1-frame sang `tracks` giống cấu trúc đầu ra của `ghep.py --track`? *(Mục 11 có sẵn lệnh kiểm tra giúp bạn biết ngay bài mình có vật 1-frame nào không.)*

---

## 2. Tổng quan nhiệm vụ, cấu trúc nộp bài & thang điểm

### 2.1. Hai Phase thực hiện

- **Phase 1 — 3D Cuboid (chế độ `Shape`):** Vẽ cuboid 3D cho mọi đối tượng hợp lệ trên toàn bộ chuỗi frame (0–24), đúng lớp, ôm sát thân, đáy chạm mặt đường, đúng hướng và đủ thuộc tính (`occlusion`, `truncated`, `uncertain`). **Để trống `gid`.**
- **Phase 2 — 3D Tracking (chế độ `Track` + `gid`):** Từ kết quả đã hoàn thiện của Phase 1, gộp các cuboid của cùng một vật qua nhiều frame thành **một `CUBOID TRACK` duy nhất**, đặt **`gid`** thống nhất (`1`, `2`, `3`...), xử lý đúng `Occluded (Q)` và `Outside (O)`, giữ kích thước & lớp ổn định xuyên suốt chuỗi.

### 2.2. Thang điểm (100 điểm — quy đổi cho cá nhân)

Khi làm cá nhân, bạn đảm nhận toàn bộ 100 điểm (cả phần nhóm 70 điểm lẫn phần cá nhân 30 điểm):

| Tiêu chí | Điểm | Bằng chứng chấm | Tiêu chuẩn đạt điểm tối đa |
|---|---:|---|---|
| **C1 — Phase 1 (chuỗi hoàn chỉnh)** | 30 | `nop_bai/p1/nhom.json` (tại commit `Phase 1`) | Đủ vật trong 40 m (≥ 10 điểm LiDAR), không thừa khối ma, đúng lớp, khít thân, đáy chạm đường, sai lệch kích thước ≤ 15%, sai lệch hướng ≤ 15°. |
| **C2 — Phase 1 (bản gốc trước tự kiểm)** | 20 | `nop_bai/p1/goc/1.json` + `TEAM.md` | Chất lượng gán lượt đầu trước khi chỉnh sửa theo vòng Self-QC. **Không sửa sau khi đã xuất.** |
| **C3 — Phase 2 (tracking hoàn chỉnh)** | 30 | `nop_bai/p2/nhom.json` | 1 vật = 1 Track + 1 `gid` xuyên suốt 0–24, không vỡ Track, không tráo ID, đúng `Occluded (Q)` / `Outside (O)`, kích thước & lớp ổn định. |
| **C4 — Phase 2 (bản gốc trước tự kiểm)** | 10 | `nop_bai/p2/goc/1.json` + `TEAM.md` | Độ chính xác khi gộp Track và gắn `gid` ở lượt đầu trước khi sửa theo Self-QC. |
| **C5 — Quy trình & Sổ sách** | 10 | `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md`, `report/team/2A202603216_DoHuyKien.md` | Có biên bản hiệu chỉnh frame 0 & 12, sổ `SO_ID.csv` khớp 100% `gid` thực tế, biên bản tự kiểm lỗi cụ thể trước/sau sửa và báo cáo đầy đủ không còn placeholder `...`. |

### 2.3. Cấu trúc tệp cần có khi nộp bài (Bản cá nhân)

```text
K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID/
├── TEAM.md                                   # Đã điền thông tin cá nhân (STT 1, khúc 0–24)
├── QUYET_DINH.md                             # Copy từ mau/ -> ghi các quy ước & ca khó đã chốt
├── SO_ID.csv                                 # Copy từ mau/ -> danh sách đầy đủ toàn bộ gid
├── KIEM_CHEO.md                              # Copy từ mau/ -> nhật ký tự kiểm (Self-QC) P1 & P2
├── cvat/
│   └── d26_nhom_backup.zip                   # GIỮ NGUYÊN (không sửa, không xóa)
├── data/
│   └── NOTICE.md                             # GIỮ NGUYÊN (không sửa, không xóa)
├── nop_bai/
│   ├── p1/
│   │   ├── 1.json                            # Bản Phase 1 sau Self-QC
│   │   ├── nhom.json                         # Bản Phase 1 chốt nộp (copy từ 1.json, đúng tên nhom.json)
│   │   └── goc/
│   │       └── 1.json                        # Bản gốc Phase 1 TRƯỚC Self-QC (KHÔNG sửa lại)
│   └── p2/
│       ├── 1.json                            # Bản Phase 2 sau Self-QC
│       ├── nhom.json                         # Bản Phase 2 chốt nộp (copy từ 1.json, đúng tên nhom.json)
│       └── goc/
│           └── 1.json                        # Bản gốc Phase 2 TRƯỚC Self-QC (KHÔNG sửa lại)
└── report/
    └── team/
        ├── group_report.md                   # Báo cáo tổng hợp (ghi rõ thực hiện cá nhân)
        └── 2A202603216_DoHuyKien.md          # Báo cáo cá nhân (copy từ MSSV_HoTen.md và điền đủ)
```

---

## 3. Quy định bắt buộc & Các lỗi hay mất điểm oan

### 3.1. Liêm chính học thuật & AI (`RULES.md`)
- **NGHIÊM CẤM** dùng nhãn có sẵn từ bộ KITTI gốc hoặc dùng mô hình dự đoán / auto-annotation để tạo hay sửa cuboid và Track thay cho việc gán tay trên CVAT → **Vi phạm bị 0 điểm**.
- **KHÔNG** xem hoặc sao chép repo công khai của bạn/nhóm khác.
- Chỉ dùng AI để tra cứu thao tác CVAT, cú pháp Git/Python hoặc soát chính tả tài liệu; mọi quyết định gán nhãn và nội dung báo cáo phải tự làm và giải thích được khi vấn đáp.
- Không tách point cloud / ảnh camera từ `cvat/d26_nhom_backup.zip` đăng ra ngoài (giấy phép CC BY-NC-SA 3.0 Unported).

### 3.2. Các lỗi kỹ thuật rất dễ mất điểm cần tránh tuyệt đối
1. **Sửa `nop_bai/p1/` sau commit `Phase 1`:** Sau khi push commit với message `Phase 1`, tuyệt đối **không chỉnh sửa bất kỳ file nào trong `nop_bai/p1/`**.
2. **Sửa bản gốc trong `goc/`:** `nop_bai/p1/goc/1.json` và `nop_bai/p2/goc/1.json` phải là bản lưu **trước** vòng tự kiểm (Self-QC) và giữ nguyên mãi mãi.
3. **Đặt sai tên `nhom.json`:** Phải đặt chính xác là `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json` (KHÔNG để là `nhom_p1.json` hay `nhom_p2.json`).
4. **Giải nén Backup CVAT trực tiếp vào thư mục repo:** Luôn giải nén file `.zip` xuất từ CVAT ra một **thư mục bên ngoài repo** (ví dụ `D:\Temp\cvat_export\`), sau đó chỉ copy duy nhất file `annotations.json` vào `nop_bai/...`. Không bao giờ commit `.zip` tạo thêm hay `data/pointcloud/`, `data/related_images/`, `task.json`.
5. **Để sót placeholder trong `.md`:** Xóa sạch mọi chuỗi mẫu như `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `HoVaTen-MSSV`, và mọi dòng chỉ có dấu `...`.
6. **Quên lưu (`Ctrl+S`) trước khi Backup Task:** CVAT chỉ backup dữ liệu đã lưu trên server; quên bấm `Ctrl+S` sẽ xuất ra file JSON rỗng hoặc thiếu frame mới làm.
7. **Quên để Repo `Public` hoặc quên nộp link lên LMS:** Repo phải ở chế độ **Public** (kiểm tra bằng cửa sổ ẩn danh) và phải nộp link lên LMS trước deadline (`GMT+7`: ca sáng trước **23h59 cùng ngày**, ca chiều/tối trước **11h59 hôm sau**, hoặc theo giờ Key Coach công bố).

---

## 4. Tóm tắt Guideline gán nhãn 3D (Tra cứu nhanh)

### 4.1. Danh sách 5 lớp & kích thước tham khảo

| Lớp | Gồm | Không gồm | Kích thước tham khảo (Dài × Rộng × Cao, m) |
|---|---|---|---|
| `Car` | Sedan, hatchback, SUV, MPV chở người | | `4.0 × 1.8 × 1.5` |
| `Van` | Xe thùng kín chở hàng, minibus cỡ nhỏ | | `4.8 × 1.9 × 2.0` |
| `Truck` | Xe tải, đầu kéo | Rơ-moóc rời đỗ không đầu kéo | Từ `6.0 × 2.3 × 2.8` |
| `Pedestrian` | Người đứng, đi, chạy; **người dắt xe đạp** | Người ngồi trong xe, hình trên biển quảng cáo | `0.6 × 0.6 × 1.75` |
| `Cyclist` | **Người đang ngồi trên xe đạp** (1 khối bao cả người + xe) | Xe đạp dựng không có người | `1.8 × 0.7 × 1.7` |

### 4.2. Điều kiện ĐỂ ĐƯỢC GÁN một vật
Chỉ gán khi thỏa **ĐỦ CẢ 4 điều kiện**:
1. **Nhìn thấy trong ảnh camera** (đối chiếu ảnh RGB đi kèm frame).
2. Cách xe ghi hình tối đa **40 m**.
3. Có từ **10 điểm LiDAR** trở lên thuộc về vật.
4. **Không phải bóng phản chiếu** (trên kính, mặt đường ướt...).

### 4.3. Tiêu chuẩn vẽ khối (Cuboid) đúng
- **Ôm sát thân vật:** Không tính gương chiếu hậu, ăng-ten. Với `Pedestrian`, **tính cả balô / túi đang mang**.
- **Đáy khối chạm mặt đường:** Soi góc nhìn **Side** và **Front** để đáy vừa chạm mặt đất cạnh bánh xe/chân người — không lơ lửng và không chìm xuống đất.
- **Hướng (Heading):** Mũi khối (mũi tên hướng trên CVAT) phải chỉ đúng về **đầu xe** hoặc **phía mặt người**. Nếu 1 frame không nhìn rõ mặt/đầu xe, tua sang frame trước/sau để xác định theo hướng di chuyển.
- **Vật chỉ thấy một phần (bị che hoặc bị cắt mép):** **KHÔNG co nhỏ khối theo phần điểm thấy được!** Phải ước lượng kích thước thật từ frame thấy rõ nhất của vật đó và giữ nguyên kích thước thật.
- **Soi đủ 3 hình chiếu (`Top`, `Side`, `Front`)** trước khi chuyển sang vật tiếp theo.

### 4.4. Thuộc tính & Phân biệt 3 khái niệm hay nhầm

| Thuộc tính / Nút | Giá trị / Phím | Khi nào dùng |
|---|---|---|
| Thuộc tính `occlusion` | `0` / `1` / `2` | Dùng khi vật **vẫn hiện ≥ 10 điểm**: `0` = thấy gần đủ; `1` = bị che dưới một nửa (< 50%); `2` = bị che quá một nửa (≥ 50%). |
| Thuộc tính `truncated` | `không` / `có` | `có` khi vật bị cắt ngang ở mép khung ảnh camera. |
| Thuộc tính `uncertain` | `không` / `có` | `có` khi không chắc chắn về lớp hoặc kích thước (nên ghi thêm vào `QUYET_DINH.md`). |
| Thuộc tính `gid` | Số nguyên dương (`1`, `2`, `3`...) | **Phase 1: ĐỂ TRỐNG.** **Phase 2: BẮT BUỘC ĐIỀN** (không số `0` ở đầu như `01`, không chữ, không dấu cách). |
| Nút **Occluded** (trên thẻ Track) | Phím `Q` hoặc `/` | **Chỉ dùng ở Phase 2** tại các frame giữa mà vật **bị che hoàn toàn (0 điểm)** nhưng sau đó xuất hiện lại (khối được CVAT nội suy). Không xóa khối và không nhầm với thuộc tính `occlusion = 0/1/2`. |
| Nút **Outside** (trên thẻ Track) | Phím `O` | **Chỉ dùng ở Phase 2** tại **frame đầu tiên** vật đã rời hẳn khỏi vùng gán (Track sẽ ngừng hiển thị từ frame này trở đi). |

---

## 5. Bước 0 — Khởi động và kiểm tra CVAT 2.81.0

1. Mở **Docker Desktop** trên Windows và chờ trạng thái *Engine running*.
   - Nếu máy RAM 8 GB: đóng bớt trình duyệt/ứng dụng nặng và giới hạn RAM cho Docker Desktop khoảng 5 GB.
2. Mở PowerShell, đi tới thư mục cài đặt `cvat` trên máy bạn (đã cài từ GĐ1 Day 08) và chạy:
   ```powershell
   git checkout v2.81.0
   docker compose up -d
   ```
3. Mở trình duyệt **Chrome** hoặc **Edge**, truy cập `http://localhost:8080` và đăng nhập tài khoản CVAT local.
4. Kiểm tra phiên bản: bấm vào **tên tài khoản (góc trên bên phải) → About**, xác nhận đúng **2.81.0**.
   - Nếu máy đang ở phiên bản khác (như `2.83`), hãy thử tạo task từ `cvat/d26_nhom_backup.zip` ngay ở Bước 1. Nếu CVAT báo lỗi định dạng backup thì checkout lại đúng `v2.81.0` hoặc chụp màn hình báo Coach.
5. Tạo sẵn một thư mục tạm **nằm NGOÀI thư mục repo** để giải nén các file backup CVAT sau này, ví dụ:
   ```powershell
   New-Item -ItemType Directory -Force -Path "D:\VinUni\Day26\cvat_exports"
   ```

---

## 6. Bước 1 — Dựng khung Repo, bộ sổ cá nhân & tạo Task `P1` (CP1)

### 6.1. Kiểm tra Git & bảo mật email cá nhân
Mở PowerShell tại thư mục repo:
```powershell
cd D:\VinUni\Day26\K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID
git status
git remote -v
```
- Xác nhận remote trỏ tới đúng repo fork của bạn: `https://github.com/dohuykienkansy/K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID.git`.
- Kiểm tra trên GitHub đảm bảo repo đang ở chế độ **Public** (Settings → General → Danger Zone).
- *(Khuyến nghị từ `RULES.md`)* Vì repo để `Public`, nên dùng GitHub `noreply` email cho `git config user.email` để tránh lộ email cá nhân.

### 6.2. Chép 3 tệp sổ từ `mau/` ra thư mục gốc
Chạy lệnh PowerShell tại gốc repo:
```powershell
Copy-Item mau\QUYET_DINH.md .\QUYET_DINH.md
Copy-Item mau\SO_ID.csv .\SO_ID.csv
Copy-Item mau\KIEM_CHEO.md .\KIEM_CHEO.md
```

### 6.3. Điền thông tin vào `TEAM.md` (Bản cá nhân)
Mở [TEAM.md](TEAM.md), thay thế toàn bộ placeholder mẫu (`<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `...`) bằng thông tin cá nhân của bạn. Mẫu đề xuất:

```markdown
# Team

## Thông tin nhóm

- Tên nhóm: Cá nhân — DoHuyKien (đã xác nhận với Coach làm cá nhân)
- Lớp / Level: L2
- Repo nhóm: `K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID`

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp `1.json` và toàn bộ chuỗi frame 0–24.

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Đỗ Huy Kiên | 2A202603216 | <email-hoặc-noreply-của-bạn> | 0–24 | Cá nhân (kiêm toàn bộ vai trò: Gán nhãn, Giữ guideline, Giữ sổ ID, Tự kiểm QC & Báo cáo) |

## Cá nhân

Báo cáo cá nhân đặt tại: `report/team/2A202603216_DoHuyKien.md`.

### DoHuyKien-2A202603216

- **STT & khúc phụ trách:** STT 1 — Toàn bộ chuỗi frame 0–24 (Phase 1 & Phase 2).
- **Vai trò & phần việc cụ thể:** Tự thực hiện trọn vẹn hiệu chỉnh frame 0 & 12, gán 3D Cuboid (Phase 1), tự kiểm chéo (Self-QC), gộp Track & cấp `gid` (Phase 2), lập bộ sổ và viết báo cáo.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p2/1.json`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`.
```

### 6.4. Tạo Task `P1` trên CVAT
1. Vào `http://localhost:8080` → mục **Tasks** → bấm nút **`+`** → chọn **Create from backup**.
2. Chọn tệp `cvat/d26_nhom_backup.zip` trong thư mục repo.
3. Chờ CVAT import xong (tên mặc định sẽ là `d26v2-nhom-25`).
4. **Đổi tên ngay** từ `d26v2-nhom-25` thành **`P1`** (bấm vào tên task để sửa) để tránh nhầm lẫn khi tạo `P2` ở Phase 2.
5. Mở Job bên trong task `P1` và kiểm tra 4 yếu tố:
   - Hiển thị rõ **Point cloud 3D** và **Ảnh camera RGB** đi kèm.
   - Có đủ **5 nhãn**: `Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`.
   - Thanh frame chạy từ **`0` đến `24`** (tổng 25 frame).
   - Chưa có khối cuboid nào (`0` objects).

---

## 7. Bước 2 — Hiệu chỉnh chuẩn trên Frame 0 & Frame 12 (CP2)

Dù làm cá nhân (không cần đối chiếu nhiều người), bước này **rất quan trọng** vì vừa giúp bạn định chuẩn tay nghề để tránh vẽ lệch giữa đầu chuỗi và giữa chuỗi, vừa là **bằng chứng bắt buộc cho tiêu chí C5 (10 điểm)** trong `QUYET_DINH.md` và `group_report.md`.

1. Trong Task `P1`, hãy làm kỹ **Frame 0** trước, sau đó nhảy sang **Frame 12** (`gõ số 12` vào ô frame).
2. Ở mỗi frame (0 và 12), thực hiện lần lượt:
   - Xem **ảnh camera RGB** từ gần ra xa để đếm hết mọi đối tượng tiềm năng trong phạm vi **40 m** (dùng lưới/tọa độ trên Top View để ước lượng khoảng cách 40 m từ gốc tọa độ `(0, 0)` của xe LiDAR).
   - Kiểm tra số điểm LiDAR trên từng đối tượng (loại bỏ vật < 10 điểm hoặc ngoài 40 m hoặc không thấy trong ảnh camera).
   - Xác định mặt phẳng đường (cao độ `Z`) để đặt đáy cuboid thật chuẩn.
   - Chốt phân loại các xe lấp lửng (ví dụ SUV lớn là `Car` hay `Van`; xe tải nhỏ là `Van` hay `Truck`; người đi cạnh xe đạp là `Pedestrian` hay `Cyclist`).
3. **Ghi ngay vào `QUYET_DINH.md`** (ít nhất 4–6 dòng quy ước cụ thể từ Frame 0 & 12 và các ca khó gặp sau đó). Ví dụ mẫu bảng:

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, xe MPV/SUV lề phải (~18 m) | Xếp `Car` hay `Van`? | Chốt `Car` vì là xe chở người dạng SUV/MPV theo Guideline; chỉ xếp `Van` cho xe thùng kín chở hàng/minibus. | Đỗ Huy Kiên (1) |
| 2 | Frame 0, cụm điểm xe đỗ xa mép 40 m | Cách ~41 m, chỉ có ~7 điểm LiDAR, có gán không? | Không gán do vi phạm đồng thời ngưỡng > 40 m và < 10 điểm LiDAR. | Đỗ Huy Kiên (1) |
| 3 | Frame 12, xe bị che nửa sau bởi xe khác | Co box theo điểm thấy được hay kéo đủ thân xe? | Kéo đủ chiều dài thật (~4.2 m tham chiếu từ frame thấy rõ hơn), đặt `occlusion = 2`. | Đỗ Huy Kiên (1) |

4. Bấm **`Ctrl+S`** để lưu tiến độ trên CVAT.

---

## 8. Bước 3 — Phase 1: Gán Cuboid 3D, Tự kiểm (Self-QC) & Chốt mốc `Phase 1` (CP3)

### 8.1. Mẹo chia nhịp làm việc cá nhân cho 25 frame
Để tránh mỏi mắt và đảm bảo chất lượng đều tay từ đầu đến cuối, hãy chia 25 frame thành **4 chặng ngắn** giống đúng bảng phân khúc của đề bài (đầu chuỗi đông xe hơn nên ít frame hơn):
- **Chặng 1:** Frame `0–4` (5 frame)
- **Chặng 2:** Frame `5–9` (5 frame)
- **Chặng 3:** Frame `10–15` (6 frame)
- **Chặng 4:** Frame `16–24` (9 frame)

Sau mỗi chặng (khoảng 15–20 phút), bấm **`Ctrl+S`** và nghỉ mắt 1–2 phút.

### 8.2. Thao tác vẽ Cuboid 3D trên CVAT (Task `P1`)
1. Chọn công cụ vẽ **Cuboid** ở thanh trái → chọn đúng **Lớp** (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) → chọn chế độ **`Shape`** *(CHƯA dùng `Track` ở Phase 1!)*.
2. Nhấp đặt khối lên cụm điểm vật trong **Top View**, sau đó chỉnh kỹ trên cả **3 hình chiếu**:
   - **Top View:** Chỉnh vị trí tâm, dài/rộng ôm sát thân (bỏ gương), xoay mũi tên hướng đúng chiều đầu xe / mặt người.
   - **Side View:** Chỉnh đáy chạm mặt đường (không lơ lửng, không chìm đất), chỉnh chiều cao chạm nóc xe / đỉnh đầu người.
   - **Front View:** Kiểm tra độ rộng và độ cân tâm hai bên thân vật.
3. Đối chiếu lại **ảnh camera RGB** để đặt 3 thuộc tính trong mục `DETAILS`:
   - `occlusion`: `0` / `1` / `2`
   - `truncated`: `không` / `có`
   - `uncertain`: `không` / `có`
   - `gid`: **ĐỂ TRỐNG** (tuyệt đối chưa điền ở Phase 1).
4. **Mẹo giữ kích thước đồng nhất sẵn cho Phase 2:** Khi chuyển sang frame tiếp theo (`F`), hãy để ý kích thước (Dài × Rộng × Cao) của cùng một chiếc xe ở frame trước để vẽ gần bằng nhau (sai lệch ≤ 15%) — việc này vừa giúp điểm C1/C2 cao, vừa giúp Phase 2 Tracking siêu mượt.
5. Bấm **`Ctrl+S`** sau mỗi 1–2 frame.

### 8.3. Xuất bản GỐC lượt 1 (`nop_bai/p1/goc/1.json`) — TRƯỚC KHI TỰ KIỂM
Khi vừa vẽ xong hết frame `0` đến `24`:
1. Bấm **`Ctrl+S`** trong giao diện annotation của `P1`.
2. Ra trang **Tasks** → bấm menu `⋮` của task **`P1`** → chọn **Backup Task**.
3. Vào trang **Requests** → tải file `.zip` vừa tạo về `D:\VinUni\Day26\cvat_exports\P1_goc.zip`.
4. Giải nén `P1_goc.zip` vào `D:\VinUni\Day26\cvat_exports\P1_goc\` (**NGOÀI repo**).
5. Copy file `annotations.json` vừa giải nén vào đúng đường dẫn bản gốc:
   ```powershell
   Copy-Item "D:\VinUni\Day26\cvat_exports\P1_goc\annotations.json" ".\nop_bai\p1\goc\1.json"
   ```
   > **LƯU Ý QUAN TRỌNG:** Từ giây phút này, **TUYỆT ĐỐI KHÔNG SỬA** tệp `nop_bai/p1/goc/1.json` nữa!

### 8.4. Vòng Tự kiểm (Self-QC) Phase 1 & Ghi `KIEM_CHEO.md`
Mở lại task `P1`, tua ngược hoặc tua tuần tự từ frame `0` đến `24` với góc nhìn "người kiểm định khó tính" để tự bắt lỗi cho chính mình theo checklist:
- [ ] Có bỏ sót vật nào rõ trong camera, ≤ 40 m, ≥ 10 điểm LiDAR không?
- [ ] Có vẽ nhầm khối ma (bụi cây, cột điện, biển báo, xe đạp dựng không người, rơ-moóc rời, bóng phản chiếu) không?
- [ ] Có khối nào bị ngược hướng 180° (mũi tên chỉ về đuôi xe) không?
- [ ] Có khối nào bị lơ lửng trên mặt đất hoặc bị cắt ngang thân (Side/Front view) không?
- [ ] Kích thước cùng một vật giữa các frame liên tiếp có bị co giãn bất thường (> 15%) không?
- [ ] Có khối nào bị lỡ điền `gid` ở Phase 1 không? (Phải để trống).

Mỗi lỗi phát hiện được, **ghi 1 dòng vào `KIEM_CHEO.md`** trước và sau khi sửa trực tiếp trên CVAT. Mẫu:

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | Self-QC (Đỗ Huy Kiên) | 3 | Car bên trái (~15 m) | Đáy cuboid lơ lửng cao hơn mặt đường ~0.25 m trên Side view | Đã hạ đáy chạm mặt đường |
| P1 | Self-QC (Đỗ Huy Kiên) | 8 | Car đỗ lề phải | Ngược hướng 180° (mũi khối chỉ về đuôi xe) | Đã xoay lại đúng đầu xe |
| P1 | Self-QC (Đỗ Huy Kiên) | 14 | Pedestrian đi bộ vỉa hè | Bỏ sót khi gán lượt 1 (15 điểm LiDAR, cách 22 m) | Đã bổ sung cuboid `Pedestrian` |

### 8.5. Xuất bản hoàn chỉnh Phase 1 (`1.json` & `nhom.json`)
Sau khi sửa xong toàn bộ lỗi trên task `P1`:
1. Bấm **`Ctrl+S`**.
2. Thực hiện **Backup Task** cho `P1` một lần nữa → lưu file `.zip` thành `D:\VinUni\Day26\cvat_exports\P1_final.zip`.
   > **Giữ lại file `P1_final.zip` này!** Bạn sẽ dùng chính file này để tạo Task `P2` ở Bước 4.
3. Giải nén `P1_final.zip` ra `D:\VinUni\Day26\cvat_exports\P1_final\`.
4. Copy `annotations.json` vào **CẢ HAI** vị trí `1.json` và `nhom.json`:
   ```powershell
   Copy-Item "D:\VinUni\Day26\cvat_exports\P1_final\annotations.json" ".\nop_bai\p1\1.json"
   Copy-Item "D:\VinUni\Day26\cvat_exports\P1_final\annotations.json" ".\nop_bai\p1\nhom.json"
   ```

### 8.6. Kiểm tra nhanh Phase 1, Commit mốc `Phase 1` & Nộp Form
1. Chạy lệnh kiểm tra nhanh Phase 1 dành cho cá nhân ở [Mục 11.1](#111-kiểm-tra-nhanh-phase-1-bản-cá-nhân) để đảm bảo JSON không rỗng, đủ frame, không còn placeholder trong `TEAM.md` và không có rác Git.
2. Kiểm tra `git status --short` (chỉ được stage các file hợp lệ, không có `.zip` ngoài `cvat/` hay thư mục giải nén).
3. Commit với đúng lời nhắn **`Phase 1`** và push:
   ```powershell
   git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1/
   git commit -m "Phase 1"
   git push
   ```
4. Lấy **7 ký tự đầu mã commit `Phase 1`**:
   ```powershell
   git rev-parse --short=7 HEAD
   ```
5. Nếu Coach xác nhận cá nhân vẫn điền form: mở [Form nộp Phase 1](https://docs.google.com/forms/d/e/1FAIpQLSfvNA5SqNbL5TdMYUgxN8H1xjijw7CXsfwfcQts3Ve3J_xxMA/viewform), điền Họ tên + MSHV (`2A202603216`), link repo, 7 ký tự commit hash, và upload file `nop_bai/p1/nhom.json`.
6. **Chốt cứng Phase 1:** Từ bước này trở đi, **KHÔNG ĐƯỢC CHỈNH SỬA** bất kỳ file nào trong `nop_bai/p1/`.

---

## 9. Bước 4 — Phase 2: Tracking 3D, Cấp `gid` & Tự kiểm chuỗi 25 frame (CP4)

### 9.1. Tạo Task `P2` từ bản hoàn chỉnh của Phase 1
1. Trên CVAT (`http://localhost:8080`) → **Tasks → `+` → Create from backup**.
2. Chọn file **`D:\VinUni\Day26\cvat_exports\P1_final.zip`** (tuyệt đối không làm trực tiếp trên Task `P1` để giữ an toàn lịch sử!).
3. Mở task mới tạo và **đổi tên ngay thành `P2`**.
4. Mở Job trong `P2`, xác nhận toàn bộ các cuboid `Shape` từ Phase 1 đã hiện đầy đủ trên cả 25 frame.

### 9.2. Bảng phím tắt & 10 nút trên thẻ Track (cần nắm vững)

**Thanh công cụ bên trái (3 nút dưới công cụ cuboid):**
- **`M` (Merge — hai ô chữ nhật so le):** Gộp các cuboid `Shape` của cùng 1 vật ở nhiều frame thành 1 `CUBOID TRACK`.
- **`G` (Group — ô có khung bao):** **TUYỆT ĐỐI KHÔNG DÙNG** trong bài này! Group không tạo Track và không gán chung ID.
- **`Alt+M` (Split — ô bị chia đôi):** Cắt 1 Track thành 2 tại frame đang xem (dùng khi lỡ gộp nhầm 2 xe thành 1 Track).

**10 nút trên thẻ `CUBOID TRACK` ở bảng Objects bên phải (xem ảnh `docs/img/nut-track.jpg`):**
1. **Keyframe đầu (`|<`):** Nhảy đến frame đầu tiên của Track.
2. **Keyframe trước (`<`, phím `E`):** Lùi 1 keyframe.
3. **Keyframe sau (`>`, phím `R`):** Tiến 1 keyframe.
4. **Keyframe cuối (`>|`):** Nhảy đến frame cuối cùng của Track.
5. **Outside (phím `O`):** Đánh dấu vật đã rời hẳn vùng gán từ frame này.
6. **Lock (phím `L`):** Khóa Track sau khi làm xong để không bấm nhầm vào nó nữa! *(Rất hữu ích khi gộp hàng loạt!)*
7. **Occluded (phím `Q` hoặc `/`):** Đánh dấu vật bị che hoàn toàn (0 điểm) ở frame nội suy giữa chừng nhưng Track vẫn tiếp tục.
8. **Hidden (phím `H`):** Tạm ẩn khối trên khung 3D cho đỡ rối mắt (không xóa dữ liệu).
9. **Keyframe (phím `K`):** Sao đặc = frame này có keyframe do bạn đặt.
10. **Pinned (phím `P`):** Ghim khối tránh kéo lệch bằng chuột.

**Phím di chuyển & cứu hộ:** `F` (frame sau) · `D` (frame trước) · `Ctrl+Z` (hoàn tác, kể cả 1 lần Merge) · `Ctrl+S` (lưu ngay).

### 9.3. Quy trình gộp Track & cấp `gid` từng đối tượng (tránh rối & tránh sót)
> **Mẹo cực hay khi làm cá nhân 25 frame:** Làm **cuốn chiếu từng vật một** từ frame `0` đến `24`, xong vật nào **điền `gid` + ghi `SO_ID.csv` + bấm `Lock (L)` (hoặc tạm `Hidden (H)`)** ngay cho vật đó! Như vậy bạn không bao giờ bị gộp nhầm sang vật đã làm xong.

Với từng vật chưa thuộc Track (đang là `CUBOID SHAPE`):
1. Đứng tại **frame đầu tiên** vật xuất hiện (ví dụ frame `0`).
2. **Trường hợp A — Vật xuất hiện ở từ 2 frame trở lên:**
   - Bấm phím **`M`** (nút Merge bên trái sáng lên).
   - Click chuột vào cuboid của vật đó ở frame đầu tiên.
   - Bấm **`F`** sang từng frame tiếp theo mà vật còn hiện → click vào cuboid của **đúng vật đó** *(chọn đủ mọi frame vật xuất hiện, đừng bỏ cách frame!)*.
   - Đến frame cuối cùng vật xuất hiện (hết khối của vật đó), bấm phím **`M`** lần nữa để chốt gộp thành 1 `CUBOID TRACK`.
   - Kiểm tra bảng **Objects** bên phải: mục của vật đã đổi từ `CUBOID SHAPE` sang `CUBOID TRACK`.
   - **Kiểm tra frame kết thúc:** Nếu vật rời khỏi vùng gán trước frame 24 (ví dụ frame cuối vật hiện là `14`), chuyển sang frame `15` (frame ngay sau đó) và kiểm tra xem CVAT đã tự bật **Outside (`O`)** chưa; nếu chưa bật mà khối vẫn đứng yên ở frame 15 thì bấm **`O`** tại frame `15`!
   - **Kiểm tra frame bị che hoàn toàn (0 điểm) ở giữa:** Nếu vật hiện ở frame `5..8`, bị khuất hẳn ở frame `9..10` (0 điểm), rồi hiện lại ở frame `11..20`: bạn gộp chung khối `5..8` và `11..20` vào **cùng 1 Track**, rồi nhảy tới frame `9` và `10` (nơi CVAT tự nội suy khối) → bấm nút **Occluded (`Q` hoặc `/`)** cho cả 2 frame nội suy đó.
   - Mở mục **`DETAILS`** ở cuối thẻ `CUBOID TRACK` → điền **`gid`** là số nguyên dương liên tiếp (`1`, `2`, `3`, ... — **không thêm số 0 phía trước**, không dấu cách).
3. **Trường hợp B — Vật chỉ xuất hiện ở đúng 1 frame duy nhất trong cả 25 frame:**
   - CVAT không thể Merge 1 khối đơn thành Track → giữ nguyên là `CUBOID SHAPE`.
   - **Vẫn mở `DETAILS` của khối `CUBOID SHAPE` đó và điền `gid`** (cấp số nguyên dương tiếp theo) như bình thường!
4. **Trường hợp C — Vật ra khỏi vùng rồi quay lại:**
   - Nếu chắc chắn 100% là cùng 1 vật ngoài đời → gộp/giữ cùng `gid`.
   - Nếu không chắc chắn → cấp `gid` mới và **ghi lý do vào `QUYET_DINH.md`**.
5. **Cập nhật ngay 1 dòng vào `SO_ID.csv`** theo đúng 6 cột bắt buộc (`gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`):
   ```csv
   gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap
   1,Car,sedan trang ben trai gan xe ghi hinh,0,24,1
   2,Van,xe thung kin mau bac lan giua,0,16,1
   ```
   *(Lưu ý: không dùng dấu phẩy `,` bên trong cột `mo_ta` để tránh vỡ cột CSV!)*
6. Bấm **`L` (Lock)** khóa Track vừa hoàn thành, bấm **`Ctrl+S`**, rồi lặp lại cho vật tiếp theo cho đến khi không còn `CUBOID SHAPE` nào thiếu `gid` ở bất kỳ frame nào từ `0` đến `24`.

### 9.4. Soát bằng chế độ `Color by → Instance`
1. Ở góc giao diện CVAT (bảng điều khiển hiển thị bên phải), đổi chế độ màu sang **`Color by → Instance`** (mỗi Track sẽ có 1 màu riêng biệt).
2. Bỏ ẩn (`Unhide`) toàn bộ Track nếu trước đó có tạm ẩn.
3. Tua liên tục từ **frame `0` → `24`** bằng phím `F` (xem ảnh minh họa `docs/img/gan-id-qua-frame.png`):
   - **Đúng:** Mỗi chiếc xe/người giữ nguyên **1 màu duy nhất** từ lúc vào đến lúc ra.
   - **Sai (Tách ID / Vỡ Track):** Một vật đang màu đỏ bỗng nhảy sang màu tím ở frame sau → dùng **`M`** gộp 2 Track đó lại thành 1 (và chỉnh lại `gid` + `SO_ID.csv`).
   - **Sai (Tráo ID):** Hai vật tự nhiên đổi màu cho nhau → dùng **`Alt+M`** tách tại frame bắt đầu tráo rồi dùng **`M`** gộp lại cho đúng vật.
   - **Kiểm tra kích thước & lớp:** Trong cùng 1 Track, kích thước không được nhảy bất thường (người đi bộ cho phép lệch dài/rộng tối đa `0.2 m` theo bước chân) và không đổi lớp giữa chừng.

### 9.5. Xuất bản GỐC lượt 1 Phase 2 (`nop_bai/p2/goc/1.json`) — TRƯỚC SELF-QC
1. Bấm **`Ctrl+S`** trong Task `P2`.
2. Ra trang **Tasks** → menu `⋮` của `P2` → **Backup Task** → tải về `D:\VinUni\Day26\cvat_exports\P2_goc.zip`.
3. Giải nén ra `D:\VinUni\Day26\cvat_exports\P2_goc\`.
4. Copy `annotations.json` vào bản gốc Phase 2:
   ```powershell
   Copy-Item "D:\VinUni\Day26\cvat_exports\P2_goc\annotations.json" ".\nop_bai\p2\goc\1.json"
   ```
   > **TUYỆT ĐỐI KHÔNG SỬA** `nop_bai/p2/goc/1.json` sau bước này!

### 9.6. Vòng Tự kiểm (Self-QC) Phase 2, Ghi `KIEM_CHEO.md` & Xuất bản cuối (`1.json`, `nhom.json`)
1. Copy tạm bản vừa xuất ra kiểm tra tự động bằng script Python ở [Mục 11.2](#112-kiểm-tra-nhanh-phase-2-tracking--đối-chiếu-so_idcsv-bản-cá-nhân) — script sẽ quét toàn bộ 5 nhóm lỗi quan trọng giống `tools/ghep.py` và `tools/kiem_tra.py`:
   - Track/Shape bị **thiếu `gid`** hoặc `gid` sai định dạng (có số 0 đầu, có chữ/khoảng trắng).
   - **Một `gid` dùng cho 2 khối trong cùng 1 frame** (trùng ID).
   - **Một `gid` có nhiều lớp khác nhau** (đổi lớp giữa chừng).
   - **Track có khung kích thước dao động > 15%** giữa các keyframe liên tiếp (hoặc > 0.2 m với `Pedestrian`).
   - **Lệch danh sách `gid` / lớp / `frame_dau` / `frame_cuoi`** giữa JSON thực tế và `SO_ID.csv`.
2. Ghi toàn bộ các lỗi phát hiện được (từ kiểm tra tự động + soi lại bằng mắt `Color by → Instance`) vào **`KIEM_CHEO.md`** (cột `Phase = P2`).
3. Sửa triệt để mọi lỗi trực tiếp trên CVAT (Task `P2`) và cập nhật `SO_ID.csv` khớp 100%.
4. Bấm **`Ctrl+S`** → **Backup Task** `P2` lần cuối → lưu vào `D:\VinUni\Day26\cvat_exports\P2_final.zip` → giải nén ra `D:\VinUni\Day26\cvat_exports\P2_final\`.
5. Copy `annotations.json` vào `nop_bai/p2/1.json` và `nop_bai/p2/nhom.json`:
   ```powershell
   Copy-Item "D:\VinUni\Day26\cvat_exports\P2_final\annotations.json" ".\nop_bai\p2\1.json"
   Copy-Item "D:\VinUni\Day26\cvat_exports\P2_final\annotations.json" ".\nop_bai\p2\nhom.json"
   ```
   *(Nếu Coach yêu cầu chuyển các `shape` 1-frame sang `tracks` trong `nhom.json` giống đầu ra `ghep.py --track`, xem ghi chú ở Mục 11.2.)*
6. Chạy lại script kiểm tra ở [Mục 11.2](#112-kiểm-tra-nhanh-phase-2-tracking--đối-chiếu-so_idcsv-bản-cá-nhân) cho đến khi báo **0 lỗi**.

---

## 10. Bước 5 — Hoàn thiện Sổ sách, Báo cáo, Kiểm tra & Nộp bài lên LMS (CP5)

### 10.1. Hoàn thiện 4 tệp ở thư mục gốc
- **`TEAM.md`**: Kiểm tra lại không còn bất kỳ placeholder nào (`<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, `...`).
- **`QUYET_DINH.md`**: Có đủ các quy ước từ bước hiệu chỉnh Frame 0 & 12 và các ca khó gặp trong cả P1 & P2.
- **`SO_ID.csv`**: Đúng 6 cột tiêu đề `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`, số lượng `gid` và thông tin lớp/frame khớp 100% với `nop_bai/p2/nhom.json`.
- **`KIEM_CHEO.md`**: Có đầy đủ nhật ký Self-QC cho cả Phase 1 và Phase 2 (ghi rõ frame, vật, vấn đề, trạng thái đã sửa).

### 10.2. Hoàn thiện 2 tệp báo cáo trong `report/team/`
1. **`report/team/group_report.md`** (báo cáo tổng hợp — cần điền đủ để không thiếu file chấm điểm C5):
   - Mục 1 (Thông tin nhóm): Ghi rõ `Cá nhân — DoHuyKien`, số thành viên: `1` (đã xác nhận làm cá nhân trên lớp), link tới `TEAM.md`.
   - Mục 2 (Hiệu chỉnh): Tóm tắt kết quả rà soát & định chuẩn trên Frame 0 và Frame 12, các quy ước đã chốt trong `QUYET_DINH.md`.
   - Mục 3 (Số liệu lỗi trước & sau xử lý): Ghi số lỗi tìm thấy trong vòng Self-QC Phase 1 và Phase 2 (lúc đầu vs sau khi sửa về `0`, loại lỗi hay gặp nhất — ví dụ sai cao độ đáy, ngược hướng, sót vật xa, quên bật `Outside (O)`...).
   - Mục 4 (Ba ca khó nhất): Nêu cụ thể **3 trường hợp khó nhất** (ghi rõ frame, vật / `gid`, lý do khó, cách quyết định).
   - Mục 5 (Tổng hợp đóng góp): Liên kết `TEAM.md` và `report/team/2A202603216_DoHuyKien.md`.
   - Mục 6 (Nếu làm lại — đề xuất bổ sung guideline): Nêu 2–3 đề xuất cụ thể cho `GUIDELINE.md` hoặc quy trình kiểm tra.
   - **Quan trọng:** Xóa hết mọi dấu `...` trong file!

2. **Tạo và điền báo cáo cá nhân `report/team/2A202603216_DoHuyKien.md`**:
   ```powershell
   Copy-Item "report\team\MSSV_HoTen.md" "report\team\2A202603216_DoHuyKien.md"
   ```
   Mở `report/team/2A202603216_DoHuyKien.md`, đổi tiêu đề thành `# Báo cáo cá nhân — DoHuyKien-2A202603216`, xóa dòng hướng dẫn mẫu đầu file, điền đầy đủ cả 5 mục (Thông tin thành viên, Phần việc phụ trách, Đóng góp cụ thể, Bằng chứng, Tự đánh giá & bài học rút ra) và đảm bảo **không còn chữ `HoVaTen-MSSV` hay bất kỳ dấu `...` nào**.

### 10.3. Kiểm tra vệ sinh Git, Push & Nộp LMS
1. Chạy script tổng kiểm tra cuối cùng ở [Mục 11.3](#113-tổng-kiểm-tra-toàn-bộ-repo-bản-cá-nhân-tương-đương-kiem_trapy).
2. Kiểm tra `git status --short`:
   ```powershell
   git status --short
   ```
   - Đảm bảo **KHÔNG** có tệp `.zip` nào ngoài `cvat/d26_nhom_backup.zip`.
   - Đảm bảo **KHÔNG** có `data/pointcloud/`, `data/related_images/`, `annotations.json`, `task.json` ở thư mục gốc.
   - Đảm bảo **KHÔNG** có thay đổi nào bên trong `nop_bai/p1/` (vì đã chốt ở commit `Phase 1`).
   - *(Tùy chọn gọn repo)*: File `IMPLEMENTATION_GUIDE.md` này là tài liệu hướng dẫn riêng của bạn — bạn có thể giữ lại hoặc không stage khi commit (thêm `IMPLEMENTATION_GUIDE.md` vào `.git/info/exclude` nếu muốn repo nộp bài sạch đúng chuẩn cấu trúc đề).
3. Commit và Push bản nộp cuối:
   ```powershell
   git add TEAM.md QUYET_DINH.md SO_ID.csv KIEM_CHEO.md nop_bai/p2/ report/team/group_report.md report/team/2A202603216_DoHuyKien.md
   git commit -m "Phase 2 & Final submission"
   git push
   ```
4. **Kiểm tra ẩn danh:** Mở trình duyệt chế độ **Incognito / Ẩn danh**, dán URL:
   `https://github.com/dohuykienkansy/K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID`
   - Xác nhận xem được công khai mà **không cần đăng nhập GitHub**.
   - Xác nhận thấy đủ các file trong bảng cấu trúc ở Mục 2.3 và thấy lịch sử có commit `Phase 1` riêng trước commit cuối.
5. **Nộp link lên LMS** bằng tài khoản cá nhân trước deadline (`GMT+7`).

---

## 11. Phụ lục — Script PowerShell / Python kiểm tra nhanh cho bài làm cá nhân

Vì `tools/kiem_tra.py` và `tools/ghep.py` gốc đang giới hạn `--so-nguoi` là `4, 5, 6` (không sửa 2 file này để giữ nguyên đề gốc), bạn có thể chạy trực tiếp các câu lệnh Python một dòng dưới đây trong PowerShell tại thư mục gốc repo để tự kiểm tra kỹ lưỡng không thua gì tool gốc.

### 11.1. Kiểm tra nhanh Phase 1 (Bản cá nhân)
Chạy trước khi commit `Phase 1`:
```powershell
python -c "import json; from pathlib import Path
for rel in ['nop_bai/p1/goc/1.json','nop_bai/p1/1.json','nop_bai/p1/nhom.json']:
    p=Path(rel)
    assert p.exists(), f'THIEU {rel}'
    d=json.loads(p.read_text(encoding='utf-8-sig'))
    d=d[0] if isinstance(d,list) else d
    sh=[s for s in d.get('shapes',[]) if s.get('type')=='cuboid']
    tr=d.get('tracks',[])
    frames=sorted({s['frame'] for s in sh})
    has_gid=[s['frame'] for s in sh for a in s.get('attributes',[]) if a.get('name')=='gid' and str(a.get('value','')).strip()]
    print(f'{rel}: {len(sh)} cuboids, {len(tr)} tracks, {len(frames)} frames ({frames[0] if frames else None}..{frames[-1] if frames else None}), co_gid_som={len(has_gid)}')
"
```
**Kết quả đạt chuẩn:** Cả 3 file tồn tại, số cuboids > 0, `0 tracks`, đủ số frame đã gán (`0..24`), `co_gid_som=0`.

### 11.2. Kiểm tra nhanh Phase 2 (Tracking & Đối chiếu `SO_ID.csv`, Bản cá nhân)
Chạy sau khi xuất bản Phase 2 và cập nhật `SO_ID.csv`:
```powershell
python -c "import csv, json, re; from pathlib import Path
p=Path('nop_bai/p2/nhom.json'); d=json.loads(p.read_text(encoding='utf-8-sig')); d=d[0] if isinstance(d,list) else d
errs=[]; gids={}
def get_gid(*rows):
    for r in rows:
        for a in r.get('attributes',[]):
            if a.get('name')=='gid': return str(a.get('value','')).strip()
    return ''
for i,s in enumerate(d.get('shapes',[])):
    if s.get('type')!='cuboid': continue
    g=get_gid(s)
    if not re.fullmatch(r'[1-9]\d*', g): errs.append(f'Shape frame {s[\"frame\"]} ({s[\"label\"]}) loi gid=\"{g}\"')
    else: gids.setdefault(g,[]).append((s['frame'], s['label'], 'shape'))
for i,t in enumerate(d.get('tracks',[])):
    keys=sorted(t.get('shapes',[]), key=lambda x: x['frame'])
    g=get_gid(t, *keys)
    if not re.fullmatch(r'[1-9]\d*', g): errs.append(f'Track #{i} ({t[\"label\"]}, frame {keys[0][\"frame\"]}) loi gid=\"{g}\"')
    else:
        for k in keys:
            if not k.get('outside'): gids.setdefault(g,[]).append((k['frame'], t['label'], 'track'))
for g, items in sorted(gids.items(), key=lambda x: int(x[0])):
    fs=[x[0] for x in items]; lbs={x[1] for x in items}
    if len(lbs)>1: errs.append(f'gid={g} co nhieu lop: {lbs}')
    if len(fs)!=len(set(fs)): errs.append(f'gid={g} trung frame (2 khoi cung gid): {sorted(fs)}')
so=Path('SO_ID.csv')
if so.exists():
    rows=list(csv.DictReader(so.open(encoding='utf-8-sig')))
    csv_gids={r['gid'].strip(): r for r in rows if r.get('gid','').strip()}
    for g in set(gids)-set(csv_gids): errs.append(f'gid={g} co trong JSON nhung thieu trong SO_ID.csv')
    for g in set(csv_gids)-set(gids): errs.append(f'gid={g} co trong SO_ID.csv nhung khong co trong JSON')
    for g in set(gids)&set(csv_gids):
        lb_json=next(iter({x[1] for x in gids[g]}))
        if csv_gids[g]['lop'].strip()!=lb_json: errs.append(f'gid={g} lech lop: JSON={lb_json}, CSV={csv_gids[g][\"lop\"]}')
print(f'Tong tracks={len(d.get(\"tracks\",[]))}, shapes_1frame={len(d.get(\"shapes\",[]))}, tong gid hop le={len(gids)}')
print('SO LOI:', len(errs))
for e in errs: print(' -', e)
"
```
> **Lưu ý về `shapes_1frame`:** Nếu dòng output báo `shapes_1frame > 0`, đó là những vật chỉ xuất hiện đúng 1 frame trong cả chuỗi (CVAT không gộp 1 khối thành Track được). Hãy hỏi Coach (Mục 1.2) xem giữ nguyên trong `nhom.json` có ổn không; nếu Coach muốn mọi vật đều nằm trong mảng `tracks` giống đầu ra `tools/ghep.py --track`, bạn có thể chạy thêm 1 lệnh nhỏ để convert riêng các shape 1-frame đó sang track trong `nop_bai/p2/nhom.json`.

### 11.3. Tổng kiểm tra toàn bộ repo (Bản cá nhân — tương đương `kiem_tra.py`)
Chạy ngay trước khi commit/push cuối cùng:
```powershell
python -c "import csv, re; from pathlib import Path
ROOT=Path('.'); fails=[]; warns=[]
for f in ['cvat/d26_nhom_backup.zip','data/NOTICE.md','TEAM.md','QUYET_DINH.md','SO_ID.csv','KIEM_CHEO.md',
          'nop_bai/p1/1.json','nop_bai/p1/goc/1.json','nop_bai/p1/nhom.json',
          'nop_bai/p2/1.json','nop_bai/p2/goc/1.json','nop_bai/p2/nhom.json',
          'report/team/group_report.md','report/team/2A202603216_DoHuyKien.md']:
    if not (ROOT/f).exists(): fails.append(f'THIEU {f}')
for f in ['nop_bai/p1/nhom_p1.json','nop_bai/p2/nhom_p2.json']:
    if (ROOT/f).exists(): fails.append(f'SAI TEN FILE: {f} -> phai la nhom.json')
if (ROOT/'TEAM.md').exists():
    t=(ROOT/'TEAM.md').read_text(encoding='utf-8-sig')
    for tok in ('<TenNhom>','<HoVaTen>','<Level>','<MSSV>','<số>','Kn-L'):
        if tok in t: fails.append(f'TEAM.md con placeholder {tok}')
for md in ['report/team/group_report.md','report/team/2A202603216_DoHuyKien.md']:
    p=ROOT/md
    if p.exists():
        txt=p.read_text(encoding='utf-8-sig')
        if 'HoVaTen-MSSV' in txt or any(l.strip()=='...' or re.search(r':\s*\.\.\.\s*$', l.strip()) or re.match(r'^\d+\.\s*\.\.\.\s*$', l.strip()) for l in txt.splitlines()):
            fails.append(f'{md} con placeholder chua dien')
for z in ROOT.rglob('*.zip'):
    if z.as_posix()!='cvat/d26_nhom_backup.zip': warns.append(f'Co file zip ngoai cvat/: {z.as_posix()}')
if (ROOT/'data/pointcloud').exists() or (ROOT/'annotations.json').exists():
    fails.append('Phat hien file giai nen CVAT trong repo — hay xoa truoc khi commit!')
print('WARNS:', len(warns)); [print('[WARN]', w) for w in warns]
print('FAILS:', len(fails)); [print('[FAIL]', f) for f in fails]
print('KET QUA:', 'DAT' if not fails else 'CHUA DAT')
"
```

---

## 12. Checklist chốt trước khi nộp bài

- [ ] Đã xác nhận 4 điểm ở **Mục 1.2** với Coach (đặc biệt về phạm vi frame cá nhân và tool kiểm tra).
- [ ] Repo `K5-L2-DAY26-DoHuyKien-2A202603216-SequenceTrackingID` đang ở chế độ **Public** (mở được bằng cửa sổ ẩn danh).
- [ ] Giữ nguyên `cvat/d26_nhom_backup.zip` và `data/NOTICE.md`.
- [ ] Đã điền sạch `TEAM.md` (không còn placeholder `<...>` hay `...`).
- [ ] Có đủ 3 sổ ở thư mục gốc: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`.
- [ ] Đã commit + push mốc **`Phase 1`** (gồm `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p1/nhom.json`) và **không sửa lại `nop_bai/p1/`** sau đó.
- [ ] Đã nộp Form Phase 1 (nếu Coach áp dụng cho cá nhân).
- [ ] Đã giữ nguyên `nop_bai/p1/goc/1.json` và `nop_bai/p2/goc/1.json` (bản trước Self-QC).
- [ ] Có đủ `nop_bai/p2/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/nhom.json`; chạy kiểm tra Mục 11.2 đạt **0 lỗi** và đã soi `Color by → Instance` mượt 25 frame.
- [ ] Có đủ `report/team/group_report.md` và `report/team/2A202603216_DoHuyKien.md` (đã xóa sạch placeholder `...`).
- [ ] Chạy `git status --short` sạch sẽ: không commit `.zip` tạo thêm, không commit thư mục giải nén CVAT, không lộ mật khẩu/token.
- [ ] Đã push commit cuối lên GitHub và **tự nộp link repo công khai lên LMS** trước deadline (`GMT+7`).
