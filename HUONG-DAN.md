# Bản tin mỗi sáng

Trang tin cá nhân, tự cập nhật mỗi ngày trên GitHub, miễn phí và không cần Claude.

Link sau khi cài: `https://<tên-github>.github.io/<tên-repo>/`

## Cài đặt (một lần)

1. Đăng nhập github.com, tạo repository mới tên `ban-tin`, chọn **Public**.
2. Vào **Settings > Pages**, mục **Source** chọn **GitHub Actions**.
3. Ở trang chính của repository, chọn **Add file > Upload files**. Kéo vào `fetch_news.py`, `sources.json`, `HUONG-DAN.md` và thư mục `site`, rồi **Commit changes**.
4. Chọn **Add file > Create new file**. Ở ô tên file gõ `.github/workflows/daily.yml`, dán toàn bộ nội dung file `daily.yml` vào, rồi **Commit changes**.
   (Thư mục `.github` là thư mục ẩn nên tạo trực tiếp như vậy chắc chắn hơn là kéo thả.)
5. Mở tab **Actions**, đợi lần chạy đầu có dấu xanh. Nếu báo lỗi ở bước Pages, kiểm tra lại bước 2 rồi bấm **Re-run all jobs**.

## Thêm tóm tắt tiếng Việt (tuỳ chọn)

1. Tạo API key ở Google AI Studio (aistudio.google.com).
2. Trong repository: **Settings > Secrets and variables > Actions > New repository secret**. Tên là `GEMINI_API_KEY`, giá trị là key vừa tạo. Không dán key vào bất kỳ file nào vì repository là công khai.
3. Vào **Actions > Ban tin moi sang > Run workflow**.

Key hỏng hoặc hết hạn mức thì trang vẫn có tin, chỉ thiếu phần tóm tắt.

## Tuỳ chỉnh

- Thêm, bớt nguồn hoặc chủ đề: sửa `sources.json`. `url` là link RSS, `backup` là từ khoá tìm trên Google News khi RSS hỏng.
- Bỏ tin quảng cáo: thêm từ vào `skip_if_title_contains`.
- Đổi giờ: sửa `cron` trong `daily.yml`. Giờ ở đây là UTC, tức giờ Việt Nam trừ 7.

## Khi có trục trặc

- Cuối trang có mục **Tình trạng nguồn tin** cho biết báo nào đang lỗi.
- Trang tự cảnh báo khi đã 2 ngày không có bản tin mới. Khi đó mở tab **Actions** để xem lỗi.
- Trang lưu lại khoảng 5 năm gần nhất. Bấm ô ngày ở góc trên để chọn năm, tháng, ngày.
