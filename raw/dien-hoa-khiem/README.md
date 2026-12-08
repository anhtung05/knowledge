# Nguồn thô — Điện Hòa Khiêm

Thu thập và đối chiếu ngày **07/12/2026**, giờ Việt Nam. Bổ sung nguồn cho [bộ Điện Hòa Khiêm hiện có](../../curated/vi/hue/dia-diem/dien-hoa-khiem/tong-quan/gioi-thieu.md), không tạo bộ bài trùng lặp. Cách lưu theo hồ sơ Cung An Định: bản gốc, manifest nguồn, ảnh tham chiếu và giới hạn chứng cứ; nội dung curated tiếp tục chia chủ đề như bộ Lăng Tự Đức.

## Thành phần và cách tra cứu

- `nguon/`: **28 tài liệu**, gồm **23 HTML và 5 PDF**; thêm một bản phản hồi `.html.gz` của Báo Chính phủ. Giữ nguyên 15 nguồn đợt đầu (13 URL bộ cũ dẫn và hai bài tiến độ), bổ sung **13 nguồn** về cổ vật, trò chơi cung đình, bảo tồn và người phát biểu.
- `anh-tham-chieu/`: **3 JPG**, đã mở và quan sát, lưu nguyên byte tải về; không cắt, làm nét, bỏ watermark hoặc dựng lại.
- [sources.json](sources.json): URL gốc/đích, tiêu đề, tác giả/cơ quan, ngày xuất bản, ngày và thời điểm tải, loại nội dung, kích thước, SHA-256, giới hạn sử dụng, xuất xứ ảnh. `curated_documents` ánh xạ số trích dẫn của từng bài trong **23 bài** sang ID nguồn: 18 bài có sẵn và năm bài mở rộng cùng bộ.
- Đường dẫn tệp nguồn/ảnh trong manifest tính từ thư mục này; đường dẫn bài curated tính từ gốc repository. Ngày chỉ biết năm hoặc tháng được giữ đúng độ chính xác; `published_date: null` nghĩa là chưa xác minh, không điền ngày suy đoán.

Đây là tài liệu thô để đối chiếu nội bộ, **chưa upload, ingestion hoặc publish**. HTML lưu nội dung phản hồi máy chủ, có thể chứa liên kết ảnh/CSS bên ngoài; không phải gói website ngoại tuyến đầy đủ. Ba ảnh cần đối chiếu được lưu riêng. Không sửa bản nguồn để giải quyết các điểm khác nhau giữa tài liệu.

## Danh mục nguồn

| ID và bản lưu | Tác giả/cơ quan; mốc xuất bản | Giá trị và giới hạn chính |
| --- | --- | --- |
| [hdnd-nghi-quyet-98-2021](nguon/hdnd-nghi-quyet-98-2021.pdf) | HĐND tỉnh Thừa Thiên Huế; 14/10/2021 | Nghị quyết 98/NQ-HĐND, 3 trang; phạm vi đầu tư Hòa Khiêm. Vốn 99.823 triệu đồng thuộc toàn dự án; không phải kết quả thi công. |
| [bao-chinh-phu-giu-yeu-to-goc-2024](nguon/bao-chinh-phu-giu-yeu-to-goc-2024.html) | NA/Báo Điện tử Chính phủ; 17/12/2024 | Triển khai tháng 4/2024, giữ yếu tố gốc. Giữ ngày trong bài, không suy từ URL. Có [phản hồi gzip](nguon/bao-chinh-phu-giu-yeu-to-goc-2024.html.gz) và HTML giải nén tương ứng. |
| [dantri-tien-do-2026-08](nguon/dantri-tien-do-2026-08.html) | Vi Thảo/Dân trí; 13/08/2026 | Riêng điện khoảng 90%, khung và mái xong; nền, sàn, chi tiết còn làm. Mục tiêu cuối năm không phải xác nhận hoàn thành. |
| [thanh-nien-co-vat-2013](nguon/thanh-nien-co-vat-2013.html) | Bùi Ngọc Long/Thanh Niên; 09/11/2013 | Mã, kích thước, minh văn hai lư nghê và bốn ché; một ché vỡ bỏ lại. Ảnh ghi công bảo tàng; không xác nhận tình trạng ngày nay. |
| [vnexpress-mat-trom-2013](nguon/vnexpress-mat-trom-2013.html) | An Bình/VnExpress; 08/11/2013 | Năm món bị mang đi; vụ lấy hiện vật phục chế trước đó là sự kiện khác. |
| [kham-pha-hue-tranh-guong-2003](nguon/kham-pha-hue-tranh-guong-2003.html) | TS. Phan Thanh Hải; Khám Phá Huế ghi nguồn Trung tâm Bảo tồn; cuối bài ghi “Huế, 2003” | 16 tranh ở Hòa Khiêm, 24 ở hai điện; chưa xác minh ngày đăng web. Bảng thiếu nhãn nhóm sáu mục giữa; không tự bổ sung tên nhóm. |
| [bao-tang-tho-tren-di-tich-2012](nguon/bao-tang-tho-tren-di-tich-2012.html) | CTV Ngô Minh Thuyên/VOV online; Bảo tàng Lịch sử quốc gia đăng lại 10/10/2012 | Nông Lạc của Thiệu Trị tại Hòa Khiêm; từ “chạm khắc” khác mô tả tranh gương, chưa kết luận kỹ thuật hiện vật. |
| [luu-tru-quoc-gia-khiem-lang-2022](nguon/luu-tru-quoc-gia-khiem-lang-2022.html) | Đoàn Thị Thu Thủy/Trung tâm Lưu trữ quốc gia I; 02/01/2022 | Bài dẫn tài liệu lưu trữ về Khiêm Cung 1864–1867 và chuyển công năng; không phải toàn bộ Châu bản gốc. |
| [lao-dong-tranh-guong-2023](nguon/lao-dong-tranh-guong-2023.html) | Tường Minh/Lao Động; 28/02/2023 | Dẫn cùng chuyên gia, nhắc 24 tranh ở hai điện; không công bố kiểm kê mới. Ảnh không định danh từng tranh Hòa Khiêm. |
| [khoa-hoc-hue-mang-xoi-2024](nguon/khoa-hoc-hue-mang-xoi-2024.pdf) | Nguyễn Khoa Thanh Vân; tạp chí Trường Đại học Khoa học, ĐH Huế, tập 25, số 1D, 2024 | 16 trang, tr. in 59–74; bảng 2 tr. 64/PDF 6 có phân gian, vật liệu. Ngày duyệt đăng không phải ngày xuất bản đã xác minh. |
| [hoa-sen-trang-tri-gom-2024](nguon/hoa-sen-trang-tri-gom-2024.pdf) | Ngô Ngân Hà, Trần Minh Nhựt; tạp chí Trường Đại học Hoa Sen, số 04, 06/2024 | 14 trang, tr. in 70–83; hình 3 tr. 76/PDF 7 có chú thích nền Hòa Khiêm. Không dùng làm ảnh xác nhận nền sau tu bổ 2026. |
| [husta-lang-vua-tu-duc-2022](nguon/husta-lang-vua-tu-duc-2022.html) | Phan Thanh Hải/HUSTA; 14/07/2022 | Dẫn Khiêm Cung Ký, công năng và việc dùng gỗ mới; không chứng minh tỷ lệ gỗ nguyên gốc còn lại. |
| [vov-lang-hoang-hau-2022](nguon/vov-lang-hoang-hau-2022.html) | CTV Lê Huy Hoàng Hải/VOV; 19/05/2022 | Bối cảnh Vũ Thị Duyên, Khiêm Thọ Lăng; phân biệt nơi thờ với lăng mộ. |
| [dantri-tien-do-2026-03](nguon/dantri-tien-do-2026-03.html) | Cao Tiến/Dân trí; 11/03/2026 | **Nguồn bổ sung**: Hòa Khiêm khoảng 90%; khả năng mở tạm được nói cho Minh Khiêm Đường, không phải điện. |
| [hue-ngay-nay-tien-do-2026-01](nguon/hue-ngay-nay-tien-do-2026-01.html) | Liên Minh/Huế Ngày Nay; 25/01/2026 | **Nguồn bổ sung**: ghi nhận cuối 2025, Hòa Khiêm khoảng ba phần tư. Không dùng đoạn niên đại xây lăng 1866–1873 thay nguồn lưu trữ. |

### Đợt mở rộng cổ vật và lời chuyên môn: 13 nguồn

| ID và bản lưu | Tác giả/cơ quan; mốc xuất bản | Thông tin bổ sung, người được dẫn và giới hạn |
| --- | --- | --- |
| [dantri-can-canh-co-vat-2013](nguon/dantri-can-canh-co-vat-2013.html) | Đại Dương/Dân trí; 12/11/2013 | Minh văn Hán và ảnh riêng sáu món. Nguyễn Phước Hải Trung nói định giá cần hội đồng; hướng đầu nghê trong văn bản khác Thanh Niên. |
| [tuoi-tre-mat-co-vat-2013](nguon/tuoi-tre-mat-co-vat-2013.html) | Thái Lộc/Tuổi Trẻ; 09/11/2013 | Mai Xuân Minh xác nhận vụ việc. Giá không dưới 2 tỉ là lời chuyên môn ẩn danh, không phải bảo tàng định giá. Câu cả bốn chóe trên 60 cm khác TĐ 124 cao 43 cm trong mô tả chi tiết. |
| [thanh-tra-bao-dong-2014](nguon/thanh-tra-bao-dong-2014.html) | Nguyên Ngọc/Thanh tra; 15/03/2014 | Nguyễn Phước Hải Trung, Phạm Văn Thiện, Phan Thanh Hải. Điều tra chưa tìm ra thủ phạm lúc bài đăng; bản án ở phần sau thuộc Khải Định/Thiệu Trị, không nhập vào Hòa Khiêm. |
| [cand-bao-ve-co-vat-2020](nguon/cand-bao-ve-co-vat-2020.html) | Anh Khoa/Công an nhân dân; 25/03/2020 | Trần Đình Hằng tư vấn thẩm định sơ bộ, đăng ký sưu tập; Đinh Xuân Đại khuyến cáo trông coi. Lời khuyên chung ở Huế, không phải quy trình riêng điện; chuông 1877 tìm lại là của phủ Quốc Uy Công. |
| [dan-sinh-bao-ton-tranh-guong-2021](nguon/dan-sinh-bao-ton-tranh-guong-2021.html) | Dân Sinh; 30/09/2021; chưa xác minh tên tác giả | Dẫn Phan Thanh Bình, Nguyễn Xuân Hoa, Phan Thanh Hải về kỹ thuật, ký kiểu, bảo tồn. Không dùng số tranh hỏng ở kho bảo tàng làm số hỏng Hòa Khiêm. |
| [tran-duc-anh-son-dau-ho-2015](nguon/tran-duc-anh-son-dau-ho-2015.html) | Trần Đức Anh Sơn/trang cá nhân; 23/02/2015 | Mục 3.1: đầu hồ đồng pháp lam từng ở Hòa Khiêm, lúc viết ở Long An; cao 61 cm, họng ngọc, trang trí và hao hụt. Nguồn tác giả tự công bố; không biết ngày chuyển, mã và vị trí hiện tại. |
| [tuoi-tre-hon-tet-2005](nguon/tuoi-tre-hon-tet-2005.html) | T.Đ.A.S./Tuổi Trẻ; 05/02/2005 | Xăm hường ngà nguyên ở Hòa Khiêm; luật khắc lưng, hộp cẩn xà cừ. Giữ bút danh trang báo; các món khác trưng bày ở Long An không tự động có cùng xuất xứ. |
| [dai-doan-ket-tranh-guong-2016](nguon/dai-doan-ket-tranh-guong-2016.html) | Thy Vân/Đại Đoàn Kết; 24/08/2016 | Phan Thanh Bình giải thích kỹ thuật; Phan Thanh Hải nói giá trị tư liệu; Dương Văn Kính làm tranh đương đại. Không suy họa sĩ đã phục chế tranh Hòa Khiêm. |
| [phu-nu-bao-ton-tranh-guong-2017](nguon/phu-nu-bao-ton-tranh-guong-2017.html) | Thuận Hoá/Phụ Nữ; trang lưu trên Tuổi Trẻ; 06/06/2017 | Phan Thanh Hải nói giấy trung tính tạm thời và hướng dùng phiên bản tại di tích. Chủ trương không phải biên bản hoàn tất chuyển toàn bộ tranh Hòa Khiêm. |
| [dantri-dinh-danh-co-vat-2024](nguon/dantri-dinh-danh-co-vat-2024.html) | Vi Thảo/Dân trí; 20/05/2024 | Xăm hường ngà trong nhóm định danh số; nhắc lịch sử đầu hồ/xăm hường tại điện. Ngày gốc là 2024, không dùng ngày bản đăng lại Vietnam.vn 2025. Không có mã nối chắc với bộ báo 2005. |
| [vnexpress-thu-choi-dau-ho-2019](nguon/vnexpress-thu-choi-dau-ho-2019.html) | Võ Thạnh/VnExpress; 08/02/2019 | Trần Đức Anh Sơn và Huỳnh Thị Bích Nhàn giải thích cách chơi; bộ gỗ trong ảnh không được định danh thuộc Hòa Khiêm. Không dùng lịch trải nghiệm Tết cũ làm lịch hôm nay. |
| [dsvh-co-vat-di-tich-2003](nguon/dsvh-co-vat-di-tich-2003.pdf) | Trần Đức Anh Sơn/Tạp chí Di sản văn hóa số 3; 2003 | 4 trang, tr. 46–49. Tr. 47/PDF 2 có ấn triện ngà, xăm hường, chóe pháp lam, “gần 20” tranh; tr. 49/PDF 4 đề xuất trưng bày. Đã đọc hình bản quét, không dựa lỗi OCR. |
| [bao-tang-phap-lang-phap-lam-2017](nguon/bao-tang-phap-lang-phap-lam-2017.pdf) | Trần Đức Anh Sơn/Thông báo Khoa học 2017, Bảo tàng Lịch sử Quốc gia | 11 trang, tr. 74–84; nhan đề *Pháp lang, pháp lam và shipouyaky*. Cốt kim loại tr. 77/PDF 4; hồi long **bờ quyết** Hòa Khiêm tr. 82/PDF 9. Ảnh đầu hồ tr. 83 không ghi Hòa Khiêm. |

Nguồn văn bản chính thức dùng để xác định chủ trương; bài cơ quan lưu trữ/bảo tàng và nghiên cứu dùng theo phạm vi chuyên môn; báo chí dùng cho sự kiện, lời người được dẫn và tiến độ có mốc thời gian. Uy tín cơ quan xuất bản không biến một bài dẫn lại thành chứng cứ độc lập hoặc thành kiểm kê hiện trạng.

## Nội dung đã cập nhật trong bộ bài

- Tất cả 18 bài được bổ sung ngày tải/đối chiếu và liên kết về hồ sơ này; giữ ngày thu thập ban đầu 16/11/2026 của bộ cũ.
- [Bảo tồn](../../curated/vi/hue/dia-diem/dien-hoa-khiem/bao-ton/du-an-2021-2027.md) và [timeline](../../curated/vi/hue/dia-diem/dien-hoa-khiem/timeline/cac-moc-lich-su.md): tách các lần công bố tháng 1, 3, 8/2026; phân biệt phạm vi đầu tư, ước lượng khối lượng, mục tiêu hoàn thành và nghiệm thu.
- [Giới thiệu](../../curated/vi/hue/dia-diem/dien-hoa-khiem/tong-quan/gioi-thieu.md), [tham quan](../../curated/vi/hue/dia-diem/dien-hoa-khiem/tham-quan/luu-y-khi-tham-quan.md): không đồng nhất thông tin mở cửa của nhà hát Minh Khiêm với điện Hòa Khiêm; chưa có xác nhận mở lại điện trong hồ sơ.
- [Tranh gương](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/tranh-guong.md), [phân loại cổ vật](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/tong-quan-va-phan-loai.md): không coi bài Lao Động 2023 là kiểm kê độc lập hoặc lấy ảnh Long An gán cho Hòa Khiêm.
- [Ché sứ](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/che-ruou-su-men-lam.md), [lư nghê](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/lu-xong-tram-hinh-nghe.md): thêm ảnh có xuất xứ và giới hạn nhận diện; sửa nhầm hai báo đăng “cùng ngày” thành 08 và 09/11/2013.
- [Bố cục, kết cấu](../../curated/vi/hue/dia-diem/dien-hoa-khiem/kien-truc/bo-cuc-va-ket-cau.md), [vật liệu](../../curated/vi/hue/dia-diem/dien-hoa-khiem/kien-truc/vat-lieu-va-trang-tri.md): thêm vị trí bảng/hình trong PDF và giới hạn về niên đại, hiện trạng.

### Phần mở rộng theo yêu cầu thêm cổ vật và tư vấn

- Ba hồ sơ mới: [đầu hồ pháp lam](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/dau-ho-phap-lam.md), [xăm hường ngà](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/xam-huong-bang-nga.md), [ấn triện và chóe pháp lam](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/an-trien-va-choe-phap-lam.md). Các nhóm có độ chi tiết khác nhau; không bịa mã, số lượng, ngày chuyển hoặc vị trí đang bày.
- [Ai nói gì, báo nào dẫn?](../../curated/vi/hue/dia-diem/dien-hoa-khiem/co-vat/nhan-dinh-chuyen-gia.md): diễn ý có người, chức danh theo thời điểm, tác giả báo, ngày, vị trí và giới hạn phát biểu. Không gán lời chuyên gia ẩn danh cho cán bộ bảo tàng.
- [12 câu hỏi tư vấn](../../curated/vi/hue/dia-diem/dien-hoa-khiem/tham-quan/tu-van-tim-hieu-co-vat.md): phân biệt hiện vật, hiểu trò chơi, hỏi nơi trưng bày, đọc tin giá trị, bản gốc/phiên bản, giới hạn bảo quản. Không mạo danh tư vấn trực tiếp hoặc hướng dẫn tự phục chế.
- Mở rộng các bài sẵn có về nghê, ché, tranh, vụ trộm, đồ thờ, tổng quan cổ vật và tham quan; giữ các mâu thuẫn báo chí có ích cho đối chiếu. Không tạo lại bộ địa điểm hay chỉnh ngữ cảnh tour.

## Ảnh tham chiếu, xuất xứ và quyền sử dụng

| Bản lưu | Ghi công | Điều quan sát được và giới hạn |
| --- | --- | --- |
| [Bốn ché sứ](anh-tham-chieu/bon-che-su-thanh-nien-2013.jpg), 500 × 703 | Bảo tàng Cổ vật Cung đình Huế/Thanh Niên, bài 09/11/2013 | Đọc được nhãn bốn mã trong ảnh ghép; không phải sơ đồ trưng bày. Ché TĐ 123 còn nguyên hình dáng trong ảnh, không phải tình trạng sau khi vỡ. |
| [Hai lư nghê](anh-tham-chieu/hai-lu-nghe-thanh-nien-2013.jpg), 500 × 176 | Bảo tàng Cổ vật Cung đình Huế/Thanh Niên, bài 09/11/2013 | Không đọc được mã, minh văn hoặc ô lưng; không gán trái/phải với TĐ 194/TĐ 195. |
| [Điện Hòa Khiêm](anh-tham-chieu/dien-hoa-khiem-dantri-2026-08.jpg), 2676 × 1784 | Vi Thảo/Dân trí, bài 13/08/2026 | Ảnh thứ ba, chú thích đúng điện; thấy mái, cột, vật liệu cạnh thềm. Không xác nhận hoàn thành hoặc mở cửa; giữ watermark. |

Ngày xuất bản bài **không tự xác nhận ngày chụp**. Chưa xác minh giấy phép tái sử dụng công khai các ảnh và nội dung nguồn. Chỉ lưu tham chiếu nội bộ và dẫn nguồn; phải kiểm tra quyền trước khi đưa vào ứng dụng, website, ấn phẩm hoặc corpus công khai. Lớp curated diễn đạt lại thông tin, phân biệt lời nguồn, quan sát ảnh và suy luận; không sao chép nguyên bài.

## Điểm chưa giải quyết và nội dung không dùng làm bằng chứng

1. Chưa có nguồn đã đọc xác nhận nghiệm thu/mở lại riêng điện sau tháng 8/2026. “Khoảng 90%” ở hai bài khác tháng không có bảng đo thống nhất, không đủ để tính tốc độ hoặc kết luận đình trệ; mục tiêu cuối năm không phải mốc đã hoàn thành.
2. Chưa có kết quả thu hồi năm món bị mang đi năm 2013 hoặc hồ sơ bảo quản ché vỡ. Không đổi “chưa được nguồn trong hồ sơ xác nhận” thành “mất vĩnh viễn”.
3. Chưa có kiểm kê hiện tại, ảnh định danh, mã và vị trí từng tranh; chưa giải quyết khác biệt “chạm khắc”/“tranh gương” của *Nông Lạc*. Không dùng ảnh tranh ở điện Long An hoặc tranh đề tài tương tự để thay thế.
4. Bảng nghiên cứu kiến trúc ghi Hòa Khiêm năm 1866 không phải hồ sơ khởi công riêng; không thay mốc Khiêm Cung 1864–1867 bằng mốc ấy. Đoạn 1866–1873 trong bài Huế Ngày Nay không dùng cho lịch sử xây lăng. Tỷ lệ tái sử dụng 60% trong bài không gán riêng cho Hòa Khiêm.
5. Chủ trương gia cường nền móng năm 2021 và mô tả giữ nền móng trong tin năm 2026 thuộc hai lớp chứng cứ khác nhau; chưa đủ để kết luận thay đổi thiết kế hoặc sai phạm.
6. Nguồn nghiên cứu 2003 dùng “gần 20” tranh tại Hòa Khiêm trong khi danh mục Phan Thanh Hải nêu 16. Dân trí 2013 mô tả cả hai nghê quay phải, Thanh Niên nói trái/phải. Số người ca trực bốn/năm khác nhau giữa các báo; tổng tổ bảo vệ 15 người không tự giải quyết chênh lệch. Không chọn số hoặc hướng chỉ để làm dữ liệu trông thống nhất.
7. Nguồn 2003, 2005, 2015 và 2024 không cung cấp mã nối chắc chắn các bộ xăm hường, ấn ngà và đầu hồ qua mọi lần chuyển, không phải xác nhận chúng đang ở Hòa Khiêm năm 2026. Chưa có hồ sơ từng chóe pháp lam; không gộp với ché sứ vụ 2013.
8. Ước giá báo chí không phải giám định giá; chủ trương dùng phiên bản năm 2017 không phải bằng chứng đã thay toàn bộ tranh. Tin thu hồi chuông Quốc Uy Công hoặc kết án vụ Khải Định/Thiệu Trị không chứng minh thu hồi nhóm Hòa Khiêm.

Khi tải, HĐND và Lao Động ban đầu trả trang JavaScript yêu cầu cookie thay vì tài liệu. Đã tải lại theo cookie máy chủ cấp và kiểm tra được PDF/bài thực; không giữ trang thử thách làm tài liệu nguồn. Mã SHA-256 ghi cho các bản lưu cuối cùng. Với Báo Chính phủ, mã của phản hồi gzip và HTML giải nén được ghi riêng.

## Kiểm tra dữ liệu ngày 07/12/2026

Đã kiểm tra đủ 28 bản nguồn theo kích thước và SHA-256, ba ảnh theo mã kiểm tra, bản gzip khớp HTML giải nén; năm PDF có số trang lần lượt 3, 16, 14, 4 và 11 theo manifest. 23 bài curated có **114 ánh xạ trích dẫn** về nguồn đã lưu, không có số dẫn thiếu định nghĩa hoặc URL nguồn chưa có trong manifest. Đã kiểm tra các liên kết tệp nội bộ trong bài và README đều có đích tồn tại. Kiểm tra này xác nhận tính toàn vẹn và truy nguyên của hồ sơ, không biến thông tin báo chí thành kiểm kê hiện trạng hoặc xác nhận mọi phát biểu là đúng.
