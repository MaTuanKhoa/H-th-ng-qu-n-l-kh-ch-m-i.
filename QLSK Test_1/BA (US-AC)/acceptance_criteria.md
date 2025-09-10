# Acceptance Criteria

## US-ORG-01: Tạo & quản lý hồ sơ khách mời
- Given tôi ở trang “Khách mời” When tôi tạo mới bản ghi hợp lệ Then hệ thống lưu thành công.
- Given khách mời tồn tại When chỉnh sửa Then hệ thống cập nhật.
- Given khách mời tồn tại When xóa Then hệ thống xác nhận và chỉ xóa nếu chưa check-in.
- Validation: Họ tên và SĐT bắt buộc, đúng định dạng.
- Duplicate: Nếu SĐT trùng, hệ thống cảnh báo và không cho tạo mới.

## US-ORG-02: Import khách mời từ CSV
- Given file CSV đúng định dạng When nhấn “Xem trước” Then hiển thị preview.
- Given có bản ghi thiếu Họ tên/SĐT When nhập Then bỏ qua dòng lỗi, báo cáo lỗi.
- Given trùng SĐT When nhập Then hệ thống xử lý theo chính sách chọn.
- Then hiển thị số liệu nhập thành công/lỗi.

## US-ORG-03: Sinh QR code duy nhất cho khách mời
- Given hồ sơ khách mời tồn tại When sinh QR Then tạo QR duy nhất.
- Then QR có thể tải về và link đến trang thiệp mời.

## US-ORG-04: Tạo & gửi thiệp mời kèm link QR
- Given khách mời có QR When tạo thiệp Then sinh link duy nhất.
- Given thiệp tồn tại When gửi Then ghi log gửi thành công/thất bại.
- Security: Link token hóa, hết hạn theo cấu hình.

## US-ORG-05: Xem trạng thái RSVP theo thời gian thực
- Given có phản hồi RSVP When xem dashboard Then hiển thị số liệu tổng, chi tiết, lọc.
- Then xuất CSV có đầy đủ thông tin khách.
- Then thay đổi RSVP được ghi nhận thời điểm cập nhật.

## US-ORG-06: Quét QR để check-in
- Given QR hợp lệ When quét Then ghi nhận check-in, hiển thị thông tin.
- Given QR đã check-in When quét Then cảnh báo đã check-in.
- Given QR không hợp lệ When quét Then báo lỗi.
- Then có thể tìm thủ công để check-in.

## US-GUEST-01: Xem thiệp mời & chương trình cơ bản
- Given link hợp lệ When mở Then hiển thị thông tin cá nhân + chương trình.
- Given token sai/hết hạn When mở Then báo lỗi.

## US-GUEST-02: Gửi phản hồi RSVP
- Given ở trang thiệp mời When chọn Tham gia/Từ chối Then ghi nhận trạng thái và xác nhận.
- Then cho phép nhập ghi chú đặc biệt.
- Then có thể cập nhật RSVP trước hạn chót.

## US-GUEST-03: Nhận & lưu QR tham dự
- Given RSVP = Tham gia When mở trang Then hiển thị/tải QR.
- Given RSVP = Từ chối When mở trang Then không hiển thị QR.

## US-GUEST-04: Check-in tại sự kiện bằng QR
- Given QR hợp lệ When quét Then check-in thành công.

## US-ORG-07: Xuất báo cáo tổng hợp
- Given dữ liệu tồn tại When xuất báo cáo Then có file CSV/XLSX với các chỉ số tổng hợp.