# Nguồn thô — Cố đô Huế

Thu thập và đối chiếu ngày **07/12/2026**. Bổ sung [hồ sơ Quần thể di tích Cố đô Huế](../../curated/vi/hue/dia-diem/co-do-hue/tong-quan.md) theo cách chia chủ đề của bộ Lăng Tự Đức và cách lưu nguồn của bộ An Định/Hòa Khiêm: lịch sử, kiến trúc, cổ vật, bảo tồn, người phát biểu và tư vấn. Đợt cũ không chỉnh tour-context; đợt 12/12/2026 bổ sung riêng bản thảo mười cổ vật. Không chép lại các hồ sơ từng địa điểm đã có.

## Thành phần và cách tra cứu

- **63 nguồn:** **51 HTML tải nguyên phản hồi, 4 PDF (78, 8, 7 và 7 trang), 7 bản văn bản có ghi phương pháp và 1 bản chép do người dùng cung cấp**. Ngoài ra giữ năm phản hồi gzip tương ứng với HTML đã giải nén và ba ảnh tham chiếu gắn bài; chúng không tính thành nguồn bài độc lập.
- **50 bài curated**, trong đó 42 bài cổ vật; bảng 34 mục nhận định/tác giả của 22 người; 15 câu hỏi tư vấn chung, sáu câu riêng về bảo tàng và tư vấn theo từng chuyên đề mới, cùng gợi ý tham quan theo sở thích. Lời tư vấn biên soạn được phân biệt với lời chuyên gia do báo dẫn và nội dung do tác giả nghiên cứu viết; người quản lý và bên hiến tặng không tự được coi là chuyên gia giám định.
- [sources.json](sources.json): URL, tiêu đề, tác giả/cơ quan, ngày xuất bản và độ chính xác, ngày tải, thời điểm tải UTC nếu có, loại bản lưu, trạng thái HTTP nếu trực tiếp tải, kích thước, SHA-256 và giới hạn. `curated_documents` ánh xạ số dẫn của từng bài sang ID nguồn.
- Đường dẫn nguồn trong manifest tính từ thư mục này; đường dẫn curated tính từ gốc repository. `null`/`unknown` là chưa xác minh, không suy từ ngày giao diện hoặc chuỗi số trong URL. Ngày sự kiện và năm quyết định được tách khỏi ngày đăng web.

**Lưu ý bản UNESCO:** máy khách HTTP cục bộ nhận 403 ở trang mô tả quần thể và quyết định 1993, nhưng công cụ đọc web trả nội dung đọc được. Hai tệp `.txt` chỉ chép các đoạn cần đối chiếu từ kết quả đọc ấy, có tiêu đề, URL, ngày và phương pháp ngay trong tệp; **không phải HTML gốc, không phải toàn bộ trang**. Không lưu trang lỗi làm tài liệu hoặc gán giả trạng thái 200/thời điểm tải chính xác cho chúng. PDF UNESCO và trang Nhã nhạc tải được nguyên bản như ghi trong manifest.

**Đợt bổ sung bảo tàng:** thêm chín nguồn số 21–29 và bảy bài curated (sáu chuyên đề cùng trang tra cứu có sáu câu tư vấn). Hai bài Lao Động và bản đăng lại về cổ vật Chăm trả HTTP 200 nhưng chỉ là trang cookie/reload hoặc khung ứng dụng JavaScript, không có bài. Đã loại các phản hồi ấy khỏi bộ nguồn, thay bằng ba bản trích văn bản từ kết quả đọc web, ghi rõ phương pháp và phần thiếu; không gán thành tải HTML thành công. Sáu nguồn còn lại giữ HTML phản hồi, có thêm một bản vận chuyển gzip.

**Đợt đào sâu mũ áo–ấn triện–ngự dụng:** thêm mười nguồn số 30–39, gồm chín nguồn trên website Bảo tàng Lịch sử quốc gia (tám bài HTML và một PDF *Thông báo Khoa học* 2016, tr. 60–67) cùng một bài Báo Thừa Thiên Huế để đối chiếu bản gốc/phục chế và lời người nghiên cứu. Toàn bộ mười nguồn tải được nguyên bản, không thêm trích văn bản thay thế. Bài Lan Phương ghi “Tổng hợp”; bài có tác giả nghiên cứu và PDF không bị gọi chung là phỏng vấn chuyên gia. Các sách/đề tài trong thư mục chưa được coi là đã đọc toàn văn. Byline bài Đồng Văn khác trường tài khoản CMS `nnmquan` trong JSON-LD; dùng tên ký dưới thân bài và ghi khác biệt ở manifest.

**Đợt đối chiếu minh văn–mã:** thêm sáu nguồn số 40–45 (bốn HTML, hai PDF nghiên cứu), ba ảnh gắn nguồn và bảng tra từng trường hợp. Tìm được **BTH06/ĐD05** cho áo tế Giao theo Vũ Huyền Trang, đối chiếu dạng **BTH 06-Đd 05** ở VUSTA; chưa có sổ gốc xác nhận dạng hiện hành. Giữ riêng ký hiệu **N.27** của ấn Dực Tông, không tự chuyển hệ số. Ghi rõ chỗ chưa thấy mã, cách đọc **cung thiên/cung tả**, chênh số đo áo và hai mô tả ống nhổ/phiến ngọc chưa nối chắc. Ba ảnh đã xem không cho mã hoặc đủ chữ để phiên đọc độc lập; không thay bản dập. Cùng tác giả/đăng lại không thành chứng thực độc lập.

## Danh mục nguồn

Số trong cột đầu là số dẫn dùng thống nhất trong 50 bài; ID ổn định và URL gốc nằm trong manifest.

| Số và bản lưu | Tác giả/cơ quan; ngày đăng nếu xác minh | Nội dung và giới hạn chính |
| --- | --- | --- |
| [1 — Quần thể UNESCO](nguon/unesco-quan-the.txt) | UNESCO World Heritage Centre; chưa rõ ngày đăng | Trích văn bản OUV, tiêu chí (iv), diện tích; không coi phần quản lý lịch sử là báo cáo cập nhật 2026. |
| [2 — Báo cáo chu kỳ 3](nguon/unesco-bao-cao-chu-ky.pdf) | Báo cáo quốc gia trên UNESCO; danh mục UNESCO xếp 2023 | 78 trang; dùng mục 1.3/PDF tr. 1 về thành phần và diện tích. Không dùng các ô “?”/tọa độ 0/0 để định vị. Chưa kiểm chứng mọi câu trả lời trong toàn bộ báo cáo. |
| [3 — Giới thiệu quần thể](nguon/dsvh-gioi-thieu.html) | Cục Di sản; chưa rõ ngày đăng | Nêu ngày 11/12/1993; ghi iii và iv khác quyết định UNESCO chỉ iv; giữ khác biệt. |
| [4 — Di tích quốc gia đặc biệt](nguon/dsvh-quoc-gia-dac-biet.html) | Cảnh Toàn/Cục Di sản; chưa rõ ngày đăng | Công năng kiến trúc và dẫn Quyết định 1272/QĐ-TTg ngày 12/8/2009; danh sách không thay ranh giới UNESCO. |
| [5 — Nhiệm vụ quy hoạch](nguon/chinh-phu-quy-hoach-2022.html) | Chí Kiên/Cổng TTĐT Chính phủ; 11/1/2022 | Dẫn Quyết định 42/QĐ-TTg; nhiệm vụ lập quy hoạch, không phải nghiệm thu hoặc quy hoạch cuối cùng. |
| [6 — Bảo tồn và phát huy](nguon/bo-vhttdl-bao-ton-2024.html) | Bộ VHTTDL, theo SGGP; 10/9/2024 | Dẫn Nguyễn Phước Hải Trung, Nguyễn Thanh Bình; chưa xác minh phóng viên gốc SGGP. |
| [7 — Gần 200 công trình](nguon/chinh-phu-bao-ton-2025.html) | Nhật Anh/Báo Chính phủ; 22/5/2025 | Gần 200 công trình/hạng mục, trên 2.000 tỉ theo thời điểm; không tính tăng giảm trực tiếp từ số “hơn 200” của bài 2024. |
| [8 — Sự hồi sinh](nguon/chinh-phu-hoi-sinh-2018.html) | Thế Phong/Báo Chính phủ; 11/9/2018 | Dẫn Phan Thanh Hải, thuật lại lời M’Bow 1981; các số thiệt hại và trùng tu không phải kiểm kê mới. |
| [9 — Nhã nhạc](nguon/unesco-nha-nhac.html) | UNESCO ICH; chưa rõ ngày đăng web | Phân biệt tuyên dương 2003, Danh sách đại diện 2008; không đồng nhất mọi ca nhạc Huế với Nhã nhạc. |
| [10 — Bản đúc nổi Cửu đỉnh](nguon/dsvh-cuu-dinh-2024.html) | Phòng Quản lý bảo tàng và Di sản tư liệu/Cục Di sản; chưa rõ ngày đăng | Sự kiện 8/5/2024; 162 hình ảnh/chữ Hán; **danh mục khu vực châu Á – Thái Bình Dương**. |
| [11 — Cửu vị thần công](nguon/trung-tam-cuu-vi-than-cong.html) | Bảo tàng Cổ vật Cung đình Huế/Trung tâm Bảo tồn; 27/2/2023 | Tứ thời/ngũ hành, vị trí, mốc 1803/1816/1917/2012; thông số khái quát, không bảng đo từng khẩu. |
| [12 — Báu vật cung đình](nguon/tien-phong-bau-vat-2015.html) | Tiền Phong, ghi theo Dân Trí; 8/12/2015 | Dẫn Huỳnh Thị Anh Vân; bản đăng lại chưa xác minh phóng viên gốc; số lượng và tình trạng đề cử thuộc 2015. |
| [13 — Bảo quản đặc biệt](nguon/dantri-bao-quan-2024.html) | Vi Thảo/Dân trí; 6/10/2024 | Ngô Văn Minh nói về áo tế Giao; tám nhóm/33 món là thời điểm 2024, không tổng mới nhất. |
| [14 — Ngai Duy Tân](nguon/tuoi-tre-ngai-duy-tan-2025.html) | Nhật Linh/Tuổi Trẻ; 28/1/2025 | Nguyễn Văn Tưởng, Vũ Kim Lộc, Ngô Văn Minh; mã, chất liệu, kích thước, ảnh đối chiếu; chưa lưu sổ kiểm kê/quyết định công nhận gốc. |
| [15 — Ngai bị xâm hại](nguon/bo-vhttdl-ngai-bi-hai-2025.html) | Thế Trung/Bộ VHTTDL; 25/5/2025 | Thuật báo cáo Trung tâm về sự cố và bản bày thay; phải đọc tiếp tin 2026. |
| [16 — Phục chế ngai](nguon/bo-vhttdl-phuc-che-ngai-2026.html) | Bộ VHTTDL, theo TTXVN; 4/6/2026 | Công bố hoàn thành, 14 mảnh, nguyên tắc giữ yếu tố gốc; chưa rõ tác giả gốc TTXVN. |
| [17 — Ngai trở lại](nguon/dantri-ngai-tro-lai-2026.html) | Vi Thảo/Dân trí; 4/6/2026 | Xác nhận đưa bảo vật sau phục chế lại điện Thái Hòa sáng 4/6; không thay kiểm tra thực địa ngày thu thập. |
| [18 — Bách khoa bằng đồng](nguon/bao-tang-bach-khoa-dong-2011.html) | Ngô An/Thanh Niên, Bảo tàng Lịch sử quốc gia đăng lại 2/12/2011 | Tống Trung Tín, Phan Thuận An, Phan Thanh Hải; diễn giải kỹ thuật và hình tượng, không giám định mới hoặc kết luận chủ quyền của UNESCO. |
| [19 — Mười cổ vật định danh số](nguon/dantri-dinh-danh-so-2024.html) | Vi Thảo/Dân trí; 20/5/2024 | 10 món thí điểm/7 món Long An/kế hoạch 100; đôi hia ở Kiến Trung theo chú thích; không tự tái đếm khi thiếu mã. |
| [20 — Quyết định ghi danh](nguon/unesco-quyet-dinh-1993.txt) | UNESCO; quyết định năm 1993, chưa rõ ngày đăng web | Trích quyết định 17 COM XI, C(iv), điều kiện hiệu lực và thư 9/12; không phải toàn bộ HTML. |
| [21 — Báu vật tại bảo tàng](nguon/vtc-bau-vat-2023.html) | Hoài Cổ/VTC News; 31/12/2023 | Long sàng, trấn phong bạc, Meudon, chuông; không có người phát biểu nêu tên. Không dùng các mốc ngai/Đồng Khánh có vấn đề trong chú thích khác. |
| [22 — Sưu tập cung đình](nguon/vnexpress-co-vat-2022.html) | Võ Thạnh/VnExpress; 21/11/2022 | Trấn phong Ưng Chuẩn, điểu thương Gia Long, nội thất, đồ nghi lễ. Không dùng câu gán quyết định 1927 cho Khải Định; không coi mọi trang phục là bản gốc. |
| [23 — Gian nan hồi hương](nguon/vietnamnet-hoi-huong-2021.html) | Quang Thành – Thanh Hải – Hương Lài/VietNamNet; 9/5/2021 | Án thư, bộ dụng cụ đựng phi tiêu; dẫn Nguyễn Văn Mễ, Huỳnh Thị Anh Vân, Phan Thanh Hải. Chưa có hồ sơ tòa và biên bản bàn giao. |
| [24 — Tiếp nhận mũ và áo](nguon/chinh-phu-mu-ao-2022.html) | Lưu Hương/Báo Chính phủ; 17/4/2022 | Nguyễn Văn Phương, Đinh Chí Hiếu; lễ tiếp nhận và trưng bày 2022. Chi phí đưa hai món về không phải giá riêng mũ/áo. |
| [25 — Mũ quan và đặc ân](nguon/lao-dong-mu-quan-2022.txt) | Tường Minh/Lao Động; 16/4/2022 | Trần Đức Anh Sơn, Vũ Kim Lộc; nhận định độ nguyên vẹn và giao long. Trích văn bản; không chứng minh chủ nhân là Bùi Bằng Đoàn. |
| [26 — Hai cổ vật vào bảo tàng](nguon/vnexpress-mu-ao-2022.html) | Võ Thạnh/VnExpress; 17/4/2022 | Mô tả áo sờn, rách, bạc màu và màu vải còn dè dặt; dẫn Hoàng Việt Trung về giá áo. Giữ khác biệt với mô tả áo của nguồn 25. |
| [27 — Sưu tập Chăm mở lại](nguon/du-lich-co-vat-cham-2016.txt) | Cổng thông tin du lịch, nguồn Báo Nhân dân; 24/11/2016 | Trần Kỳ Phương; gần 30/86 món theo thời điểm. Bản trích từ trang đăng lại, chưa rõ phóng viên gốc; thiếu mã từng hiện vật. |
| [28 — Sứ phương Tây](nguon/bao-tang-su-phuong-tay-2010.html) | Quốc Việt/TTXVN–Vietnam+, bảo tàng quốc gia đăng lại 19/5/2010 | Bình kiểu Meudon, quà tặng và đồ thương mại; hơn 60 món thuộc tin 2010, không tổng hiện tại. Không có chuyên gia phát biểu nêu tên. |
| [29 — Hướng hồi hương](nguon/lao-dong-hoi-huong-2022.txt) | Tường Minh/Lao Động; 17/4/2022 | Phan Thanh Hải, Trần Đức Anh Sơn; kiến nghị, kinh nghiệm quốc tế, không phải văn bản thuế/pháp lý. Bản trích; cụm “ngày mai 17.4” không khớp ngày đăng. |
| [30 — Trang phục cung đình](nguon/bao-tang-trang-phuc-2015.html) | Trần Đức Anh Sơn/BTLSQG; 3/7/2015 | Điển chế, phụ kiện, áo thường triều Khải Định có hồng/cúc tại Huế. Chức danh tác giả ở viện Đà Nẵng; không dùng ảnh bị phản ánh nhầm người, không tự chốt tên mũ bình thiên. |
| [31 — Rồng trên trang phục](nguon/bao-tang-rong-trang-phuc-2015.html) | Trần Đức Anh Sơn/BTLSQG; 5/8/2015 | Công năng áo, mũ và hia; không dùng số móng/rồng thành phép giám định hoặc nhập mọi ảnh vào danh mục Huế. |
| [32 — Ấn triện đồng](nguon/bao-tang-an-dong-2015.html) | Lan Phương, tổng hợp/BTLSQG; 14/10/2015 | Ấn, quan phòng, đồ ký, kiềm ký, dấu kiềm; ví dụ hiện vật BTLSQG. Mốc 1869 không áp cho mọi ấn đồng, không xác quyết địa giới từ chú thích Thất Khê. |
| [33 — Kim bảo Tự Đức](nguon/bao-tang-kim-bao-tu-duc-2020.html) | Nguyễn Đình Chiến/BTLSQG; 21/5/2020 | Vàng Tự Đức thần hàn, Dực Tông N.27, Chính Mông bạc; không tự giải quyết Tân Tỵ/1879, không quy đổi đơn vị cân khi chưa có chuẩn. |
| [34 — Ngọc tỷ](nguon/bao-tang-ngoc-ty-2015.html) | Nguyễn Đình Chiến/BTLSQG; 9/10/2015 | Hai ngọc tỷ Tự Đức thần hàn/thần khuê; không đồng nhất với vàng cùng tên hoặc ấn ngà Hòa Khiêm. Đánh dấu lỗi niên đại/địa danh/thông số ở phần không dùng. |
| [35 — Văn phòng tứ bảo](nguon/bao-tang-van-phong-tu-bao-2016.pdf) | Nguyễn Đình Chiến – Đinh Ngọc Triển/BTLSQG; *Thông báo Khoa học* 2016 | **8 trang, in tr. 60–67**, 12 mục loại đồ, không phải 12 món. Mô tả vật liệu, số đo, minh văn; kết luận đa số chưa rõ chủ nhân. Sưu tập BTLSQG, không phải Huế. |
| [36 — Nghiên ngọc Thiệu Trị](nguon/bao-tang-nghien-ngoc-2017.html) | Nguyễn Đình Chiến, ảnh Quế Hương/BTLSQG; 13/8/2017 | Bốn nghiên theo thứ tự mô tả, không mã kiểm kê; phân mực nho/son, 1841/1846/1847. Không dùng lỗi năm mất, phép đếm thơ hoặc câu “duy nhất” làm dữ kiện chuẩn. |
| [37 — Đồ trà](nguon/bao-tang-do-tra-2016.html) | Bài, ảnh Trần Đức Anh Sơn – Trần Đình Sơn/BTLSQG; 26/6/2016 | Tống–tốt–dầm–bàn, mùa dùng, hiệu đề, nhóm đồ trà châu Âu tại Huế. Mô hình bộ thiếu/đủ dầm trong cùng bài chưa nhất quán; không dùng địa điểm lò Spode chưa kiểm chứng. |
| [38 — Đồ ăn trầu](nguon/bao-tang-an-trau-2016.html) | Nguyễn Đình Chiến – Đinh Ngọc Triển/BTLSQG; 20/6/2016 | Cơi, hộp, khay, ống nhổ; minh văn Nguyễn Tận/Ty Vũ khố/1824 theo tác giả. Sưu tập BTLSQG, dấu hỏi chủ nhân không thành kết luận; chữ “bảo vật” không thay quyết định pháp lý. |
| [39 — Hoàng bào](nguon/hue-hoang-bao-2020.html) | Đồng Văn/Báo Thừa Thiên Huế, nay Huế Ngày Nay; 19/1/2020 | Báo dẫn Huỳnh Thị Anh Vân, Trần Đức Anh Sơn, Trần Quang Đức; năm mẫu phục chế, sưu tập tư nhân mượn bày và kế hoạch triển lãm, không hiện trạng hôm nay. |
| [40 — Tượng nhân Ngự xưởng](nguon/bao-tang-tuong-nhan-2016.html) | Nguyễn Đình Chiến/BTLSQG; 21/1/2016 | Mục 1.1/1.3: minh văn Nguyễn Tận/Nguyễn Văn Tận, đỉnh trầm và ống nhổ; chưa đủ mã để gộp với mô tả khác. Không chuyển 10 lạng sang chiếc chỉ có số đo ở nguồn 38. |
| [41 — Áo long cổn](nguon/vhnt-ao-long-con-2019.html) | Vũ Huyền Trang/Văn hóa Nghệ thuật số 421, tháng 7/2019; web 16/7/2019 | Mã BTH06/ĐD05 và dài cổ–gấu 118,5 cm, khác số 117 cm ở nguồn 13; bài nghiên cứu không thay sổ kiểm kê. |
| [42 — Tế Giao và áo tế](nguon/vusta-ao-te-2006.html) | VUSTA; 28/3/2006; dẫn Cổ vật tinh hoa số 12, tháng 5/2005, chưa rõ tác giả cá nhân | Dạng BTH 06-Đd 05; giữ chính tả nguồn, chưa có bằng chứng đổi mã. Không dùng niên biểu có lỗi trong phần lịch sử. |
| [43 — Quản lý kho](nguon/bao-tang-quan-ly-kho-2023.pdf) | Nguyễn Đình Chiến/BTLSQG; chưa xác minh ngày xuất bản | **7 trang, in tr. 86–92**; tr. 88–89 phân biệt số kiểm kê/phân loại/cũ. Không cấp mã cổ vật; năm ở URL không thay ngày đăng. |
| [44 — Cổ ngọc Thiệu Trị](nguon/bao-tang-co-ngoc-2011.html) | Mai Châm tổng hợp, ghi Nguyễn Đình Chiến/Di sản văn hóa số 36-2011; web BTLSQG 26/9/2011 | Bản web, chưa đọc tạp chí số 36 gốc; “cung thiên” khác “cung tả” ở nguồn 36; hiệu đề bộ trà ngọc. Không coi là giám định độc lập. |
| [45 — Cổ ngọc Lê–Nguyễn](nguon/dsvh-co-ngoc-2015.pdf) | Nguyễn Đình Chiến/Di sản văn hóa số 1 (50), **2015**, Cục Di sản lưu PDF | **7 trang, in tr. 57–63**; bốn nghiên và đồ ngự dụng. Ngày duyệt không phải ngày xuất bản; không nhập phiến Ngự diên văn bảo khác màu/đồ án hoặc kế thừa lỗi Minh Mệnh 6 (1835). |

## Cổ vật, tư vấn và lời người được dẫn

Các bài cổ vật gồm [phân loại](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/tong-quan-va-phan-loai.md), [Cửu đỉnh](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/cuu-dinh.md), [thần công](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/cuu-vi-than-cong.md), [hai ngai](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/ngai-thai-hoa-va-ngai-duy-tan.md), [áo tế Giao](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/ao-te-giao.md), [vạc–chuông–bia](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/vac-dong-chuong-va-bia.md) và [đồ ngự dụng/sứ/pháp lam](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/do-ngu-dung-su-va-phap-lam.md).

Phần bổ sung tập trung tại [hồ sơ bảo tàng](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/bao-tang-co-vat-cung-dinh-hue.md), dẫn tới sáu chuyên đề mới: long sàng/trấn phong, sứ phương Tây, mũ–áo hồi hương, án thư/phi tiêu, sưu tập Chăm và vũ khí/nhạc khí. Có sáu câu tư vấn riêng và ghi rõ chỗ chỉ là chú thích báo ảnh, không tạo người phát biểu khi nguồn không có.

Đợt nghiên cứu chuyên sâu thêm [mũ áo: điển chế và nhận diện](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/mu-ao-dien-che-va-nhan-dien.md), [ấn triện, kim bảo và ngọc tỷ](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/an-trien-kim-bao-va-ngoc-ty.md), [văn phòng tứ bảo và nghiên ngọc](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/van-phong-tu-bao-va-nghien-ngoc.md), [đồ trà và đồ ăn trầu](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/do-tra-va-do-an-trau-cung-dinh.md). Có số đo và minh văn theo tác giả, trang in/PDF, công năng, tư vấn đọc hiện vật và điểm chưa rõ; phân biệt hiện vật Huế với sưu tập cung Nguyễn tại Bảo tàng Lịch sử quốc gia.

[Bảng đối chiếu minh văn và mã](../../curated/vi/hue/dia-diem/co-do-hue/co-vat/minh-van-va-ma-kiem-ke.md) tách sáu ấn và bốn nghiên, lập dòng riêng cho đồ thư phòng có dấu hiệu phân biệt, giữ cấp nhóm khi nguồn không đủ nhận diện cá thể. Mỗi dòng dẫn nguồn/vị trí, ghi mã tìm được hoặc chưa thấy, không dựng chữ Hán từ âm đọc. Các chuyên đề liên quan đã bổ sung kết quả và liên kết đến bảng này.

[Bảng người phát biểu](../../curated/vi/hue/dia-diem/co-do-hue/tu-lieu/nhan-dinh-chuyen-gia.md) ghi diễn ý, chức danh theo thời điểm, báo/tác giả/ngày, vị trí đoạn và giới hạn. Không đặt lời “đại diện bảo tàng” không nêu tên vào miệng một giám đốc; không coi tác giả báo là người phát biểu. [15 câu tư vấn](../../curated/vi/hue/dia-diem/co-do-hue/tham-quan/hoi-dap-tu-van.md) và [gợi ý theo chủ đề](../../curated/vi/hue/dia-diem/co-do-hue/tham-quan/goi-y-theo-chu-de.md) là biên soạn, không phải phỏng vấn hoặc tuyến chính thức.

## Kiểm tra bộ dữ liệu

Đã đối chiếu kích thước và SHA-256 của 45 bản nguồn, ba ảnh và năm tệp gzip; nội dung giải nén khớp HTML tương ứng, bốn PDF đọc được đủ 78, 8, 7 và 7 trang. Cả 45 nguồn đều được sử dụng trong 172 ánh xạ trích dẫn của 27 bài; số dẫn khớp URL/ID và không có nguồn dẫn thiếu định nghĩa hoặc định nghĩa thừa. Đã kiểm tra 107 liên kết nội bộ trong curated (liên kết ở README nguồn được kiểm riêng), giữ đủ 15 câu hỏi tư vấn chung và sáu câu riêng về bảo tàng; bảng nhận định/tác giả có 34 mục/22 người. Nguồn mới được kiểm tra nội dung tác giả và các đoạn hiện vật, không chỉ trạng thái HTTP/tiêu đề. Đây là kiểm tra tính toàn vẹn và cấu trúc, không thay cho thẩm định độc lập mọi khẳng định lịch sử hoặc xác nhận hiện trạng tại di tích.

## Giới hạn và quyền sử dụng

1. Bộ này chưa có kiểm kê hiện tại, vị trí/mã của mọi hiện vật hoặc xác nhận trực tiếp tại điểm đến. Không dùng ảnh/bài cũ để hứa gặp hiện vật trong ngày tham quan.
2. Chưa lưu toàn văn các quyết định bảo vật, quyết định xếp hạng quốc gia và quy hoạch cuối cùng. Khi nguồn là tin tường thuật văn bản thì giữ đúng cấp chứng cứ ấy.
3. Không có bảng giá vé, giờ mở, lịch biểu diễn và khảo sát tiếp cận hiện hành. Gợi ý tham quan không thay thông báo đơn vị quản lý.
4. Danh sách di tích quốc gia, phạm vi nghiên cứu quy hoạch và ranh giới UNESCO không được trộn. Quần thể, Nhã nhạc, tư liệu khu vực và bảo vật quốc gia là các đối tượng/danh hiệu khác nhau.
5. Lưu ba ảnh rời trong đợt minh văn, metadata ở `reference_images`; đã xem nhưng không đọc được mã hoặc toàn dòng chữ đủ chắc, không có nhận định giám định hình ảnh độc lập. HTML còn có liên kết ảnh/CSS bên ngoài, không phải website ngoại tuyến đầy đủ; ảnh trong bài không tự xác nhận ngày chụp.
6. Chưa xác minh quyền tái sử dụng công khai toàn bộ bài báo và hình ảnh. Bản nguồn phục vụ đối chiếu nội bộ; curated diễn đạt lại và dẫn nguồn, không chép toàn văn bài báo. Phải kiểm tra quyền trước khi publish hoặc đưa vào sản phẩm.
7. Đăng trong mục Nghiên cứu trên tên miền bảo tàng không tự chứng minh bài là kiểm kê gốc hoặc mọi chi tiết đều đúng. Tên mũ bình thiên, niên đại một ấn gắn Chính Mông, phép đếm thơ và mô hình bộ trà đã được ghi riêng chỗ chưa thống nhất; bản nguồn giữ nguyên, không âm thầm sửa.

Toàn bộ thay đổi hiện là **tệp làm việc cục bộ, chưa commit, push, upload, ingestion hoặc publish**. Thêm tệp không tự đưa tri thức vào chatbot.


## Đợt 12/12/2026 — mười cổ vật và người kể chuyện

Bổ sung 16 nguồn số 46–61 và 12 bài curated, nối với nguồn 19 và các nghiên cứu có sẵn. Xem [nguồn và đối chiếu](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/muoi-co-vat-nguon-va-doi-chieu.md>), [bảng10 hiện vật](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/doi-chieu-10-co-vat.json>), [nhãn công khai](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/nhan-cong-khai-museehue.json>), [20 phát biểu](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/so-phat-bieu-10-co-vat.json>), [bản thảo tour](<../../curated/vi/hue/Ẩm thực/tour-context/vi/bao-tang-co-vat-cung-dinh-hue/overview.md>). Có 4 vai kể hư cấu,10 lời dẫn và 30 tình huống; ba khóa chưa xác định, hai khóa cây chưa gộp, nhãn ngai còn xung đột. [Kiểm tra](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/verification-10-co-vat.json>).

## Đối chiếu hash và xuống dòng ngày 12/12/2026

Tám bản nguồn cũ trong working tree có xuống dòng CRLF, trong khi hash đã ghi khớp chính xác khi quy về LF. Không sửa file nguồn: manifest giữ hash/dung lượng LF cũ ở `archival_lf_record`, đồng thời ghi `bytes`/`sha256` cho đúng bytes working tree hiện tại và giải thích trong `byte_representation_note`. Không phải thay đổi nội dung văn bản hoặc tải lại nguồn.


## Bổ sung bảng đồ dùng ẩm thực

Nguồn 62 giữ bản chép chín hàng do người dùng cung cấp; nguồn 63 là nghiên cứu bối cảnh yến tiệc, không xác nhận từng vật. Thêm 11 bài curated,9 lời dẫn và 27 đối thoại, đưa registry lên 4 vai/57 tình huống. Tất cả file mới ở thư mục Ẩm thực. [Nguồn và đối chiếu](<../../curated/vi/hue/Ẩm thực/raw/co-do-hue/am-thuc-nguon-va-doi-chieu.md>).
