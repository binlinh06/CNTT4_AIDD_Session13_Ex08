# Bài 08 — Hai nhóm cùng đến một phòng

## 1. Tái hiện sự cố và rà dữ liệu bằng `find-overlaps.js`

### Bước 1: Tái hiện đúng hai bước trong `docs/incident.md`

| Bước | Thao tác trên web (`Đặt phòng`) | Kết quả quan sát được (trước khi sửa) | Bằng chứng |
|---|---|---|---|
| 1a | Đặt lịch lẻ: **Phòng Sen**, tiêu đề `Họp nhóm anh Minh`, ngày `29/03/2027`, giờ `09:00–10:00`. | Đặt thành công (`Đã đặt phòng`). | — |
| 1b | Đặt lịch lặp hằng tuần: **Phòng Sen**, tiêu đề `Họp tuần chị Hà`, bắt đầu `22/03/2027`, `4` tuần, giờ `09:00–10:00`. | **Lỗi tái hiện 100%:** Web **không hiện hộp thoại hỏi trùng lịch**, báo thẳng `Đã đặt 4 buổi hằng tuần` và tạo đè thêm 1 lịch nữa vào `29/03/2027 09:00–10:00`. Vào màn `Phòng họp` ngày `29/03/2027` thấy Phòng Sen hiện **hai dòng** `09:00–10:00 đã đặt`. | `evidence/ex08-before-repro-no-modal.png`, `evidence/ex08-before-room-double-booked.png` |
| 1c | Chạy `node scripts/find-overlaps.js` | Phát hiện **1 cặp trùng giờ**: `firstId: 4`, `secondId: 6`, `roomId: 1` (Phòng Sen), `date: '2027-03-29'`, `09:00-10:00` vs `09:00-10:00`. | `evidence/ex08-step1-find-overlaps-before-fix.txt` |

### Bước 2: Đổi thứ tự (đặt lịch lặp trước, lịch lẻ sau) để thu hẹp chỗ nghi

| Bước | Thao tác trên web (Phòng Trúc) | Kết quả | Kết luận thu hẹp |
|---|---|---|---|
| 2a | Đặt lịch lặp hằng tuần trước: **Phòng Trúc**, từ `22/03/2027`, `4` tuần, `09:00–10:00`. | Đặt thành công (`Đã đặt 4 buổi hằng tuần`). | — |
| 2b | Đặt lịch lẻ sau: **Phòng Trúc**, ngày `29/03/2027`, `09:00–10:00`. | **Web chặn đúng:** Trả thông báo lỗi `Phòng đã có người đặt trong giờ này` (HTTP `409`), không tạo cặp trùng nào ở Phòng Trúc (`evidence/ex08-before-reverse-order-blocked.png`). | Nhánh đặt lịch lẻ (`!repeatWeekly`) kiểm tra trùng đúng; **lỗi nằm riêng ở nhánh kiểm tra trùng của lịch lặp hằng tuần (`repeatWeekly = true`)** khi trùng với lịch đã có ở các tuần sau tuần đầu tiên. |

## 2. Nguyên nhân gốc rễ và quy trình sửa 2 commit (Test trượt → Sửa lỗi)

### Nguyên nhân gốc rễ
- Tại `server/index.js` dòng 157 trong nhánh xử lý lịch lặp hằng tuần (`POST /api/bookings` khi `repeatWeekly === true`):
  ```js
  for (const candidateDate of candidateDates) {
    if (clashStmt.get(roomId, date, endTime, startTime)) { // <-- SAI: truyền `date` thay vì `candidateDate`
      conflictDates.push(candidateDate);
    } else {
      availableDates.push(candidateDate);
    }
  }
  ```
- Vòng lặp duyệt từng ngày `candidateDate` trong chuỗi tuần (`2027-03-22`, `2027-03-29`, `2027-04-05`, `2027-04-12`), nhưng khi gọi `clashStmt.get(...)` lại luôn truyền cố định biến `date` (ngày bắt đầu `2027-03-22`) thay vì `candidateDate`.
- **Hậu quả kép:**
  1. Nếu tuần đầu (`22/03`) trống còn tuần sau (`29/03`) đã có người đặt → truy vấn luôn thấy trống cho mọi tuần → tạo lịch đè lên ngày `29/03` mà không trả `409 partialConflict`.
  2. Nếu tuần đầu bị trùng còn các tuần sau trống → truy vấn luôn thấy trùng cho mọi tuần → trả sai *"Tất cả các tuần được chọn đều đã có lịch đặt"* thay vì hỏi đặt các tuần còn trống.
- **Lý do `npm test` ban đầu vẫn xanh:** File `tests/booking.api.test.js` chỉ có test đặt lịch lặp trên các tuần hoàn toàn trống, chưa có test nào cho trường hợp lịch lặp trùng một phần (`partialConflict` / `skipConflicts`).

### Hai commit sửa lỗi
1. **Commit 1 (`16f4b1b` — Test trượt):** `test: add failing tests reproducing recurring booking overlap` — Chỉ sửa `tests/booking.api.test.js`, bổ sung 2 test case (trùng ở tuần 2 như lời kể của anh Minh/chị Hà, và trùng ở tuần đầu còn tuần sau trống). Chạy `npm test` trượt đúng 2 test mới (`27 pass, 2 fail`, nhận `201` thay vì `409` ở ca trùng tuần 2 và `partialConflict: undefined` ở ca trùng tuần 1) — lưu tại `evidence/ex08-step3-red-test.txt`.
2. **Commit 2 (`6ccb40a` — Sửa lỗi):** `fix: check each candidate date for overlaps in recurring bookings` — Chỉ sửa 1 dòng trong `server/index.js` (`date` → `candidateDate`). Chạy `npm test` xanh toàn bộ **29/29 test** (`evidence/ex08-step3-green-test.txt`). Kiểm thử lại trên web xác nhận hộp thoại *"Trùng lịch một số tuần"* hiển thị đúng `29/03/2027` và cho chọn *"Đặt các tuần còn trống"* (`3` buổi) mà không gây chồng lịch (`evidence/ex08-after-conflict-modal.png`, `evidence/ex08-after-skip-conflicts-success.png`).

## 3. Chạy lại `find-overlaps.js` sau bản sửa & lời nhắn gửi lễ tân

### Kết quả chạy lại `node scripts/find-overlaps.js`
Sau khi áp bản sửa trên cùng CSDL `server/data.db` đã có cặp trùng trước đó, chạy lại `node scripts/find-overlaps.js` vẫn trả về đúng:
- `firstId: 4`, `secondId: 6`, `roomId: 1` (Phòng Sen), `date: '2027-03-29'`, `09:00-10:00` vs `09:00-10:00` → **`1 overlapping pair(s)`** (`evidence/ex08-step4-find-overlaps-after-fix.txt`).

### Lời nhắn gửi lễ tân

> Chào anh/chị lễ tân,
>
> Hệ thống đã được sửa lỗi khiến lịch lặp hằng tuần không kiểm tra trùng ở các tuần sau. Từ thời điểm này, khi đặt lịch lặp trùng một số tuần, web sẽ tự động dừng lại và hỏi xác nhận trước khi đặt các tuần còn trống, không còn phát sinh cặp lịch chồng giờ mới.
>
> **Lưu ý quan trọng về dữ liệu cũ:** Bản sửa lỗi **không tự động xóa hoặc thay đổi** cặp lịch đã bị đặt trùng trước đó (Phòng Sen, thứ Hai ngày `29/03/2027`, khung `09:00–10:00` giữa lịch lẻ của anh Minh và buổi ngày 29/03 trong chuỗi lặp của chị Hà) để tránh làm mất lịch họp của nhân viên ngoài ý muốn. Chạy rà soát hiện tại vẫn ghi nhận đúng 1 cặp trùng này.
>
> **Hướng xử lý đề xuất:**
> 1. Lễ tân liên hệ trực tiếp anh Minh và chị Hà để thống nhất một trong hai nhóm đổi phòng (hiện Phòng Trúc và Phòng Mai vẫn đang trống khung `09:00–10:00` ngày `29/03/2027`) hoặc đổi khung giờ.
> 2. Sau khi hai bên thống nhất, thực hiện **hủy đúng 1 buổi `29/03/2027`** (chọn *"Chỉ hủy buổi này"* nếu hủy phía lịch lặp của chị Hà) hoặc đổi giờ trực tiếp trên web, rồi đặt sang phòng/giờ mới — không xóa cứng dữ liệu trong hệ thống.
> 3. Sau khi cập nhật xong, chạy lại lệnh `node scripts/find-overlaps.js` để xác nhận kết quả về `0 overlapping pair(s)`.
