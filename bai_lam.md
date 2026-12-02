# Bài làm DevOps – ShopLite

Họ tên: Vũ Đình Kiên
Mã sinh viên: (điền mã sinh viên nếu cần)
Lớp: K24_CNTT2
Repository: https://github.com/KienVu102/K24_CNTT2_DevOps_DGNL

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d` báo lỗi `no such service: api` | Trong `junior/docker-compose.yml`, service `web` khai báo `depends_on: [api]` nhưng service ứng dụng tên là `shop` | Đổi `depends_on` của `web` sang `shop` với `condition: service_healthy` | `docker compose -f junior/docker-compose.yml config` |
| 2 | Container `web` lỗi khi khởi động (`cannot mount directory over file` khi xem `docker compose logs web`) | `junior/docker-compose.yml` mount cả thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf:ro` | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` và `docker compose -f junior/docker-compose.yml logs web` |
| 3 | `shop` khởi động lỗi `database "shoplite" does not exist` (xem `docker compose logs shop`) | `db` tạo CSDL `POSTGRES_DB: shop` trong khi `shop` kết nối tới `DB_NAME: shoplite` | Sửa `POSTGRES_DB: shoplite` trong service `db` để khớp với `DB_NAME` | `docker compose -f junior/docker-compose.yml logs shop` và `curl http://localhost:8085/actuator/health` |
| 4 | Gọi qua Nginx trả `502 Bad Gateway` (`curl -i http://localhost:8085/api/products`) | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080;`, nhưng `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`) | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` trả `200` |
| 5 | Lần chạy đầu trên volume trống, `shop` kết nối DB thất bại trước khi PostgreSQL sẵn sàng rồi phải restart | `shop` chỉ dùng `depends_on: [db]` (mặc định `service_started`), chưa chờ DB sẵn sàng | Thêm `healthcheck` (`pg_isready`) cho `db`, thêm `healthcheck` cho `shop`, đổi `depends_on` của `shop` sang `condition: service_healthy` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build` và `docker compose -f junior/docker-compose.yml ps` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger (`on.release.types: [published]`)**: Đề yêu cầu chạy khi push tag `phat-hanh-*` -> Sửa thành `on: push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền ghi GHCR (`permissions`)**: Chỉ có `contents: read` nên đẩy image lên `ghcr.io` bị lỗi 403 -> Thêm `packages: write`.
3. **Thiếu `distribution` trong `actions/setup-java@v4`**: Bắt buộc phải khai báo `distribution: 'temurin'`.
4. **Lỗi chạy `gradlew test` trên Ubuntu**: Gọi `gradlew` không có `./` và chưa `chmod +x` -> Sửa thành `chmod +x gradlew && ./gradlew test` (kèm `gradle/actions/setup-gradle@v4`).
5. **`push: false` trong `docker/build-push-action@v6`**: Build xong nhưng không đẩy image lên registry -> Đổi thành `push: true`.
6. **Tên repository owner có chữ hoa**: `github.repository_owner` (`KienVu102`) viết hoa sẽ không hợp lệ với Docker image name -> Chuyển thành chữ thường bằng `tr '[:upper:]' '[:lower:]'`.
7. **Nâng cao (Junior+)**: Tách job `test` và `image` (`needs: test`) để chỉ push khi test xanh; gắn thêm tag `:latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra nguyên nhân `junior/` không khởi động được và cách sửa `docker-compose.yml`, `default.conf` | Chỉ ra 5 lỗi: `depends_on: api`, mount thư mục `./nginx` đè lên file `default.conf`, lệch `POSTGRES_DB` (`shop` vs `shoplite`), `proxy_pass` sai cổng `8080` thay vì `9090`, thiếu `healthcheck` + `condition: service_healthy` | Giữ toàn bộ phần sửa lỗi vì khớp log và cấu hình thực tế; bổ sung thêm `restart: unless-stopped` cho cả 3 service và `mem_limit: 512m` cho `shop` theo tiêu chí nâng cao |
| 2 | Sửa `.github/workflows/release.yml` để push tag `phat-hanh-*` lên GHCR và đáp ứng tiêu chí nâng cao | Đổi trigger sang `push.tags: ['phat-hanh-*']`, thêm `packages: write`, `distribution: temurin`, `./gradlew test`, `push: true`, lowercase owner, tag `latest`, `ARG APP_VERSION` | Giữ và kiểm chứng kỹ tên biến `APP_VERSION` trong `application.properties` (`app.version=${APP_VERSION:dev}`) để đảm bảo không ảnh hưởng profile `local` |
