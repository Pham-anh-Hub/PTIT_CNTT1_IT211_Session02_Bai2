# Phần 1 - Phân tích logic:
### POST và PUT khác nhau thế nào?

<b>POST</b>
* Dùng để tạo mới một tài nguyên.
* Thường gửi đến URL của tập tài nguyên, ví dụ: /api/customers.
* Không idempotent: gọi nhiều lần cùng một request có thể tạo ra nhiều bản ghi khác nhau.

<b>PUT</b>

Dùng để cập nhật một tài nguyên đã tồn tại.
Thường gửi đến URL có id cụ thể, ví dụ: /api/customers/1.
Idempotent: gọi nhiều lần cùng một request thì kết quả cuối cùng vẫn như nhau.


### Vì sao dùng POST cho cả tạo mới và cập nhật dễ gây lỗi trùng lặp?
* Vì POST không đảm bảo idempotent, nên khi người dùng bấm cập nhật nhiều lần, hoặc request bị gửi lại do mạng chậm, hệ thống có thể hiểu đó là một yêu cầu tạo mới khác và sinh ra bản ghi mới.

