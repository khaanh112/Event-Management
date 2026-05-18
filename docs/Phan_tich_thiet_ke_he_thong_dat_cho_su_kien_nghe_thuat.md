**PHÂN TÍCH & THIẾT KẾ HỆ THỐNG
ĐẶT CHỖ SỰ KIỆN NGHỆ THUẬT**

# 1. Phạm vi và yêu cầu bài toán

Hệ thống phục vụ công ty tổ chức biểu diễn nghệ thuật trong việc quản lý sự kiện, địa điểm, ngày diễn, loại vé, đặt vé, thanh toán, phát hành vé điện tử, hủy sự kiện và hoàn tiền. Một sự kiện có thể diễn ra ở nhiều địa điểm/thành phố khác nhau và nhiều ngày tại mỗi địa điểm.

- Mã sự kiện, tên sự kiện, mô tả và trạng thái sự kiện phải được lưu trữ.

- Giá vé và số lượng vé được cố định cho tất cả các ngày diễn ra tại cùng một địa điểm, nhưng có thể khác nhau giữa các địa điểm.

- Người mua cung cấp tên, số điện thoại, email, sự kiện/ngày diễn, loại vé và số lượng vé trong mỗi lần đặt.

- Sau khi thanh toán thành công, hệ thống sinh vé điện tử và gửi đến email/điện thoại của khách hàng.

- Thông tin tài khoản thanh toán/hoàn tiền của khách hàng cần được lưu để xử lý hoàn tiền khi sự kiện bị hủy do lỗi công ty.

- Danh sách khách mời/nghệ sĩ có thể khác nhau theo từng thành phố/địa điểm của cùng một sự kiện; mỗi khách mời/nghệ sĩ chính phải có đúng 2 người backup.

# 2. Thực thể chính

- Sự kiện (Event)

- Thành phố (City)

- Địa điểm (Venue)

- Sự kiện tại địa điểm (Event Venue)

- Ngày diễn (Event Date)

- Loại vé/Cấu hình vé (Ticket Type/Ticket Config)

- Đơn đặt vé (Booking)

- Chi tiết đặt vé (Booking Item)

- Thanh toán/Hoàn tiền (Payment/Refund)

- Vé điện tử (E-ticket)

- Khách mời/Nghệ sĩ (Performer)

- Backup cho khách mời/nghệ sĩ (Performer Backup)

# 3. Actor bên ngoài hệ thống

| **Actor** | **Tương tác chính** |
| --- | --- |
| Người mua vé | Gửi yêu cầu đặt vé, thanh toán, nhận vé điện tử và thông báo. |
| Admin/Nhân viên công ty | Quản lý sự kiện, địa điểm, ngày diễn, cấu hình vé, nghệ sĩ và xử lý hủy sự kiện. |
| Cổng thanh toán | Nhận yêu cầu thanh toán/hoàn tiền và trả kết quả giao dịch. |
| Dịch vụ Email/SMS | Nhận lệnh gửi vé điện tử, thông báo thanh toán, thông báo hủy/hoàn tiền. |

Ghi chú: Khách mời/Nghệ sĩ là dữ liệu được hệ thống quản lý. Chỉ coi là actor nếu có chức năng đăng nhập/xem lịch/nhận xác nhận trực tiếp trong phạm vi hệ thống.

# 4. Chức năng hệ thống

- Quản lý sự kiện và địa điểm tổ chức.

- Quản lý ngày diễn theo từng sự kiện tại từng địa điểm.

- Quản lý loại vé, giá vé và số lượng vé theo từng sự kiện - địa điểm.

- Tiếp nhận và xử lý đặt vé.

- Xử lý thanh toán, lưu thông tin hoàn tiền và phát hành vé điện tử.

- Quản lý danh sách khách mời/nghệ sĩ và 2 backup theo từng sự kiện - địa điểm.

- Xử lý hủy sự kiện, hoàn tiền và gửi thông báo.

# 5. Luồng nghiệp vụ tổng quát

- Admin tạo sự kiện và khai báo các địa điểm/thành phố mà sự kiện sẽ diễn ra.

- Admin khai báo các ngày diễn cho từng sự kiện - địa điểm.

- Admin cấu hình loại vé, giá vé, tổng số lượng và số lượng còn lại cho từng sự kiện - địa điểm. Vé VIP mời có giá 0 nhưng vẫn phải có số lượng riêng.

- Admin khai báo danh sách khách mời/nghệ sĩ theo từng sự kiện - địa điểm và gán đúng 2 backup cho mỗi người chính.

- Người mua chọn sự kiện, ngày diễn, loại vé, số lượng vé và nhập tên, số điện thoại, email.

- Hệ thống kiểm tra sự kiện/ngày diễn còn mở bán và số lượng vé còn lại theo đúng sự kiện - địa điểm - loại vé.

- Hệ thống tạo đơn đặt vé và gửi yêu cầu thanh toán sang cổng thanh toán.

- Thanh toán thành công: hệ thống cập nhật trạng thái, lưu thông tin giao dịch/hoàn tiền, sinh vé điện tử và gửi email/SMS.

- Thanh toán thất bại/quá hạn: hệ thống cập nhật đơn thành failed/cancelled, hoàn trả số lượng vé đã tạm giữ vào event\_ticket\_configs.remaining\_quantity và thông báo cho người mua.

- Nếu sự kiện bị hủy do lỗi công ty: hệ thống lấy các đơn đã thanh toán, gửi yêu cầu hoàn tiền, cập nhật trạng thái và thông báo cho khách hàng.

# 6. Sơ đồ ngữ cảnh hệ thống (mô tả)

| **Nguồn/Đích ngoài** | **Luồng vào hệ thống** | **Luồng ra khỏi hệ thống** |
| --- | --- | --- |
| Người mua vé | Thông tin đặt vé, thông tin liên hệ, thông tin thanh toán. | Kết quả đặt vé, vé điện tử, thông báo thanh toán/hủy/hoàn tiền. |
| Admin/Nhân viên | Thông tin sự kiện, địa điểm, ngày diễn, cấu hình vé, nghệ sĩ, yêu cầu hủy. | Báo cáo/tra cứu trạng thái sự kiện, vé, đơn đặt và hoàn tiền. |
| Cổng thanh toán | Kết quả thanh toán, kết quả hoàn tiền. | Yêu cầu thanh toán, yêu cầu hoàn tiền. |
| Dịch vụ Email/SMS | Trạng thái gửi thông báo nếu có. | Nội dung vé điện tử và thông báo cần gửi. |

# 7. DFD mức 0

| **Process** | **Mô tả** |
| --- | --- |
| P1. Quản lý sự kiện & địa điểm | Tạo/cập nhật sự kiện, thành phố, địa điểm và liên kết sự kiện với địa điểm. |
| P2. Quản lý ngày diễn & cấu hình vé | Khai báo ngày diễn, loại vé, giá vé, tổng số lượng và số lượng còn lại theo từng sự kiện - địa điểm. |
| P3. Xử lý đặt vé | Nhận thông tin đặt vé, kiểm tra tính hợp lệ và tạo đơn đặt vé. |
| P4. Xử lý thanh toán & phát hành vé | Giao tiếp cổng thanh toán, cập nhật trạng thái, sinh vé điện tử và gửi thông báo. |
| P5. Quản lý khách mời/nghệ sĩ | Lưu danh sách nghệ sĩ theo từng sự kiện - địa điểm và quản lý backup. |
| P6. Xử lý hủy sự kiện & hoàn tiền | Hủy sự kiện/ngày/địa điểm, hoàn tiền cho đơn đã thanh toán và gửi thông báo. |

## 7.1. Data Stores chính

| **Mã** | **Data Store** |
| --- | --- |
| D1 | events |
| D2 | cities |
| D3 | venues |
| D4 | event\_venues |
| D5 | event\_dates |
| D6 | ticket\_types |
| D7 | event\_ticket\_configs |
| D8 | bookings |
| D9 | booking\_items |
| D10 | payments |
| D11 | e\_tickets |
| D12 | performers |
| D13 | event\_performers |
| D14 | event\_performer\_backups |

## 7.2. Luồng dữ liệu chính ở DFD mức 0

| **Luồng** | **Nội dung dữ liệu** | **Ghi chú** |
| --- | --- | --- |
| Admin/Nhân viên → P1 | Thông tin sự kiện, thành phố, địa điểm. | Admin tạo/cập nhật sự kiện, thành phố, địa điểm và liên kết sự kiện với địa điểm. |
| P1 → D1/D2/D3/D4 | Dữ liệu sự kiện, thành phố, địa điểm, event\_venue. | P1 ghi dữ liệu vào kho, không truyền trực tiếp cho P2/P5. |
| Admin/Nhân viên → P2 | Thông tin ngày diễn, loại vé, giá vé, số lượng vé. | Admin cấu hình lịch diễn và vé. |
| D4 → P2 | Thông tin event\_venue. | P2 đọc event\_venue từ kho D4 để khai báo ngày diễn và cấu hình vé. |
| P2 → D5/D6/D7 | Ngày diễn, loại vé, cấu hình vé. | P2 ghi dữ liệu cấu hình vào kho dữ liệu. |
| Admin/Nhân viên → P5 | Thông tin khách mời/nghệ sĩ và backup. | Admin quản lý danh sách nghệ sĩ theo từng sự kiện - địa điểm. |
| D4 → P5 | Thông tin event\_venue. | P5 đọc event\_venue từ kho D4 để gán nghệ sĩ. |
| P5 → D12/D13/D14 | Hồ sơ nghệ sĩ, nghệ sĩ theo event\_venue, backup. | Lưu thông tin nghệ sĩ và backup. |
| Người mua vé → P3 | Thông tin đặt vé, thông tin liên hệ, ngày diễn, loại vé, số lượng. | Người mua gửi yêu cầu đặt vé. |
| D1/D4/D5/D7 → P3 | Thông tin sự kiện, event\_venue, ngày diễn, cấu hình vé. | P3 đọc dữ liệu từ kho để kiểm tra đặt vé. |
| P3 → D8/D9 | Đơn đặt vé, chi tiết vé. | Tạo đơn pending và chi tiết đặt vé. |
| P3 → D7 | Số lượng vé tạm giữ. | Trừ remaining\_quantity để tránh bán vượt. |
| P3 → Người mua vé | Kết quả tạo đơn pending, thông tin cần thanh toán. | Trả kết quả đặt vé tạm thời cho người mua. |
| Người mua vé → P4 | Thông tin thanh toán, thông tin tài khoản hoàn tiền. | Người mua cung cấp thông tin thanh toán và hoàn tiền. |
| D8/D9 → P4 | Thông tin đơn đặt vé, chi tiết vé, tổng tiền. | P4 đọc đơn pending để xử lý thanh toán. |
| P4 → D10 | Thông tin thanh toán. | Tạo bản ghi payment. |
| P4 → Cổng thanh toán | Yêu cầu thanh toán. | Gửi yêu cầu thanh toán sang tác nhân ngoài. |
| Cổng thanh toán → P4 | Kết quả thanh toán. | Nhận kết quả thành công/thất bại/quá hạn. |
| P4 → D10/D8 | Kết quả thanh toán, trạng thái đơn. | Cập nhật payments và bookings. |
| P4 → D7 | Số lượng vé hoàn trả nếu thanh toán thất bại/quá hạn. | Cộng lại remaining\_quantity. |
| P4 → D11 | Vé điện tử. | Sinh vé điện tử khi thanh toán thành công. |
| P4 → Dịch vụ Email/SMS | Vé điện tử hoặc nội dung thông báo thanh toán. | Gửi vé/thông báo cho người mua. |
| P4 → Người mua vé | Kết quả thanh toán, vé điện tử hoặc thông báo thất bại. | Trả kết quả cho người mua. |
| Admin/Nhân viên → P6 | Yêu cầu hủy sự kiện, hủy theo địa điểm hoặc ngày diễn. | P6 nhận lệnh hủy từ tác nhân ngoài. |
| D1/D4/D5 → P6 | Thông tin sự kiện, event\_venue, ngày diễn. | P6 đọc dữ liệu để xác định phạm vi hủy. |
| P6 → D1/D4/D5 | Trạng thái hủy. | Cập nhật trạng thái cancelled. |
| D8/D10 → P6 | Danh sách đơn đã thanh toán và thông tin payment. | P6 lấy danh sách đơn cần hoàn tiền. |
| P6 → Cổng thanh toán | Yêu cầu hoàn tiền. | P6 gửi yêu cầu hoàn tiền trực tiếp sang cổng thanh toán. |
| Cổng thanh toán → P6 | Kết quả hoàn tiền. | Cổng thanh toán trả kết quả hoàn tiền. |
| P6 → D10/D8 | Trạng thái hoàn tiền, trạng thái đơn. | Cập nhật payments và bookings. |
| P6 → Dịch vụ Email/SMS | Nội dung thông báo hủy/hoàn tiền. | Gửi thông báo cho khách hàng. |
| P6 → Người mua vé | Thông báo hủy sự kiện/hoàn tiền. | Trả thông báo cho người mua. |

# 8. DFD mức 1

## 8.1. P1 - Quản lý sự kiện & địa điểm

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P1.1 | Nhận thông tin sự kiện từ Admin: mã sự kiện, tên sự kiện, mô tả, trạng thái. | Input từ Admin/Nhân viên |
| P1.2 | Tạo hoặc cập nhật sự kiện. | Ghi/cập nhật D1 events |
| P1.3 | Khai báo thành phố và địa điểm tổ chức, gồm địa chỉ và sức chứa. | Ghi/cập nhật D2 cities, D3 venues |
| P1.4 | Gán sự kiện với từng địa điểm tổ chức để tạo đơn vị event\_venue. | Ghi D4 event\_venues |

## 8.2. P2 - Quản lý ngày diễn & cấu hình vé

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P2.1 | Nhận yêu cầu khai báo ngày diễn/cấu hình vé từ Admin và đọc event\_venue tương ứng. | Input từ Admin/Nhân viên; đọc D4 event\_venues |
| P2.2 | Khai báo/cập nhật các ngày diễn thuộc event\_venue. | Ghi/cập nhật D5 event\_dates |
| P2.3 | Khai báo danh mục loại vé: VIP mời, hạng A, hạng B... | Ghi/cập nhật D6 ticket\_types |
| P2.4 | Kiểm tra tổng số vé dự kiến cấu hình không vượt sức chứa địa điểm trước khi ghi dữ liệu. | Đọc D3 venues.capacity; đọc D7 total\_quantity hiện có; kiểm tra tổng mới <= capacity |
| P2.5 | Nếu hợp lệ, ghi/cập nhật giá, tổng số lượng và số lượng còn lại theo event\_venue + ticket\_type. | Ghi/cập nhật D7 event\_ticket\_configs |

## 8.3. P3 - Xử lý đặt vé

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P3.1 | Nhận thông tin đặt vé: booker\_name, phone, email, event\_date\_id, ticket\_type/config\_id, quantity. | Input từ Người mua vé |
| P3.2 | Kiểm tra sự kiện và ngày diễn còn hợp lệ/mở bán. | Đọc D1 events, D5 event\_dates |
| P3.3 | Xác định event\_venue từ event\_date, sau đó kiểm tra loại vé và số lượng còn lại theo event\_venue + ticket\_type. | Đọc D4 event\_venues, D7 event\_ticket\_configs |
| P3.4 | Tạo đơn đặt vé và chi tiết đặt vé. | Ghi D8 bookings, D9 booking\_items |
| P3.5 | Tạm giữ/trừ số lượng vé còn lại để tránh bán vượt số lượng. | Cập nhật D7 event\_ticket\_configs.remaining\_quantity |
| P3.6 | Lưu đơn pending để P4 đọc và xử lý thanh toán. | Ghi D8 bookings.status = pending |

## 8.4. P4 - Xử lý thanh toán & phát hành vé

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P4.1 | Nhận thông tin thanh toán và thông tin hoàn tiền từ người mua: payment\_method, refund\_account\_name, refund\_account\_number, refund\_bank\_name. | Input từ Người mua vé; đọc D8, D9 |
| P4.2 | Tạo bản ghi thanh toán và gửi yêu cầu thanh toán sang cổng thanh toán. | Ghi D10 payments; output đến Cổng thanh toán |
| P4.3 | Nhận kết quả thanh toán. | Input từ Cổng thanh toán |
| P4.4 | Nếu thành công: cập nhật trạng thái thanh toán, trạng thái đơn đặt và lưu thông tin hoàn tiền do người mua cung cấp. | Cập nhật D10 payments.status = paid, D8 bookings.status = paid; ghi refund\_account\_name, refund\_account\_number, refund\_bank\_name vào D10 payments |
| P4.5 | Nếu thanh toán thành công: sinh vé điện tử theo từng vé/booking item và gửi email/SMS. | Ghi D11 e\_tickets; output đến Email/SMS |
| P4.6 | Nếu thanh toán thất bại/quá hạn: cập nhật payment/booking thất bại, hủy đơn và hoàn trả số lượng vé đã tạm giữ. | Cập nhật D10 status = failed/expired, D8 status = failed/cancelled, D7 remaining\_quantity += quantity |

## 8.5. P5 - Quản lý khách mời/nghệ sĩ

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P5.1 | Nhận yêu cầu gán khách mời/nghệ sĩ từ Admin và đọc event\_venue tương ứng. | Input từ Admin/Nhân viên; đọc D4 event\_venues |
| P5.2 | Thêm/cập nhật hồ sơ khách mời/nghệ sĩ. | Ghi/cập nhật D12 performers |
| P5.3 | Gán nghệ sĩ chính vào từng event\_venue với vai trò cụ thể. | Ghi/cập nhật D13 event\_performers |
| P5.4 | Gán đúng 2 người backup cho mỗi nghệ sĩ chính trong từng event\_venue. | Ghi/cập nhật D14 event\_performer\_backups |
| P5.5 | Kiểm tra ràng buộc mỗi nghệ sĩ chính có đủ 2 backup, không trùng với chính nghệ sĩ đó. | Đọc D13, D14 |

## 8.6. P6 - Xử lý hủy sự kiện & hoàn tiền

| **Bước** | **Xử lý** | **Dữ liệu đọc/ghi** |
| --- | --- | --- |
| P6.1 | Nhận yêu cầu hủy sự kiện, hủy theo địa điểm hoặc theo ngày diễn. | Input từ Admin/Nhân viên |
| P6.2 | Cập nhật trạng thái sự kiện/event\_venue/event\_date tương ứng. | Cập nhật D1, D4, D5 |
| P6.3 | Lấy danh sách đơn đã thanh toán bị ảnh hưởng. | Đọc D8 bookings, D10 payments |
| P6.4 | Tạo và gửi yêu cầu hoàn tiền trực tiếp sang cổng thanh toán. | Output đến Cổng thanh toán |
| P6.5 | Nhận kết quả hoàn tiền từ cổng thanh toán và cập nhật trạng thái. | Input từ Cổng thanh toán; cập nhật D10 payments, D8 bookings |
| P6.6 | Gửi thông báo hủy/hoàn tiền cho khách hàng. | Output đến Email/SMS; output đến Người mua vé |

# 9. Thiết kế Database đã hiệu chỉnh

## events

| **Field** | **Ý nghĩa** |
| --- | --- |
| event\_id | PK |
| event\_code | Mã sự kiện, duy nhất |
| event\_name | Tên sự kiện |
| description | Mô tả |
| status | Trạng thái: draft/open/closed/cancelled |
| created\_at | Ngày tạo |

## cities

| **Field** | **Ý nghĩa** |
| --- | --- |
| city\_id | PK |
| city\_name | Tên thành phố |

## venues

| **Field** | **Ý nghĩa** |
| --- | --- |
| venue\_id | PK |
| city\_id | FK đến cities |
| venue\_name | Tên địa điểm |
| address | Địa chỉ |
| capacity | Sức chứa |

## event\_venues

| **Field** | **Ý nghĩa** |
| --- | --- |
| event\_venue\_id | PK |
| event\_id | FK đến events |
| venue\_id | FK đến venues |
| status | Trạng thái tổ chức tại địa điểm này |

## event\_dates

| **Field** | **Ý nghĩa** |
| --- | --- |
| event\_date\_id | PK |
| event\_venue\_id | FK đến event\_venues |
| start\_datetime | Ngày giờ bắt đầu |
| end\_datetime | Ngày giờ kết thúc |
| status | Trạng thái ngày diễn |

## ticket\_types

| **Field** | **Ý nghĩa** |
| --- | --- |
| ticket\_type\_id | PK |
| type\_name | Tên loại vé: VIP, hạng A, hạng B... |
| is\_vip\_invite | Đánh dấu vé mời/VIP miễn phí |

## event\_ticket\_configs

| **Field** | **Ý nghĩa** |
| --- | --- |
| config\_id | PK |
| event\_venue\_id | FK đến event\_venues |
| ticket\_type\_id | FK đến ticket\_types |
| price | Giá vé; VIP mời có thể bằng 0 |
| total\_quantity | Tổng số lượng vé cho loại vé tại địa điểm |
| remaining\_quantity | Số lượng vé còn lại |

## bookings

| **Field** | **Ý nghĩa** |
| --- | --- |
| booking\_id | PK |
| booking\_code | Mã đơn đặt |
| booker\_name | Tên người đặt vé |
| phone | Số điện thoại người đặt |
| email | Email người đặt |
| event\_date\_id | FK đến event\_dates |
| status | Trạng thái đơn: pending/paid/failed/cancelled/refunded |
| total\_amount | Tổng tiền |
| created\_at | Thời điểm tạo đơn |

## booking\_items

| **Field** | **Ý nghĩa** |
| --- | --- |
| booking\_item\_id | PK |
| booking\_id | FK đến bookings |
| config\_id | FK đến event\_ticket\_configs |
| quantity | Số lượng vé đặt |
| unit\_price | Đơn giá tại thời điểm đặt |

## payments

| **Field** | **Ý nghĩa** |
| --- | --- |
| payment\_id | PK |
| booking\_id | FK đến bookings |
| payment\_method | Phương thức thanh toán |
| transaction\_code | Mã giao dịch |
| status | Trạng thái thanh toán/hoàn tiền: pending/paid/failed/expired/refunded |
| paid\_at | Thời điểm thanh toán thành công |
| refund\_account\_name | Tên chủ tài khoản hoàn tiền |
| refund\_account\_number | Số tài khoản/số định danh hoàn tiền |
| refund\_bank\_name | Tên ngân hàng/đơn vị thanh toán |

## e\_tickets

| **Field** | **Ý nghĩa** |
| --- | --- |
| e\_ticket\_id | PK |
| booking\_item\_id | FK đến booking\_items |
| ticket\_code | Mã vé duy nhất |
| qr\_code | Mã QR phục vụ check-in |
| status | Trạng thái vé: valid/used/cancelled/refunded |

## performers

| **Field** | **Ý nghĩa** |
| --- | --- |
| performer\_id | PK |
| performer\_name | Tên khách mời/nghệ sĩ |
| phone | Số điện thoại |
| email | Email |

## event\_performers

| **Field** | **Ý nghĩa** |
| --- | --- |
| event\_performer\_id | PK |
| event\_venue\_id | FK đến event\_venues |
| performer\_id | FK đến performers |
| role | Vai trò trong sự kiện tại địa điểm |

## event\_performer\_backups

| **Field** | **Ý nghĩa** |
| --- | --- |
| backup\_id | PK |
| event\_performer\_id | FK đến event\_performers |
| backup\_performer\_id | FK đến performers |
| backup\_order | Thứ tự backup: 1 hoặc 2 |

# 10. Ràng buộc nghiệp vụ quan trọng

- Một events có thể có nhiều event\_venues; một event\_venue thuộc đúng một sự kiện và một địa điểm.

- event\_dates phải thuộc event\_venues, không gắn trực tiếp event\_id + venue\_id rời rạc để tránh mất ngữ cảnh sự kiện tại địa điểm.

- event\_ticket\_configs gắn với event\_venue\_id để đảm bảo giá vé và số lượng vé khác nhau theo địa điểm, nhưng dùng chung cho mọi ngày diễn tại địa điểm đó.

- booking\_items phải tham chiếu config\_id để lưu đúng loại vé, giá vé và số lượng theo sự kiện - địa điểm.

- bookings lưu trực tiếp tên, số điện thoại, email người đặt vì đề bài không yêu cầu người mua phải có tài khoản.

- Mỗi event\_performers phải gắn với event\_venue\_id để cùng một sự kiện ở các thành phố/địa điểm khác nhau có thể có danh sách nghệ sĩ khác nhau.

- Mỗi event\_performer\_id phải có đúng 2 bản ghi trong event\_performer\_backups với backup\_order = 1 và 2.

- Tổng total\_quantity của các event\_ticket\_configs thuộc cùng một event\_venue không được vượt quá venues.capacity của địa điểm tương ứng. Nếu tính cả vé VIP mời, VIP cũng phải nằm trong tổng sức chứa.

- Thông tin hoàn tiền phải có luồng input rõ ràng từ người mua trong P4.1 và được lưu vào D10 payments ở P4.4. Có thể tách bảng refund\_accounts riêng nếu muốn chuẩn hóa sâu hơn.

- Khi thanh toán thất bại/quá hạn, P4.6 phải hủy đơn pending và cộng trả lại số lượng vé đã tạm giữ vào D7 event\_ticket\_configs.remaining\_quantity.
