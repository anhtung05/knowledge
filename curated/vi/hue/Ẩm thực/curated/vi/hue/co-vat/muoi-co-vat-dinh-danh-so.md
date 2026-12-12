# Mười cổ vật cung đình Huế — hồ sơ chuyên sâu và đối chiếu khóa

Bộ này triển khai đúng mười mục người dùng cung cấp, đặt trong hồ sơ Cố đô Huế hiện có. Bài Dân trí năm 2024 là điểm xuất phát để nhận diện nhóm; các nguồn nghiên cứu, bảo tàng, thư viện và Cục Di sản bổ sung từng trường hợp. Tên file mới là tên biên tập, không tự trở thành mã kiểm kê hoặc khóa vận hành. [19][47][50][52][56]

## Bảng dẫn tới từng hiện vật

| Hiện vật | Khóa người dùng nêu | Trạng thái đối chiếu | Niên đại hoặc gắn kết theo nguồn |
|---|---|---|---|
| [Ngai Hoàng đế](ngai-hoang-de.md) | `ngai-hoang-de` | identity_conflict | Khải Định theo bài 2024; Duy Tân theo nhãn web hiện có |
| [Quả cầu Cửu Long](qua-cau-cuu-long.md) | `qua-cau-cuu-long` | key_observed_binding_unverified | Thời Nguyễn; liên hệ lễ Tứ tuần Khải Định theo bài 2024 |
| [Kiệu vua](kieu-vua.md) | Chưa xác định | reference_key_unknown | Gắn Bảo Đại theo bài 2024 |
| [Cơi thờ bằng bạc](coi-tho-bang-bac.md) | Chưa xác định | reference_key_unknown | Thời Khải Định theo bài 2024 |
| [Tô sứ ký kiểu](to-su-ky-kieu.md) | `to` | image_match_required | Thời Minh Mạng theo bài 2024 |
| [Thủ bút Từ huấn lục](thu-but-tu-huan-luc.md) | `thu-but-tu-huan-luc` | key_observed_binding_unverified | Gắn vua Tự Đức; không lấy khoảng nội dung làm tuổi mọi trang |
| [Bức phù điêu thời Minh Mạng](phu-dieu-thoi-minh-mang.md) | Chưa xác định | reference_key_unknown | 1829 theo Cục Di sản văn hóa |
| [Chậu cành vàng lá ngọc](chau-canh-vang-la-ngoc.md) | `chau-canh-vang-la-ngoc`, `canh-vang-la-ngoc` | candidate_alias_relation_unresolved | Dạng lựu thời Đồng Khánh theo bài 2024 |
| [Bộ xăm hường](bo-xam-huong.md) | `bo-xam-huong` | key_observed_binding_unverified | Gắn Tự Đức theo bài; chưa nối mọi bản ghi bằng mã |
| [Đôi hia](doi-hia.md) | `doi-hia` | image_match_required | Nhãn web gắn Khải Định, cần đối chiếu đúng đôi |

## Đọc trạng thái đối chiếu

- `identity_conflict`: nhãn công khai ghi Duy Tân, bài 2024 ghi Khải Định; chưa khóa chiếc ngai vật lý tương ứng.
- `key_observed_binding_unverified`: khóa có trong từ điển nhãn nhưng chưa nối với bản ghi asset/nhãn kiểm kê.
- `image_match_required`: tên quá chung hoặc cần đối chiếu ảnh nhiều mặt để xác nhận đúng món.
- `reference_key_unknown`: chưa có khóa cho kiệu, cơi bạc và phù điêu.
- `candidate_alias_relation_unresolved`: hai khóa cành vàng cùng tồn tại, chưa xác nhận là alias hay hai đối tượng.

Các khóa được quan sát trong JSON công khai của trang chủ museehue.vn ngày 12/12/2026. Từ điển còn chứa tên ngoài phạm vi bảo tàng, nên sự có mặt của một tên không là kiểm kê. File tham chiếu riêng mà người dùng nhắc chưa được xác định trong repo; chưa đổi các khóa thành liên kết chính thức. [60]

## Các trục tìm hiểu sâu

**Quyền uy và di chuyển:** ngai, kiệu, hia cho thấy các công năng khác nhau. Một tên hoàng đế, một kiểu rồng hoặc màu vàng không đủ nhận diện hiện vật.

**Vật liệu và tạo hình:** quả cầu gỗ rỗng chạm lộng, cây gỗ thếp phối đá và pháp lam, đồ bạc, sứ vẽ lam, phù điêu đá trong khung gỗ cần được mô tả theo từng bộ phận. Không gộp mọi ánh vàng thành vàng đặc. [19][47][49][51][53]

**Chữ và đạo lý:** Từ huấn lục phân biệt người nói, người ghi và người dịch; phù điêu kết hợp cảnh với thơ và bài minh; xăm hường đưa học vị khoa cử vào trò chơi. Một nội dung văn bản không phải số đo của vật chứa nó. [47][51][56][59]

## Dữ liệu và người kể chuyện

- [Bảng JSON mười hiện vật](../../../../../../raw/co-do-hue/doi-chieu-10-co-vat.json).
- [Nhãn công khai được trích xuất có provenance](../../../../../../raw/co-do-hue/nhan-cong-khai-museehue.json).
- [Đối chiếu các sai biệt](sai-biet-nhan-dien-muoi-co-vat.md).
- [Hành trình và vai kể](../../../../../../tour-context/vi/bao-tang-co-vat-cung-dinh-hue/overview.md).

Người kể là vai diễn giải hư cấu hiện đại, không vua, thái hậu hoặc nghệ nhân có thật. Bản thảo được biên soạn theo yêu cầu; ID cảnh để null, chưa là kịch bản đang vận hành.

## Tham quan và hiện trạng

Bài 2024 nêu bảy trong mười món ở điện Long An và riêng đôi hia ở Kiến Trung. Bộ mười không là sơ đồ mười tủ trưng bày cạnh nhau. Hồ sơ chưa xác nhận giờ, vé, vị trí hiện vật hoặc lịch đón khách ngày 12/12/2026. Chưa nên lấy bài lịch sử làm cam kết khách chắc chắn nhìn thấy đủ mười món. [19]

## Đọc tiếp đồ dùng ẩm thực

[Chín hồ sơ theo bảng giới thiệu](am-thuc-chin-hien-vat.md) bổ sung bốn tô, hai tìm, khay, cù lao và bếp. Chưa chứng minh các hàng bảng là cùng vật với nhóm định danh số; tô Minh Mạng được giữ để đối chiếu ảnh. [62]

## Nguồn

- [19] [Ngắm 10 cổ vật triều Nguyễn vừa được định danh số | Báo Dân trí](https://dantri.com.vn/thoi-su/ngam-10-co-vat-trieu-nguyen-vua-duoc-dinh-danh-so-20240519181307892.htm) — Vi Thảo / Dân trí; đối chiếu 2026-12-12.
- [47] [Mục sở thị 10 cổ vật triều Nguyễn được định danh số](https://tuoitre.vn/dulichtphcm/muc-so-thi-10-co-vat-trieu-nguyen-duoc-dinh-danh-so-10775445.htm) — Tuổi Trẻ – Du lịch TP.HCM; chưa xác nhận tên cá nhân tác giả; đối chiếu 2026-12-12.
- [49] [Bảo vật và Cổ vật Hoàng cung](https://artsandculture.google.com/story/5wXB0ube9-kKJw?hl=vi) — Google Arts & Culture; trang ghi By Sở Du lịch Quảng Bình và Thua Thien Hue Province Department of Tourism; ảnh Trần Tuấn Việt; đối chiếu 2026-12-12.
- [50] [Thủ tướng Chính phủ ký Quyết định công nhận bảo vật quốc gia đợt 13](https://dsvh.gov.vn/thu-tuong-chinh-phu-ky-quyet-dinh-cong-nhan-bao-vat-quoc-gia-dot-13-22196) — Cục Di sản văn hóa; đối chiếu 2026-12-12.
- [51] [Tài thơ của vua Minh Mạng](https://vnexpress.net/tai-tho-cua-vua-minh-mang-4845171.html) — Phương Linh – VnExpress; ảnh Cục Di sản văn hóa; đối chiếu 2026-12-12.
- [52] [Hài Châu, Gót Ngọc](https://baotanglichsu.vn/vi/Articles/3101/18781/hai-chau-got-ngoc.html) — Trần Đức Anh Sơn – Bảo tàng Lịch sử quốc gia đăng; đối chiếu 2026-12-12.
- [53] [Sự thật về cành vàng lá ngọc](https://baotanglichsu.vn/VI/Articles/3091/5990/su-that-ve-canh-vang-la-ngoc.html) — Hải Trung – Giám đốc Bảo tàng Cổ vật Cung đình Huế theo bài; Bảo tàng Lịch sử quốc gia đăng lại từ Lao Động; đối chiếu 2026-12-12.
- [56] [Từ huấn lục: những ghi chép lời dạy của Hoàng thái hậu Từ Dụ – biểu ghi thư viện](https://phucvu.thuvientphcm.gov.vn/Item/ItemDetail/740818) — Thư viện Khoa học Tổng hợp TP. Hồ Chí Minh; đối chiếu 2026-12-12.
- [59] [Hồn tết Huế xưa](https://tuoitre.vn/hon-tet-hue-xua-65888.htm) — T.Đ.A.S. – Tuổi Trẻ; đối chiếu 2026-12-12.
- [60] [Muséehue – triển lãm số](https://museehue.vn/) — Muséehue – giao diện ghi Phygital Labs và Trung tâm Bảo tồn Di tích Cố đô Huế; đối chiếu 2026-12-12.

- [62] [Bản chép bảng giới thiệu chín hiện vật ẩm thực do người dùng cung cấp](../../../../../../raw/co-do-hue/nguon/bang-gioi-thieu-am-thuc-nguoi-dung-2026-12-12.md) — Người dùng cung cấp trong cuộc trò chuyện; người soạn bảng gốc chưa xác định; đối chiếu 12/12/2026.
