# Nguồn thô — Ngũ Hành Sơn và chuyên đề Thủy Sơn

Đợt thu thập đầu tiên **08/12/2026** theo ngày máy tại Việt Nam, tải từ **07/12/2026 UTC**; các nguồn chuyên đề sau đó tải **08/12/2026 UTC**. Phạm vi: tổng quan toàn danh thắng và các chuyên đề Thủy Sơn. Không nhập dữ liệu vào chatbot hoặc xuất bản corpus trong đợt này.

- Bài được cập nhật: [Danh thắng Ngũ Hành Sơn — tổng quan](../../curated/vi/DaNang/dia-diem/danh-thang-ngu-hanh-son/tong-quan.md).
- [Manifest tải nguồn](manifest.json): **62 mục**, gồm 10 nguồn tổng quan, **31 nguồn Thủy Sơn ban đầu**, 4 bài Tam Thai, 6 bài Huyền Không, 2 phóng sự ảnh đại tự Linh Nham, 3 bài Hoa Nghiêm, **4 bài Vân Thông/Vọng Hải** và **2 bài Linh Nham bổ sung**; có URL yêu cầu/URL cuối nếu có, trạng thái HTTP, đường dẫn, số byte và SHA-256. Các bản **48–52, 58–61** không ghi được giờ phản hồi chính xác nên để `archived_at_utc: null`. Số dẫn nguồn **45** của hồ sơ Tam Thai chỉ có URL tra trực tuyến, không có bản lưu và không nằm trong manifest.
- **61 bản gốc HTTP:** 60 HTML và 1 PDF; thêm **1 bản trích văn bản MOWCAP** được ghi nhãn riêng. Bốn phản hồi gzip giữ cả bytes vận chuyển `.html.gz` và HTML giải nén, không tính thành nguồn độc lập.
- Tên bài, tác giả/cơ quan, ngày bài và giới hạn nằm ở bảng dưới. Bản nguồn giữ nguyên, không sửa lỗi nội dung của cơ quan phát hành. Không tải toàn bộ website, ảnh minh họa hay các phụ lục chỉ được nhắc nhưng chưa có trong tệp.

**Đào sâu Thủy Sơn:** [danh mục nguồn 11–63, người viết/người được dẫn và giới hạn](thuy-son.md); [bộ tra cứu từng chùa và hang](../../curated/vi/DaNang/dia-diem/danh-thang-ngu-hanh-son/thuy-son/tong-quan.md); [nhân vật, người kể và chuyên gia](../../curated/vi/DaNang/dia-diem/danh-thang-ngu-hanh-son/thuy-son/nhan-vat-va-loi-ke.md); [du lịch, vé và tư vấn tham quan](../../curated/vi/DaNang/dia-diem/danh-thang-ngu-hanh-son/thuy-son/du-lich-va-tham-quan.md). Phần bảng dưới giữ phạm vi 10 nguồn tổng quan ban đầu; giới hạn cuối bài mô tả đợt tổng quan, phần cập nhật Thủy Sơn đọc theo hồ sơ riêng.

## Danh mục và nội dung đã dùng

| Chú thích | Bài / tác giả, cơ quan / ngày | Bản lưu | Nội dung và giới hạn |
| --- | --- | --- | --- |
| 1 | *Tổng Quan về Di tích Danh thắng NGŨ HÀNH SƠN* — Ban Quản lý Di tích Danh thắng Ngũ Hành Sơn; trang hiển thị **14/09/2024** | [HTML](nguon/bql-tong-quan-2024.html) | Quan hệ núi–chùa–hang, các tuyến phía đông/tây. Có dấu vết văn bản cũ, lỗi năm Minh Mạng 6 “1925”, mốc đặt tên 1825 khác nguồn Cục Di sản và số cao/diện tích Thủy Sơn chưa nhất quán; không lấy làm thông số đã chuẩn hóa. |
| 2 | *Bia ma nhai tại danh thắng Ngũ Hành Sơn, Đà Nẵng* — **Tuyết Chinh**, theo hồ sơ Cục Di sản văn hóa; **chưa xác minh ngày đăng** | [HTML](nguon/dsvh-ma-nhai.html) | 78 văn bản, phân bố, lịch sử, vấn đề bảo tồn. Không dùng ngày chạy ở đầu giao diện làm ngày bài; không kế thừa tổ hợp niên đại Phật lịch 2518/Ất Mùi 1955. |
| 3 | *Ma Nhai (Inscriptions) on the Marble Mountains, Danang City* — **MOWCAP Secretariat**; năm ghi danh **2022**, chưa rõ ngày đăng | [Trích văn bản](nguon/mowcap-danh-muc-2022.txt) | Danh mục MOWCAP xác nhận năm ghi danh, quy mô và giá trị. HTTP tại máy lỗi DNS; công cụ đọc web đọc được. Chỉ lưu đoạn Story, tên và các trường năm/cơ quan; không phải HTML gốc, không gán HTTP 200 hay thời điểm tải gốc không biết. |
| 4 | *Memory of the World Asia Pacific Regional Register Nomination Form: Ma Nhai…* — **Sở Văn hóa và Thể thao Đà Nẵng**, ký **Phạm Tấn Xử**, ngày ký **05/05/2022** | [PDF gốc](nguon/mowcap-ho-so-de-cu-2022.pdf) | Hồ sơ đề cử: mô tả, danh mục văn khắc, lịch sử và quản lý. Ngày ký không được dùng như ngày đăng website. **25 trang PDF, số in 3–27**; pypdf cảnh báo bảng xref nhưng đọc được đủ 25 trang. Giữ tệp gốc, không sửa PDF. |
| 5 | *Danh thắng Ngũ Hành Sơn được công nhận di tích quốc gia đặc biệt* — ký **HỘI AN**, Cổng thông tin thành phố Đà Nẵng; **26/12/2018** | [HTML](nguon/danang-xep-hang-2018.html) | Tin Quyết định 1820/QĐ-TTg ngày 24/12/2018, danh mục chùa và dấu tích Chăm. Không phải bản quyết định ký. Không tự suy tên đầy đủ của người ký hoặc khẳng định vị trí nguyên gốc của di vật chỉ từ nhận định “có thể”. |
| 6 | *Tu bổ Danh lam thắng cảnh quốc gia đặc biệt Ngũ Hành Sơn (Đà Nẵng)* — **Vũ Phương Nhi**, Báo Chính phủ; **11/07/2023, 15:18** | [HTML](nguon/chinh-phu-quy-hoach-2023.html), [gzip](nguon/chinh-phu-quy-hoach-2023.html.gz) | Tin Quyết định 822/QĐ-TTg, phạm vi 1.049.701 m² và định hướng quy hoạch. Không suy các tuyến, dự án hoặc dịch vụ trong quy hoạch đã hoạt động. |
| 7 | *Danh thắng Ngũ Hành Sơn* — **Trung tâm Xúc tiến Du lịch Đà Nẵng**; ngày hiển thị **01/08/2025**, metadata sửa **29/03/2026** | [HTML](nguon/du-lich-tong-quan-2025.html) | Địa chỉ và các nhóm điểm đến. URL `/en/` trả bài tiếng Việt. Mục Mộc Sơn lặp danh sách chùa Thổ Sơn; câu về Cảnh Hưng/thế kỷ XVII chưa nhất quán. Không dùng giá vé hoặc mọi câu “hiện nay” để xác nhận tình trạng hôm thu thập. |
| 8 | *Danh sách 94 xã, phường, đặc khu của thành phố Đà Nẵng mới* — Báo Chính phủ/Xây dựng chính sách; **04/08/2025, 09:00**; chưa xác minh cá nhân ký bài | [HTML](nguon/chinh-phu-phuong-moi-2025.html), [gzip](nguon/chinh-phu-phuong-moi-2025.html.gz) | Dùng **mục 7** về phường Ngũ Hành Sơn; không dùng đề xuất sắp xếp tháng 4/2025 như kết quả cuối cùng. |
| 9 | *Những giá trị đặc sắc tại Danh thắng Ngũ Hành Sơn* — **Lê Quang Tươi**, ký Trưởng ban BQL Khu du lịch thắng cảnh Ngũ Hành Sơn; **10/03/2017** | [HTML](nguon/bql-gia-tri-2017.html) | Năm nhóm giá trị cảnh quan, lịch sử, văn hóa và nghề đá. Chức danh theo năm bài; diễn giải phong thủy/tín ngưỡng không phải kết luận địa chất hoặc khảo cổ độc lập. |
| 10 | *Lễ đón nhận Bằng ghi danh Ma nhai…* — **Khánh Ngân–Khánh Trang**, Cục Di sản văn hóa; sự kiện **01/03/2023**, chưa rõ ngày đăng | [HTML](nguon/dsvh-le-don-nhan-2023.html) | Ngày lễ đón nhận, phân bố ma nhai, phát biểu **Hoàng Đạo Cương**, khi ấy Thứ trưởng Bộ VHTTDL. Diễn ý đúng bài dẫn, không giả làm cuộc phỏng vấn mới; không coi số di sản toàn quốc lúc đó là số hiện tại. |

## Điểm đọc trong PDF nguồn 4

Số trang PDF đếm từ trang đầu tệp tải được; số in là số nằm trên trang. Không dùng lẫn hai hệ số.

| Trang PDF / số in | Nội dung |
| --- | --- |
| 1 / 3 | Tóm tắt và giá trị bộ ma nhai |
| 3 / 5 | Tư cách pháp lý, dẫn xếp hạng năm 2018 |
| 4–5 / 6–7 | Danh mục và nhóm văn bản, phân bố; trang 5 / số in 7 ghi hai văn khắc Linh Nham bị xi măng phủ, chưa rõ nội dung |
| 6 / 8 | *Phổ Đà sơn Linh trung Phật*, 1640 |
| 7 / 9 | Văn khắc Vân Thông, 1631 |
| 8–9 / 10–11 | Bối cảnh lịch sử, Minh Mạng và mốc ban tên 1837 |
| 25 / 27 | Mục 14, ý kiến TS. Lê Xuân Thông và TS. Nguyễn Hoàng Thân được hồ sơ dẫn bằng tiếng Anh |

Những lời học giả được hồ sơ dẫn lại là **trích dẫn qua hồ sơ đề cử**, không tự coi đã đọc toàn bộ công trình gốc. Các ô chuyên gia/tài liệu chưa điền trong biểu mẫu không phải dữ kiện để biên soạn thêm. Không đưa thông tin liên lạc cá nhân của hồ sơ vào bài tổng quan.

## Các ranh giới biên tập

- Toàn quần thể không đồng nhất với Thủy Sơn; năm tên hành không loại trừ cách đếm sáu ngọn.
- Di tích quốc gia đặc biệt năm 2018, ghi danh tư liệu MOWCAP năm 2022 và lễ đón nhận năm 2023 là các mốc/đối tượng khác nhau; không đổi thành ghi danh Di sản thế giới toàn quần thể.
- Khoảng 2 km² mô tả cảnh quan và gần 105 ha quy hoạch là phạm vi khác; số chùa khác loại hình/thời điểm chưa được ép thành một tổng.
- Gợi ý tham quan là diễn giải biên tập, không phải lịch vận hành, tư vấn an toàn, tuyến chính thức hoặc khảo sát thực địa.
- Các hồ sơ con đã có chỉ được liên kết. Chưa rà soát lại toàn văn, chưa kiểm kê cổ vật hoặc tự phiên đọc minh văn, chưa xác nhận mã hiện vật.
