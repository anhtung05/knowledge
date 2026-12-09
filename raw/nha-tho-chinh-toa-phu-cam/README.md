# Phủ Cam — hồ sơ nguồn thô và đồng bộ corpus

Ngày thu thập theo giờ Việt Nam: **9/12/2026**. Đây là corpus làm việc chưa publish. Nguồn được chọn cho lịch sử, kiến trúc, tín ngưỡng Công giáo, cộng đồng và tham quan Nhà thờ Chính tòa Phủ Cam; không mở rộng thành toàn bộ lịch sử Công giáo Việt Nam.

## Cấu trúc đồng bộ

- [Mục lục curated](../../curated/vi/hue/dia-diem/nha-tho-chinh-toa-phu-cam/tong-quan.md): 37 bài, tiêu đề `#`, trích dẫn số và mục nguồn, không có YAML frontmatter.
- [Kịch bản tour](../../tour-context/vi/nha-tho-chinh-toa-phu-cam/overview.md): 5 file gồm s0 và bốn chặng, chỉ phần này dùng YAML frontmatter; vai hư cấu, draft, `scene_id: null`.
- [sources.json](sources.json): 39 nguồn, metadata, bản lưu, SHA-256, kích thước và ánh xạ nguồn cho từng file curated/tour.
- [Đối chiếu sai biệt](doi-chieu-va-gioi-han.md): quyết định biên tập và câu hỏi chưa giải quyết.
- [Thư mục nghiên cứu](thu-muc-chuyen-sau.md): đường đọc và các tài liệu còn cần tìm, không giả làm đã thu thập.
- [verification.json](verification.json): kết quả kiểm tra cấu trúc, tham chiếu, liên kết và hash; không phải phản biện học thuật hoặc biên bản thực địa.

## Quy tắc lưu nguồn

38 trang HTML giữ nguyên bytes phản hồi sau khi thư viện HTTP giải mã content-encoding; không làm sạch, đổi câu chữ hay sửa lỗi bên trong. Đường dẫn `local_file` tính từ thư mục raw này; đường dẫn bài trong manifest tính từ gốc repo. Thời điểm tải UTC, URL cuối, loại nội dung, số bytes và hash ghi riêng cho từng nguồn.

Nguồn UNESCO số 31 bị HTTP 403; mở qua web cũng không đọc được toàn văn. File `.index.txt` giữ nguyên kết quả tra cứu chỉ mục với lời dẫn về provenance. Nó **không phải HTML gốc**, không phải bản đồ đã kiểm tra toàn văn. Lần tải lỗi được giữ trong `original_http_attempt`, `http_status` bản trích để null. Nguồn [3] là chứng cứ trực tiếp cho việc không gắn nhãn quần thể cố đô cho nhà thờ.

Không tải ảnh, âm thanh hoặc video trong các trang. Lịch Giáng sinh 2026 nằm trong ảnh, chưa được phiên âm nên không đưa giờ cụ thể. HTML có thể chứa menu, dữ liệu nhúng hoặc nội dung giao diện; bản lưu không được mô tả như văn bản bài báo đã làm sạch.

## Mức xác minh

Rà những đoạn dùng cho khẳng định được trích; không xác nhận độc lập mọi nội dung toàn trang. Chưa khảo sát hiện trường, kiểm kê hiện vật, đọc hồ sơ hoàn công hoặc xác minh đầy đủ quyền tiếp đón. Ngày thu thập khác ngày hiệu lực của giờ lễ, địa giới, nhân sự và quy định.

Số trích dẫn ổn định trong **riêng chuyên đề Phủ Cam**, độc lập với số nguồn Champa. `curated_documents` và `tour_documents` ánh xạ từng số sang ID nguồn, nên có thể truy ngược câu trả lời về bản lưu. Các file biên tập ở raw không bị trình bày như nguồn nguyên bản.

## Danh mục 39 nguồn

| Số | Nguồn trực tuyến | Tác giả/cơ quan | Bản lưu | Hình thức |
|---|---|---|---|---|
| 1 | [Lược sử Giáo xứ Chính Tòa Phủ Cam](https://tonggiaophanhue.org/tgp-hue/hat-chinh-toa/luoc-su-giao-xu-chinh-toa-phu-cam/) | Nhóm Biên sử Tổng Giáo phận Huế | [tgp-luoc-su](nguon/tgp-luoc-su.html) | HTML phản hồi gốc |
| 2 | [Nhà thờ Phú Cam](https://visithue.vn/Nha-tho-Phu-Cam.html/?pid=MTkyNzd8Y3NkbGRs0) | Visit Hue – cổng thông tin du lịch Huế | [visithue-kien-truc](nguon/visithue-kien-truc.html) | HTML phản hồi gốc |
| 3 | [Nhà thờ Phủ Cam](https://www.tapchikientruc.com.vn/tac-gia-tac-pham/nha-tho-phu-cam.html) | Nguyễn Trần Đức Anh (Hà Thành) – Tạp chí Kiến Trúc | [tckt-phu-cam](nguon/tckt-phu-cam.html) | HTML phản hồi gốc |
| 4 | [Giáo xứ Chính tòa Phủ Cam – giờ lễ và địa chỉ](https://tonggiaophanhue.org/nha-tho/giao-xu-go-dau/) | Tổng Giáo phận Huế | [tgp-gio-le](nguon/tgp-gio-le.html) | HTML phản hồi gốc |
| 5 | [Nhà thờ Chính tòa Phủ Cam](https://ubdkcgvn.org.vn/vi/tin-tuc-hoat-dong/nha-tho-chinh-toa-phu-cam-o81E01324.html) | Chính Nghĩa – Ủy ban Đoàn kết Công giáo Việt Nam | [ubdk-phu-cam](nguon/ubdk-phu-cam.html) | HTML phản hồi gốc |
| 6 | [0030 – LANGLOIS Pierre](https://irfa.paris/missionnaire/0030-langlois-pierre/) | Institut de recherche France-Asie (IRFA) | [irfa-langlois](nguon/irfa-langlois.html) | HTML phản hồi gốc |
| 7 | [1272 – ALLYS Eugène](https://irfa.paris/missionnaire/1272-allys-eugene/) | Institut de recherche France-Asie (IRFA) | [irfa-allys](nguon/irfa-allys.html) | HTML phản hồi gốc |
| 8 | [Giải thưởng Khôi Nguyên – La Mã của KTS Ngô Viết Thụ và việc đào tạo KTS theo trường phái Beaux-Arts](https://www.tapchikientruc.com.vn/tac-gia-tac-pham/giai-thuong-khoi-nguyen-la-ma-cua-kts-ngo-viet-thu-va-viec-dao-tao-kts-theo-truong-phai-beaux-arts.html) | Ngô Viết Nam Sơn – Tạp chí Kiến Trúc | [tckt-prix-rome](nguon/tckt-prix-rome.html) | HTML phản hồi gốc |
| 9 | [NGÔ VIẾT THỤ](https://ngoviet.org/ngovietthu/) | NGÔ VIẾT – tư liệu kiến trúc và gia đình | [ngoviet-tieu-su](nguon/ngoviet-tieu-su.html) | HTML phản hồi gốc |
| 10 | [Vài chuyện ở địa danh Phủ Cam](https://visithue.vn/Vai-chuyen-o-dia-danh-Phu-Cam.html/?pid=MjAxMDZ8Y3NkbGRs0) | Hồ Hoàng Thảo – Visit Hue, dẫn nguồn Báo Thừa Thiên Huế | [visithue-dia-danh](nguon/visithue-dia-danh.html) | HTML phản hồi gốc |
| 11 | [Làng nón Phú Cam](https://vietnamtourism.vn/index.php/tourism/items/1671/5) | Cục Du lịch Quốc gia Việt Nam | [vnat-lang-non](nguon/vnat-lang-non.html) | HTML phản hồi gốc |
| 12 | [Thánh Phaolô Tống Viết Bường, tử đạo ngày 23 tháng 10 năm 1833](https://hdgmvietnam.com/chi-tiet/thanh-phaolo-tong-viet-buong-tu-dao-ngay-23-thang-10-nam-1833-48894) | Hội đồng Giám mục Việt Nam | [hdgm-tong-viet-buong](nguon/hdgm-tong-viet-buong.html) | HTML phản hồi gốc |
| 13 | [Lễ kính hai Thánh Tông Đồ Phêrô và Phaolô – Bổn mạng Giáo xứ Chính Tòa Phủ Cam năm 2024](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/le-kinh-hai-thanh-tong-do-phero-va-phaolo-bon-mang-giao-xu-chinh-toa-phu-cam-nam-2024/) | Tổng Giáo phận Huế | [tgp-bon-mang-2024](nguon/tgp-bon-mang-2024.html) | HTML phản hồi gốc |
| 14 | [Giáo xứ Chính tòa Phủ Cam – Khai mạc Tháng Hoa 2025](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/giao-xu-chinh-toa-phu-cam-khai-mac-thang-hoa-2025/) | Tổng Giáo phận Huế | [tgp-thang-hoa-2025](nguon/tgp-thang-hoa-2025.html) | HTML phản hồi gốc |
| 15 | [Giáo xứ Chính Tòa Phủ Cam – Tổng kết sinh hoạt mục vụ 2025 và triển khai đường hướng mục vụ năm 2026](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/giao-xu-chinh-toa-phu-cam-tong-ket-sinh-hoat-muc-vu-2025-va-trien-khai-duong-huong-muc-vu-nam-2026/) | Tổng Giáo phận Huế | [tgp-tong-ket-2025](nguon/tgp-tong-ket-2025.html) | HTML phản hồi gốc |
| 16 | [Chương trình Mục vụ mùa Vọng và Giáng sinh năm 2026 tại Giáo xứ Chính tòa Phủ Cam](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/chuong-trinh-muc-vu-mua-vong-va-giang-sinh-nam-2026-tai-giao-xu-chinh-toa-phu-cam/) | Tổng Giáo phận Huế | [tgp-vong-giang-sinh-2026](nguon/tgp-vong-giang-sinh-2026.html) | HTML phản hồi gốc |
| 17 | [Rinunce e nomine, 24.05.2025](https://press.vatican.va/content/salastampa/it/bollettino/pubblico/2025/05/24/0340/00598.html) | Phòng Báo chí Tòa Thánh | [vatican-ke-nhiem-2025](nguon/vatican-ke-nhiem-2025.html) | HTML phản hồi gốc |
| 18 | [General Instruction of the Roman Missal](https://www.vatican.va/roman_curia/congregations/ccdds/documents/rc_con_ccdds_doc_20030317_ordinamento-messale_en.html) | Tòa Thánh – Bộ Phụng tự và Kỷ luật Bí tích | [vatican-girm](nguon/vatican-girm.html) | HTML phản hồi gốc |
| 19 | [Catechism: Where is the Liturgy Celebrated? (1179–1186)](https://www.vatican.va/content/catechism/en/part_two/section_one/chapter_two/article_1/iv_where_is_the_liturgy_celebrated.html) | Tòa Thánh | [ccc-khong-gian](nguon/ccc-khong-gian.html) | HTML phản hồi gốc |
| 20 | [Catechism: The Eucharist – In Brief (1406–1419)](https://www.vatican.va/content/catechism/en/part_two/section_two/chapter_one/article_3/in_brief.html) | Tòa Thánh | [ccc-thanh-the](nguon/ccc-thanh-the.html) | HTML phản hồi gốc |
| 21 | [Catechism: Mary – Mother of Christ, Mother of the Church (963–975)](https://www.vatican.va/content/catechism/en/part_one/section_two/chapter_three/article_9/paragraph_6_mary_-_mother_of_christ,_mother_of_the_church.html) | Tòa Thánh | [ccc-duc-maria](nguon/ccc-duc-maria.html) | HTML phản hồi gốc |
| 22 | [Catechism: When is the Liturgy Celebrated? (1163–1178)](https://www.vatican.va/content/catechism/en/part_two/section_one/chapter_two/article_1/iii_when_is_the_liturgy_celebrated.html) | Tòa Thánh | [ccc-nam-phung-vu](nguon/ccc-nam-phung-vu.html) | HTML phản hồi gốc |
| 23 | [Sacrosanctum Concilium](https://www.vatican.va/archive/hist_councils/ii_vatican_council/documents/vat-ii_const_19631204_sacrosanctum-concilium_en.html) | Công đồng Vatican II – Tòa Thánh | [sacrosanctum-concilium](nguon/sacrosanctum-concilium.html) | HTML phản hồi gốc |
| 24 | [Code of Canon Law: Sacred places (1205–1243)](https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib4-cann1205-1243_en.html) | Tòa Thánh | [canon-noi-thanh](nguon/canon-noi-thanh.html) | HTML phản hồi gốc |
| 25 | [Code of Canon Law: Other acts of divine worship (1166–1190)](https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib4-cann1166-1190_en.html) | Tòa Thánh | [canon-ton-kinh](nguon/canon-ton-kinh.html) | HTML phản hồi gốc |
| 26 | [Lược sử Hội Dòng Mến Thánh Giá Huế – cập nhật số liệu 2024–2025](https://menthanhgiahue.org/luoc-su-hoi-dong-men-thanh-gia-hue-cap-nhat-so-lieu-12-5-2025/) | Hội Dòng Mến Thánh Giá Huế | [mtg-hue-lich-su](nguon/mtg-hue-lich-su.html) | HTML phản hồi gốc |
| 27 | [Thánh Lễ cầu cho các tín hữu đã qua đời tại Giáo xứ Chính Tòa Phủ Cam](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/thanh-le-cau-cho-cac-tin-huu-da-qua-doi-tai-giao-xu-chinh-toa-phu-cam/) | Tổng Giáo phận Huế | [tgp-tuong-niem-2022](nguon/tgp-tuong-niem-2022.html) | HTML phản hồi gốc |
| 28 | [Tổng giáo phận Huế: Thánh lễ truyền dầu và tri ân Đức Tổng Giám mục Giuse Nguyễn Chí Linh](https://www.ubdkcgvn.org.vn/vi/tin-tuc-hoat-dong/tong-giao-phan-hue-thanh-le-truyen-dau-va-tri-an-duc-tong-giam-muc-giuse-nguyen--o81E020E2.html) | Ủy ban Đoàn kết Công giáo Việt Nam | [ubdk-le-dau-2025](nguon/ubdk-le-dau-2025.html) | HTML phản hồi gốc |
| 29 | [Lễ kính hai Thánh Tông Đồ Phêrô và Phaolô – Bổn mạng Giáo xứ Chính Tòa Phủ Cam năm 2026](https://tonggiaophanhue.org/tin-tuc/tin-giao-phan/le-kinh-hai-thanh-tong-do-phero-va-phaolo-bon-mang-giao-xu-chinh-toa-phu-cam-nam-2026/) | Tổng Giáo phận Huế | [tgp-bon-mang-2026](nguon/tgp-bon-mang-2026.html) | HTML phản hồi gốc |
| 30 | [Ngô Viết, Thụ – dictionnaire des élèves architectes](https://agorha.inha.fr/ark:/54721/5c00227d-f199-4562-ac91-6d10bcdaa580) | Institut national d’histoire de l’art (INHA), Marie-Laure Crosnier Leconte | [inha-ngo-viet-thu](nguon/inha-ngo-viet-thu.html) | HTML phản hồi gốc |
| 31 | [Complex of Hué Monuments](https://whc.unesco.org/en/list/678/) | UNESCO World Heritage Centre | [unesco-hue](nguon/unesco-hue.index.txt) | Trích chỉ mục, không toàn văn |
| 32 | [Lược sử Tổng Giáo phận Huế](https://vntaiwan.catholic.org.tw/vnchurch/lshue.htm) | Tư liệu Giáo hội Công giáo Việt Nam – Vietnamese Missionaries in Taiwan | [vntaiwan-luoc-su-hue](nguon/vntaiwan-luoc-su-hue.html) | HTML phản hồi gốc |
| 33 | [Gospel according to Matthew, chapter 16](https://bible.usccb.org/bible/matthew/16) | United States Conference of Catholic Bishops (USCCB) | [usccb-mt16](nguon/usccb-mt16.html) | HTML phản hồi gốc |
| 34 | [Acts of the Apostles, chapter 9](https://bible.usccb.org/bible/acts/9) | United States Conference of Catholic Bishops (USCCB) | [usccb-cv9](nguon/usccb-cv9.html) | HTML phản hồi gốc |
| 35 | [Gospel according to Luke, chapter 2](https://bible.usccb.org/bible/luke/2) | United States Conference of Catholic Bishops (USCCB) | [usccb-lc2](nguon/usccb-lc2.html) | HTML phản hồi gốc |
| 36 | [Catechism: How is the Liturgy Celebrated? (1145–1162)](https://www.vatican.va/content/catechism/en/part_two/section_one/chapter_two/article_1/ii_how_is_the_liturgy_celebrated.html) | Tòa Thánh | [ccc-dau-chi](nguon/ccc-dau-chi.html) | HTML phản hồi gốc |
| 37 | [Compendium of the Catechism of the Catholic Church](https://www.vatican.va/archive/compendium_ccc/documents/archive_2005_compendium-ccc_en.html) | Tòa Thánh | [compendium-bi-tich](nguon/compendium-bi-tich.html) | HTML phản hồi gốc |
| 38 | [General Audience, 26 October 2011 – Pilgrims of Truth, Pilgrims of Peace](https://www.vatican.va/content/benedict-xvi/en/audiences/2011/documents/hf_ben-xvi_aud_20111026.html) | Bênêđictô XVI – Tòa Thánh | [benedict-bieu-tuong-tong-do](nguon/benedict-bieu-tuong-tong-do.html) | HTML phản hồi gốc |
| 39 | [June 13: The Immaculate Heart of the Blessed Virgin Mary](https://vaticanstate.va/en/component/content/article/june-13-the-immaculate-heart-of-the-blessed-virgin-mary.html?Itemid=216&catid=51) | Vatican City State | [vaticanstate-trai-tim-maria](nguon/vaticanstate-trai-tim-maria.html) | HTML phản hồi gốc |

## Quyền sử dụng và cập nhật

Quyền của bản nguồn thuộc chủ thể tương ứng; việc lưu phục vụ đối chiếu không cấp giấy phép tái xuất bản ảnh, toàn văn hoặc tài sản khác. Curated là tổng hợp diễn giải, dẫn đường tới nguồn. Trước xuất bản hoặc ingestion, rà quyền sử dụng phù hợp với mục đích và giữ attribution.

Khi thông tin vận hành thay đổi, thêm bản nguồn mới có ngày và đối chiếu với bản cũ; không sửa HTML cũ để trông như có hiệu lực hiện tại. Cảnh tour cần kiểm tra thực địa, duyệt nội dung và ánh xạ ID trước khi đưa vào hệ thống.

## Nguồn

- [3] [Nhà thờ Phủ Cam](https://www.tapchikientruc.com.vn/tac-gia-tac-pham/nha-tho-phu-cam.html) — Nguyễn Trần Đức Anh (Hà Thành) – Tạp chí Kiến Trúc; tra cứu 2026-12-09.

## Bổ sung dữ liệu người kể chuyện

Đã thêm 3 hồ sơ vai hư cấu và registry JSON có liên kết nguồn; xem [provenance biên tập](nguoi-ke-chuyen-provenance.json). Lần mở rộng này khai triển các nguồn đã lưu, không tuyên bố thu thêm nguồn sơ cấp hoặc phỏng vấn người thật. Manifest đã bao gồm bài chuyên sâu và hồ sơ vai mới.

Tổng sau mở rộng: 37 bài curated, 9 file Markdown tour (gồm kịch bản và hồ sơ vai); số nguồn giữ nguyên 39.
