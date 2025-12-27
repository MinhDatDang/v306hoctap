# Streak Challenge AI — Toán 9 (Submission-ready)
**Trường PTDTBT THCS Mường Đun** · Offline/PWA · Import CSV · Báo cáo 7 ngày

## Chạy ngay
- Mở `index.html` bằng Chrome/Edge.
- Bấm **Tạo dữ liệu demo**.
  - Giáo viên: `gv01 / 123456`
  - Học sinh: `hs001 / 123456`

## Demo 7 ngày để nộp minh chứng
- Đăng nhập Giáo viên → chọn học sinh → **Tạo dữ liệu test 7 ngày**
- **Xem báo cáo** → **In/Lưu PDF**

## Cài như app (PWA)
- Chrome → Add to Home screen (hoặc bấm “Cài app” nếu có)

## Bản v4
- ✅ Giáo viên có nút **➕ Thêm HS** để thêm học sinh thủ công.
- ✅ Giáo viên & học sinh có thể chọn **số câu/ngày** (3/5/7/10/15).


## Import bằng Excel/Word (mới)
- **Danh sách học sinh:** hỗ trợ **.xlsx/.xls** (khuyến nghị) hoặc .csv.
  - Cột tối thiểu: `id, name, class`
  - Nếu muốn tạo tài khoản phụ huynh: thêm `parentId, parentName, parentPhone, parentPw`
- **Ngân hàng câu hỏi:** hỗ trợ **.docx** (khuyến nghị dạng BẢNG) hoặc .csv.
  - Header bảng Word: `subject, skill, diff, text, A, B, C, D, ans, explain, hint1, hint2, hint3`

## Vai trò Phụ huynh (mới)
- Giáo viên có thể **Thêm PH** thủ công và **gán học sinh**.
- Phụ huynh đăng nhập để xem **báo cáo 7 ngày** và **kết quả theo ngày** của học sinh.


---

## ☁ Đồng bộ dữ liệu giữa nhiều máy (không đổi giao diện)

Hiện tại dữ liệu đã **tự lưu** (nhập 1 lần là còn mãi).  
Để khi mở link trên **máy khác vẫn thấy đúng dữ liệu cũ** (máy A thêm học sinh, máy B mở vẫn thấy), bạn bật **Cloud Sync** theo Firebase (miễn phí).

### 1) Tạo Firebase Realtime Database
1. Vào Firebase Console → tạo Project.
2. Tạo Realtime Database (mode test tạm thời để thử nhanh).
3. (Khuyến nghị) Sau khi chạy ổn, chỉnh Rules để bảo mật.

### 2) Lấy cấu hình Web app
Firebase Console → Project settings → Your apps → Web app → copy cấu hình (apiKey, authDomain, databaseURL, projectId, appId, ...)

### 3) Dán vào `index.html`
Mở `index.html`, tìm khối:

```js
const CLOUD_SYNC={
  enabled:true,
  provider:"firebase_rtdb",
  firebaseConfig:{
    apiKey:"PASTE_API_KEY_HERE",
    authDomain:"PASTE_AUTH_DOMAIN_HERE",
    databaseURL:"PASTE_DATABASE_URL_HERE",
    projectId:"PASTE_PROJECT_ID_HERE",
    storageBucket:"PASTE_STORAGE_BUCKET_HERE",
    messagingSenderId:"PASTE_SENDER_ID_HERE",
    appId:"PASTE_APP_ID_HERE"
  },
  syncKey:"PTDTBT_THCS_PHINH_SANG",
  syncSecret:"CHANGE_ME_TO_A_RANDOM_SECRET"
};
```

- Dán config Firebase của bạn vào `firebaseConfig`.
- Đặt `syncKey` = 1 mã chung cho trường (các máy dùng cùng mã sẽ dùng chung dữ liệu).
- Đổi `syncSecret` thành 1 chuỗi bất kỳ (để tránh người khác đoán đường dẫn).

### 4) Xong
- Máy A thêm học sinh → dữ liệu tự đẩy lên cloud.
- Máy B mở link → tự kéo về, **không bị làm mới**.

> Lưu ý: Cloud Sync cần **có internet**. Nếu mất mạng vẫn dùng bình thường với dữ liệu máy hiện tại, khi có mạng sẽ tự đồng bộ lại.

