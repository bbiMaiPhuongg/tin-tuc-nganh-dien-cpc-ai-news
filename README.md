# Chuyên mục Tin tức ngành Điện – CPC AI News

Kết quả thực tập của **Trần Thị Mai Phương** (MSSV 2351010167, lớp DH23AI01C, ngành Khoa học máy tính – hướng Trí tuệ nhân tạo, Trường Đại học Mở TP.HCM) tại Phòng Phát triển ứng dụng, Công ty Công nghệ thông tin Điện lực miền Trung, từ 05/10 đến 15/12/2026.

- Giảng viên hướng dẫn: TS. Huỳnh Hữu Nghĩa
- Người hướng dẫn tại đơn vị: anh Tống Phước Lâm

> Kho này chỉ chứa mô tả, sơ đồ và hình ảnh kết quả. Mã nguồn thuộc về đơn vị, được lưu trên hệ thống quản lý mã nguồn nội bộ và không công bố tại đây.

## 1. Bài toán

Mỗi ngày EVN gửi về các đơn vị một file Excel khoảng 100 bài báo liên quan đến ngành Điện. Trước đây cán bộ truyền thông phải mở từng bài, đọc, tóm tắt, đánh dấu tin cảnh báo rồi tổng hợp bằng tay. Chuyên mục Tin tức ngành Điện tự động hóa phần lặp lại bằng mô hình ngôn ngữ lớn chạy trên máy chủ nội bộ, còn quyết định cuối cùng vẫn thuộc về người duyệt.

![Quy trình tổng thể](tin-tuc-nganh-dien-cpc-ai-news/diagrams/02-quy-trinh-tong-the.png)

## 2. Các thành phần

| Thành phần | Chức năng |
|---|---|
| Press Monitor | Đọc file Excel, lấy nội dung, ảnh, ngày đăng của từng bài, gom tin cùng sự việc, tóm tắt và kiểm chứng bằng mô hình ngôn ngữ lớn, cho người duyệt sửa và phê duyệt, xuất Excel hai sheet |
| Trang Tin tức ngành Điện | Góc nhìn trong ngày, tin nổi bật, dòng thời gian, bộ lọc theo nhóm tin, nguồn báo, địa phương |
| Podcast | Mười tin mỗi ngày, dài dưới 5 phút, giọng đọc từ nền tảng CPCIT AI Voice |
| Trang quản lý upload | Cán bộ truyền thông được cấp quyền tự đưa file lên; quản trị viên quản lý tài khoản ở tab Upload Access |
| Tác tử AI | Tự chọn công cụ để tìm lại nội dung cho những bài chưa đọc được |

![Use case](tin-tuc-nganh-dien-cpc-ai-news/diagrams/03-use-case.png)

## 3. Kỹ thuật chính

### 3.1. Chuỗi xử lý nhiều bước với mô hình ngôn ngữ lớn

Mô hình Qwen phục vụ qua vLLM trên máy chủ nội bộ. Mỗi nhóm tin đi qua bốn bước cố định: phân loại mức liên quan, biên tập tóm tắt, đánh giá tác động, kiểm chứng; đầu ra ràng buộc bằng JSON Schema, nhiệt độ thấp, bước kiểm chứng nhiệt độ 0.

![Chuỗi xử lý nhiều bước](tin-tuc-nganh-dien-cpc-ai-news/diagrams/01-chuoi-xu-ly-nhieu-buoc.png)

### 3.2. Gom tin cùng sự kiện

Vector nhúng BGE-M3, độ tương đồng cosine, phân cụm một lượt có ràng buộc must-link/cannot-link (ngưỡng τ = 0,80, biên δ = 0,10), dự phòng TF-IDF theo cụm ký tự khi dịch vụ nhúng không hoạt động, và lượt gom thứ hai trên bản tóm tắt.

![Lưu đồ gom tin](tin-tuc-nganh-dien-cpc-ai-news/diagrams/05-luu-do-gom-tin.png)

### 3.3. Kiểm soát sai lệch thông tin

Kết hợp kiểm chứng bằng mô hình với kiểm tra bằng quy tắc: lấy ngày đăng từ chính trang báo, loại chữ viết tắt không có trong bài, gắn "Cần xem lại" khi bản tóm tắt có con số không tìm thấy trong bài gốc.

### 3.4. Tác tử AI tìm lại bài không đọc được

Những nhóm tin vẫn chưa có nội dung sau lượt đọc bài và bước nghe video được giao cho tác tử. Mỗi lượt, Qwen nhận danh sách công cụ, danh sách đường link ứng viên (bài trong nhóm và bài báo khác cùng sự việc trong lô) cùng kết quả các bước đã thử, rồi trả về JSON gồm câu suy luận ngắn, tên công cụ và đường link.

| Công cụ | Dùng khi |
|---|---|
| `doc_lai_trang` | Trang lỗi tạm thời hoặc phản hồi chậm; đọc lại với thời gian chờ gấp đôi |
| `nghe_video` | Bài chỉ có video do báo tự đăng; chuyển lời đọc thành văn bản qua Speech to Text |
| `dung` | Không còn cách hợp lý; bài chuyển cho người duyệt |

Giới hạn an toàn do chương trình đặt ra:

- chỉ thực thi công cụ và đường link có trong danh sách, bỏ qua bước lặp lại;
- tối đa 4 bước mỗi nhóm tin và 10 nhóm tin mỗi lô;
- chỉ nhận nội dung khớp với tiêu đề bài; tiêu đề được đưa vào câu lệnh như dữ liệu không đáng tin;
- ghi vết từng bước kèm lý do, hiển thị ở nhãn "Tác tử AI đã tìm lại"; nội dung luôn gắn "Cần xem lại" và vẫn qua chuỗi kiểm chứng, bước duyệt như mọi tin khác.

![Tác tử AI](tin-tuc-nganh-dien-cpc-ai-news/diagrams/07-tac-tu-ai.png)

### 3.5. Podcast dễ nghe, đúng thời lượng

Ghép lời đọc từ nội dung đã duyệt (tóm tắt trích xuất), chống lặp ý bằng độ đo Jaccard và độ bao hàm, chuẩn hóa ngày tháng, đơn vị, chữ viết tắt cho máy đọc, giới hạn số chữ theo tốc độ đọc đo từ tệp âm thanh thật.

![Lưu đồ podcast](tin-tuc-nganh-dien-cpc-ai-news/diagrams/06-luu-do-podcast.png)

### 3.6. Phân quyền và bảo mật

Trang `/quan-ly-upload` tách khỏi trang quản trị; mật khẩu băm Argon2; phiên tách riêng; mã chống CSRF; thu hồi phiên khi khóa tài khoản; điểm nối sẵn cho đăng nhập một lần (SSO) của EVNCPC.

### 3.7. Docker

Cơ sở dữ liệu PostgreSQL kèm pgvector dùng khi phát triển chạy trong container `cpc-db`, cấu hình bằng Docker Compose:

```yaml
services:
  cpc-db:
    image: pgvector/pgvector:pg16
    container_name: cpc-db
    ports:
      - "5433:5432"
    volumes:
      - cpc-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
```

```bash
docker compose -f docker-compose.dev.yml up -d
```

![Sơ đồ ERD](tin-tuc-nganh-dien-cpc-ai-news/diagrams/04-erd.png)

## 4. Kết quả

- Chạy trọn quy trình trên dữ liệu thật của nhiều ngày; file Excel kết quả đúng mẫu hai sheet.
- Podcast các ngày đánh giá dài 4 phút 17 giây đến 4 phút 41 giây, dưới mốc 5 phút.
- Thời gian tính điểm tin giảm từ khoảng 1,9 giây xuống 0,5 giây.
- 236 kiểm thử tự động đều đạt.

| Trước | Sau |
|---|---|
| ![Trang tin ban đầu](tin-tuc-nganh-dien-cpc-ai-news/images/01-trang-tin-ban-dau.png) | ![Trang tin AI sau thiết kế](tin-tuc-nganh-dien-cpc-ai-news/images/03-trang-tin-ai-sau-thiet-ke.png) |

![Press Monitor](tin-tuc-nganh-dien-cpc-ai-news/images/04-press-monitor.png)

![Excel kết quả](tin-tuc-nganh-dien-cpc-ai-news/images/05-excel-ket-qua.png)

![Trang Tin tức ngành Điện](tin-tuc-nganh-dien-cpc-ai-news/images/06-trang-tin-tuc-nganh-dien.png)

![Thời lượng podcast](tin-tuc-nganh-dien-cpc-ai-news/images/09-thoi-luong-podcast.png)

![Tốc độ tính điểm tin](tin-tuc-nganh-dien-cpc-ai-news/images/10-toc-do-tinh-diem.png)

![Trang quản lý upload](tin-tuc-nganh-dien-cpc-ai-news/images/07-quan-ly-upload.png)

![Upload Access](tin-tuc-nganh-dien-cpc-ai-news/images/08-upload-access.png)

## 5. Công nghệ

Python, FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic, PostgreSQL (JSONB, pgvector), Docker, Docker Compose, Qwen qua vLLM, BGE-M3, CPCIT AI Voice (Text to Speech, Speech to Text), httpx, BeautifulSoup, openpyxl, HTML/CSS/JavaScript, Nginx, pytest, Git, GitLab.
