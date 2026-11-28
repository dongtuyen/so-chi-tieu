# Sổ Chi Tiêu

Ứng dụng web ghi chép chi tiêu cá nhân (chỉ phần chi), giao diện tiếng Việt, chạy hoàn toàn trên trình duyệt — chỉ một file `index.html`, không cần cài đặt hay máy chủ.

## Tính năng

- **Ghi nhanh bằng câu tự nhiên:** `phở bò 45k`, `grab 32k; cafe 35k`, `tiền nhà 4tr5`. App tự đọc số tiền (45k, 1tr2, 45.000đ…) và tự xếp vào 11 mục chi tiêu.
- **Tab Sổ:** xem chi tiêu từng ngày, chọn ngày bất kỳ, sửa/xóa từng khoản.
- **Tab Tổng hợp:** ngân sách tháng còn lại, hạn mức chi mỗi ngày, cảnh báo khi cần cắt giảm, lịch tháng đánh dấu ngày đạt/vượt hạn mức, tin tóm tắt mỗi ngày.
- **Tab Báo cáo:** phân bổ theo 3 nhóm (Thiết yếu / Mong muốn / Phát triển bản thân), chi tiết từng mục, so sánh cùng kỳ tháng trước, đề xuất cắt giảm kèm số tiền tiết kiệm ước tính.

**Hạn mức ngày** = (Ngân sách tháng − đã chi trước ngày đó) ÷ số ngày còn lại tính cả ngày đó. Khoản lớn (từ 10% ngân sách, như tiền nhà) không tính vào chi của ngày nhưng vẫn được trừ vào ngân sách.

## Dữ liệu

Khi mở từ GitHub Pages hoặc file trên máy, dữ liệu lưu trong `localStorage` của trình duyệt — không gửi đi đâu. Đổi trình duyệt/thiết bị hoặc xóa dữ liệu trang web sẽ mất sổ.

**Sao lưu:** vào tab **Tổng hợp → Sao lưu dữ liệu** để xuất file `.json` hoặc nhập lại file sao lưu (gộp vào sổ hiện có, không nhân đôi). Nên xuất file định kỳ để không mất dữ liệu.

Phiên bản chạy trong Claude (artifact) còn có đồng bộ giữa các thiết bị và nút "Phân tích cùng Claude"; hai tính năng này không có khi chạy ngoài Claude.

## Chạy

- Mở trực tiếp `index.html` bằng trình duyệt, hoặc
- Bật GitHub Pages: **Settings → Pages → Source: Deploy from a branch → `main` / root**. Trang sẽ ở `https://<tên-tài-khoản>.github.io/<tên-repo>/`.
