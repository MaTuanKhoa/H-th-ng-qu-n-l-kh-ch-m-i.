# Event Invite & Check-in API

Bộ API phục vụ quản lý khách mời, thiệp mời, RSVP, QR và check-in cho sự kiện.
Tài liệu được sinh từ OpenAPI 3.0.3.

## Tải về
- OpenAPI JSON: `event-invite-apis.json`
- OpenAPI YAML: `event-invite-apis.yaml`

## Cấu trúc chính
- **Guests**: CRUD khách mời, import CSV, tạo QR cho từng khách.
- **Invitations**: Tạo thiệp mời nhiều khách, gửi qua email/SMS, tra cứu thiệp.
- **Guest Portal**: Trang thiệp mời dành cho khách (qua token).
- **RSVP**: Ghi/đọc RSVP, thống kê & xuất CSV.
- **Check-in**: Quét QR / check-in thủ công, xem log.
- **Reports**: Báo cáo tổng hợp & xuất file.
- **Utils**: Health check, đổi invite token → access token ngắn hạn.

## Máy chủ mặc định
- `https://api.example.com` (Production)
- `http://localhost:8080` (Local Dev)

> Bạn có thể chỉnh `servers` trong file OpenAPI để phù hợp môi trường thực tế.

## Bảo mật
- **GuestTokenAuth (Bearer JWT)** cho các endpoint Guest Portal (`/api/guest/*`).  
- Các endpoint quản trị nên bổ sung cơ chế xác thực khác (ví dụ OAuth2 hoặc JWT riêng) khi triển khai thực tế.

## Các endpoint tiêu biểu

### Guests
- `POST /api/guests` – Tạo khách mời (validate Họ tên + SĐT, chống trùng SĐT).
- `GET /api/guests` – Danh sách + lọc (q, org, hasRsvp).
- `POST /api/guests:import` – Import CSV (hỗ trợ `dryRun` & `duplicatePolicy`).
- `POST /api/guests/{id}/qrcode` – Sinh QR duy nhất cho khách.

### Invitations
- `POST /api/invitations` – Tạo thiệp mời 1-n khách, cấu hình `expiresInHours`.
- `POST /api/invitations/{inviteId}:send` – Gửi thiệp (email/sms), có trạng thái gửi.

### Guest Portal & RSVP
- `GET /api/guest/portal` – Lấy dữ liệu trang thiệp mời (Bearer token).
- `POST /api/guest/rsvp` – Ghi nhận RSVP (GOING/DECLINED).
- `GET /api/guest/qrcode` – Trả QR nếu RSVP=GOING.

### Check-in
- `POST /api/checkin/scan` – Quét QR → check-in, chống trùng (409).
- `POST /api/checkin/manual` – Check-in thủ công theo guestId.
- `GET /api/checkin/logs` – Lịch sử check-in (lọc thời gian/từ khóa).

### Reports
- `GET /api/reports/overview` – Chỉ số tổng hợp (invited/going/declined/noResponse/checkedIn).
- `GET /api/reports/export` – Xuất CSV/XLSX.

### Utils
- `POST /api/auth/token:exchange` – Đổi inviteToken → accessToken ngắn hạn (Guest Portal).
- `GET /api/health` – Kiểm tra dịch vụ.

## Cách dùng nhanh với Swagger UI / Postman

### Swagger UI (tự host)
1. Cài Swagger UI (hoặc dùng docker image `swaggerapi/swagger-ui`).
2. Mount/serve file `event-invite-apis.yaml` và trỏ biến `SWAGGER_JSON` đến file đó.
3. Mở trình duyệt tại `http://localhost:8080` (tùy cấu hình).

### Postman
1. Mở Postman → **Import**.
2. Chọn file `event-invite-apis.json` hoặc `event-invite-apis.yaml`.
3. Tạo **Environment** với biến `baseUrl` (nếu muốn), ví dụ `http://localhost:8080`.
4. Thử các request mẫu sinh sẵn từ schema (Body/Params đã có kiểu dữ liệu).

## Ví dụ curl

Tạo khách mời:
```bash
curl -X POST http://localhost:8080/api/guests   -H "Content-Type: application/json"   -d '{"fullName":"Nguyen Van A","phone":"+84901234567","organization":"ACME"}'
```

Tạo thiệp mời cho nhiều khách:
```bash
curl -X POST http://localhost:8080/api/invitations   -H "Content-Type: application/json"   -d '{"guestIds":["g1","g2"],"expiresInHours":72}'
```

RSVP (Guest Portal – yêu cầu Bearer token):
```bash
curl -X POST http://localhost:8080/api/guest/rsvp   -H "Authorization: Bearer <guest-access-token>"   -H "Content-Type: application/json"   -d '{"status":"GOING","note":"See you!"}'
```

Check-in quét QR:
```bash
curl -X POST http://localhost:8080/api/checkin/scan   -H "Content-Type: application/json"   -d '{"qrId":"QR_xxx"}'
```

## Quy ước lỗi & mã trạng thái
- `400 Bad Request`: Dữ liệu không hợp lệ (ví dụ QR sai).
- `401/403 Unauthorized/Forbidden`: Thiếu/không đúng token.
- `404 Not Found`: Tài nguyên không tồn tại.
- `409 Conflict`: Xung đột nghiệp vụ (trùng SĐT, đã check-in).
- `410 Gone`: Invite token hết hạn.
- `5xx`: Lỗi hệ thống.

## Gợi ý triển khai
- Gắn `operationId` cho các thao tác gửi thiệp/import để truy vết log.
- Đảm bảo idempotency ở các endpoint gửi/nhập liệu khối lượng lớn.
- Thêm rate limit cho `/api/checkin/scan` và `/api/invitations/*:send`.
- Logging cấu trúc (JSON) & correlation-id cho việc theo dõi.

---

*Generated on 2025-09-10T01:50:43.023036*
