# Sổ Chi

Sổ thu chi cá nhân tự ghi từ thông báo ngân hàng. Mở trên điện thoại hoặc máy tính, đăng nhập bằng Google, mỗi tài khoản có một sổ riêng.

**Dùng ngay:** https://sochi.annamlabs.com/ · [Mở ứng dụng](https://sochi.annamlabs.com/app/) · [Chính sách quyền riêng tư](https://sochi.annamlabs.com/privacy/) · [Điều khoản](https://sochi.annamlabs.com/terms/)

| Máy tính | Điện thoại | Lịch | Báo cáo | Ngân sách |
| --- | --- | --- | --- | --- |
| ![Tổng quan trên máy tính](docs/screenshots/desktop.png) | ![Tổng quan trên điện thoại](docs/screenshots/mobile.png) | ![Lịch](docs/screenshots/calendar-mobile.png) | ![Báo cáo](docs/screenshots/report-mobile.png) | ![Ngân sách](docs/screenshots/budget-mobile.png) |

Ảnh chụp ở chế độ bản mẫu, toàn bộ số liệu là dữ liệu giả.

## Mục lục

- [Tính năng](#tính-năng)
- [Bắt đầu sử dụng](#bắt-đầu-sử-dụng)
- [Quyền riêng tư và bảo mật](#quyền-riêng-tư-và-bảo-mật)
- [Kiến trúc](#kiến-trúc)
- [Chạy trên máy](#chạy-trên-máy)
- [Tự triển khai lên Cloudflare](#tự-triển-khai-lên-cloudflare)
- [API nhận thông báo](#api-nhận-thông-báo)
- [Phân loại và Bộ nhớ AI](#phân-loại-và-bộ-nhớ-ai)
- [Kiểm thử](#kiểm-thử)
- [Tài liệu khác](#tài-liệu-khác)
- [Giấy phép](#giấy-phép)

## Tính năng

- **Tự ghi sổ từ thông báo ngân hàng.** Phím tắt SoChi trên iOS 27 gửi thông báo của MyVIB, ACB ONE, VietinBank iPay về Sổ Chi; danh sách tra cứu nhận diện 30 app ngân hàng và ví. Sổ Chi tách số tiền, số dư, 4 số cuối tài khoản, nội dung, rồi chống ghi trùng.
- **Đọc thử không cần đăng nhập.** Dán một thông báo vào trang [Thử thông báo](https://sochi.annamlabs.com/app/#test); phần phân tích chạy ngay trên máy.
- **Danh mục hai cấp** (Nhóm › Hạng mục) do bạn quản lý. Danh mục "ngoài thu chi" (tiết kiệm, cho mượn, vay, chuyển qua lại trong gia đình) không làm sai báo cáo tháng.
- **Bộ nhớ AI.** Duyệt vài lần là Sổ Chi nhớ cửa hàng, người nhận và mục đích, rồi tự phân loại các khoản quen. Bạn sửa hoặc xóa được mọi thứ đã nhớ.
- **Gợi ý thông minh.** Hiểu nội dung bạn tự gõ khi chuyển khoản ("chuyen tien rau"), nhận ra tiền trả nợ, chia tiền sau bữa ăn, gom tiền chung, chuyển hộ.
- **Lịch, báo cáo tháng/năm, ngân sách** theo nhóm danh mục, có cảnh báo khi chi gần hoặc vượt hạn mức.
- **Trợ lý AI** trả lời câu hỏi về số liệu tháng (Cloudflare Workers AI).
- **PWA:** thêm vào Màn hình chính trên iPhone hoặc Android, giao diện tối ưu cho điện thoại, máy tính bảng và máy tính.
- **Dữ liệu là của bạn:** tải toàn bộ dữ liệu dạng JSON hoặc xóa tài khoản trong Menu › Tài khoản.

## Bắt đầu sử dụng

1. Mở https://sochi.annamlabs.com/app/ và chọn **Đăng nhập bằng Google**. Tài khoản mới có sổ riêng với bộ danh mục mặc định. Phiên đăng nhập có hạn 30 ngày.
2. Cài như ứng dụng: trên iPhone mở bằng Safari, chọn **Chia sẻ → Thêm vào Màn hình chính**. Trên Android chọn **Cài đặt ứng dụng** trong menu Chrome.
3. Thêm giao dịch bằng nút **Thêm**, hoặc kết nối iPhone để tự ghi (bên dưới).

### Kết nối iPhone (iOS 27)

Tự động hóa theo thông báo của ứng dụng có từ iOS 27.

1. Trên iPhone, vào **Menu › Kết nối**, chọn **Tạo và sao chép khóa iPhone**. Khóa chỉ hiện một lần và chỉ có quyền gửi giao dịch vào sổ của bạn.
2. Chọn **Tải SoChi cho iOS 27**, mở tệp và dán khóa khi được hỏi.
3. Trong Phím tắt, mở SoChi, chạm mũi tên ở dòng thông báo để mở rộng:

   ![Chạm mũi tên để mở dòng Thông báo](public/guide/shortcut-expand.webp)

4. Chạm **+** để thêm hoặc bỏ app ngân hàng, rồi bật **Tự động hóa**:

   ![Thêm ngân hàng và bật Tự động hóa](public/guide/shortcut-automation.webp)

Chỉ thông báo mới, đến sau khi bật, mới được gửi. Nếu chưa thấy giao dịch, mở trang Kết nối và chọn **Thử kết nối và kiểm tra quyền**, kiểm tra danh sách app ở dòng thông báo và cài đặt báo biến động số dư của ngân hàng. Khi iOS hoặc ngân hàng ẩn nội dung thông báo, Sổ Chi có thể thiếu dữ liệu. Nếu lộ khóa, thu hồi ở trang Kết nối rồi tạo khóa mới.

### iOS cũ hơn và Android

Ứng dụng web chạy trên mọi trình duyệt hiện đại, gồm đăng nhập, ghi sổ, lịch, báo cáo, ngân sách và AI. Chỉ phần **tự ghi từ thông báo** cần iOS 27. Trên máy khác, bạn nhập tay hoặc dán nội dung thông báo vào trang [Thử thông báo](https://sochi.annamlabs.com/app/#test). Trên Android có thể dùng app chuyển tiếp thông báo (MacroDroid, Tasker…) gọi [API nhận thông báo](#api-nhận-thông-báo) bằng khóa thiết bị; cách này chưa được kiểm thử chính thức.

## Quyền riêng tư và bảo mật

- Đăng nhập Google chỉ xin `openid email`. Sổ Chi lưu mã băm của mã tài khoản Google, không lưu email, tên hay ảnh, không đọc Gmail của người dùng.
- Mỗi bảng dữ liệu có cột `user`; mọi truy vấn lọc theo người đang đăng nhập. Bài kiểm thử tích hợp thử một tài khoản thứ hai đọc, sửa, xóa dữ liệu của tài khoản đầu và phải thất bại.
- Thông báo chứa OTP, mật khẩu, mã xác thực bị từ chối. Nhật ký chẩn đoán chỉ giữ khuôn mẫu đã bỏ chữ số và tên, tự xóa sau 7 ngày.
- Khóa thiết bị, phiên đăng nhập chỉ lưu dạng băm. Cookie phiên là `__Host-`, `HttpOnly`, `Secure`, `SameSite=Lax`. API ghi chỉ nhận JSON cùng nguồn.
- AI chạy trên Cloudflare Workers AI. Phân tích Codex chỉ nhận nhóm ẩn danh, giờ, chiều tiền, danh mục, số lần duyệt; không nhận tên đối tác, ghi chú hay số tiền chính xác.
- Mỗi tài khoản có 20 lượt trợ lý AI và 3 lượt Codex mỗi ngày.
- Chi tiết: [Chính sách quyền riêng tư](https://sochi.annamlabs.com/privacy/), [Điều khoản](https://sochi.annamlabs.com/terms/).

## Kiến trúc

| Phần | Công nghệ |
| --- | --- |
| Trang tĩnh, trang giới thiệu | [Astro](https://astro.build) |
| Ứng dụng | React 19, [Astryx](https://github.com/meta/astryx) (theme trong `src/ui/sochiTheme.ts`), lucide-react |
| API | [Hono](https://hono.dev) trên Cloudflare Workers |
| Dữ liệu | Cloudflare D1 (SQLite), migration trong `migrations/` |
| AI | Cloudflare Workers AI; Codex CLI trong Cloudflare Containers (`codex/`) |
| Đăng nhập | Google OpenID Connect với PKCE, nonce, kiểm tra chữ ký (`jose`) |
| Phím tắt iOS | Mã nguồn [Cherri](https://cherrilang.org) trong `shortcut/`, tệp phát hành `public/SoChi.shortcut` |

```
iPhone (Phím tắt) ──POST /api/ingest + khóa thiết bị──┐
Trình duyệt (PWA) ──cookie phiên──────────────────────┤
                                                      ▼
                         Cloudflare Worker (Hono, worker/)
                          ├─ shared/parser.ts   đọc thông báo ngân hàng
                          ├─ shared/learning.ts phân loại, bộ nhớ, liên kết giao dịch
                          ├─ D1                 sổ, danh mục, ngân sách, bộ nhớ, phiên
                          ├─ Workers AI         trợ lý, gợi ý danh mục
                          └─ sochi-codex        phân tích theo yêu cầu (container)
```

Thư mục chính:

| Thư mục | Nội dung |
| --- | --- |
| `src/pages/` | Trang giới thiệu, `/app/`, `/privacy/`, `/terms/` |
| `src/ui/` | Giao diện React: tổng quan, sổ, lịch, báo cáo, ngân sách, bộ nhớ AI, kết nối |
| `src/story/` | Hiệu ứng trang giới thiệu |
| `worker/` | API: đăng nhập, nhận thông báo, Gmail, học phân loại, AI |
| `shared/` | Mã dùng chung cho trình duyệt và Worker: bộ đọc thông báo, mô hình báo cáo, bộ nhớ |
| `migrations/` | Lược đồ D1 theo thứ tự |
| `codex/` | Dịch vụ Codex CLI chạy trong container |
| `shortcut/` | Mã nguồn Phím tắt |
| `scripts/` | Thiết lập local, đóng gói và kiểm tra Phím tắt, chẩn đoán |
| `tests/` | Kiểm thử đơn vị, tích hợp D1 và giao diện Playwright |
| `public/` | Biểu tượng, icon app ngân hàng (`public/banks/<App Store id>.png`), ảnh hướng dẫn |

Thời gian ghi sổ dùng UTC+7. Màn hình tổng quan tính chênh lệch thu chi trong tháng, không cộng số dư các tài khoản.

## Chạy trên máy

Cần Node.js theo `.nvmrc` (24).

```bash
nvm use
npm ci
npm run dev
```

`npm run dev` tạo `wrangler.local.json` và `.dev.vars` (chứa `OWNER_KEY` ngẫu nhiên), build, chạy migration trên D1 local rồi phục vụ tại http://localhost:8787. Khi chưa đăng nhập, ứng dụng hiện bản mẫu. Để đăng nhập local, chọn **Đăng nhập bằng khóa quản trị** và dán `OWNER_KEY` trong `.dev.vars`. Bản local không gọi Workers AI và Codex. Sửa giao diện thì chạy lại `npm run build`; sửa `src/ui/sochiTheme.ts` thì chạy `npm run theme`.

## Tự triển khai lên Cloudflare

Cần tài khoản Cloudflare có Workers, D1, Workers AI; thêm Containers và Docker nếu dùng Codex.

1. Tạo D1 và sửa `wrangler.json`: `account_id`, `database_id`, `routes` (tên miền). Sửa `codex/wrangler.json` tương tự.

   ```bash
   npx wrangler d1 create sochi
   ```

2. Đổi tên miền trong `redirectUri` của `worker/sso.ts`, URL trong `shortcut/SoChi.cherri` và liên kết trong `src/`.
3. Đặt secret cho Worker:

   | Secret | Bắt buộc | Dùng để |
   | --- | --- | --- |
   | `OWNER_KEY` | có | 64 ký tự hex. Khóa quản trị, đồng thời là khóa ký luồng OAuth và băm phiên. Đổi khóa sẽ đăng xuất mọi phiên. |
   | `SSO_CLIENT_ID`, `SSO_CLIENT_SECRET` | để đăng nhập Google | OAuth client loại Web application, redirect URI `https://<tên miền>/api/auth/google/callback`. |
   | `SSO_OWNER_EMAIL` | để đăng nhập Google | Gmail của quản trị viên. Tài khoản này mở sổ gốc `owner`: không giới hạn AI và là sổ duy nhất dùng được Gmail. |
   | `MAIL_KEY` | cho Gmail | 64 ký tự hex, mã hóa refresh token Gmail. |
   | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | cho Gmail | OAuth client riêng có Gmail API, redirect URI `https://<tên miền>/api/gmail/callback`. |
   | `SHORTCUT_URL` | không | Liên kết iCloud của Phím tắt nếu muốn chia sẻ qua iCloud. |

   ```bash
   openssl rand -hex 32   # tạo OWNER_KEY hoặc MAIL_KEY
   npx wrangler secret put OWNER_KEY
   ```

4. Triển khai dịch vụ Codex (tùy chọn) trước Worker chính, rồi migration và Worker:

   ```bash
   npx wrangler deploy -c codex/wrangler.json
   npx wrangler d1 migrations apply sochi --remote
   npm run deploy
   ```

   Không dùng Codex thì xóa mục `services` trong `wrangler.json`.

5. Trong Google Cloud Console, màn hình xin quyền OAuth loại External cần link chính sách và điều khoản, sau đó chuyển Publishing status sang **In production**. Với `openid email`, Google không yêu cầu thẩm định.

Luôn áp dụng migration mới trước khi triển khai mã dùng cột mới. Bản sao lưu: `npx wrangler d1 export sochi --remote --output backup.sql`. Khi khôi phục, chuyển phần tạo bảng `users` lên trước các bảng tham chiếu tới nó.

### Gmail (tùy chọn, chỉ quản trị viên)

Quyền `gmail.readonly` là quyền bị hạn chế của Google, nên chỉ sổ `owner` dùng Gmail. Dùng một Gmail riêng nhận chuyển tiếp thư báo giao dịch, tạo nhãn SoChi và gắn tự động cho thư phù hợp. Trong Sổ Chi, thêm bộ lọc theo địa chỉ From và tiêu đề rồi kết nối Gmail. Cron chạy 5 phút một lần, tối đa 8 thư mới mỗi lần, lần đầu đọc khoảng 7 ngày. Ngắt kết nối sẽ xóa refresh token trong D1.

## API nhận thông báo

```bash
curl --fail-with-body https://sochi.annamlabs.com/api/ingest \
  -H "Authorization: Bearer $SOURCE_KEY" -H 'Content-Type: application/json' \
  --data '{"raw_text":"SOCHI_TEST"}'
```

`SOURCE_KEY` là khóa thiết bị tạo ở trang Kết nối. Dữ liệu JSON:

| Trường | Ý nghĩa |
| --- | --- |
| `raw_text` | Nội dung thông báo (tiêu đề, phụ đề, nội dung nối bằng xuống dòng). Bắt đầu bằng `SOCHI_TEST` để thử mà không ghi sổ. |
| `app` | Mã gói app gửi thông báo, dùng để nhận diện ngân hàng. |
| `version` | `"3"` cho Phím tắt bản 3. |
| `title`, `subtitle` | Tùy chọn. |
| `event_id` | Mã ổn định của sự kiện, nếu có, để chống ghi trùng khi gửi lại. |
| `received_at` | Thời điểm nhận, ISO 8601 có múi giờ. |

Phản hồi gồm `status` (posted, review, duplicate, merged, ignored) và mã `result` để chẩn đoán. Khoản chưa chắc chắn (thiếu ngân hàng, có thể trùng, chỉ có số dư) vào mục **Cần kiểm tra**.

## Phân loại và Bộ nhớ AI

- **Duyệt và ghi nhớ.** Trong Bộ nhớ AI, đặt tên đối tác, mục đích, danh mục cho một khoản đã ghi. Sau 3 lần duyệt nhất quán cho cùng nội dung và chiều tiền, Sổ Chi tự phân loại các khoản sau (đổi ngưỡng 2–10 hoặc tắt trong **Cách Sổ Chi học**). Số tiền lệch nhiều, giờ bất thường hay nhiều mục đích sẽ được hỏi lại.
- **Sửa và quên.** **Đối tác đã nhớ › Sửa** đổi tên, loại, mục đích, danh mục cho mọi giao dịch đã duyệt của đối tác đó. **Quên** gỡ mẫu; **Xóa bộ nhớ** gỡ toàn bộ. Giao dịch trong sổ luôn được giữ.
- **Từ điển gợi ý.** Ô **Gợi ý cho AI** của mỗi danh mục cũng là từ điển không dấu. Với nội dung "chuyen tien rau", Sổ Chi lấy phần sau "chuyen tien" để so khớp; cụm dài được ưu tiên ("rau cau dua" trước "rau").
- **Liên kết giao dịch** (chỉ gợi ý, không bao giờ tự duyệt):
  - tiền vào từ người bạn đã chuyển cho trong 60 ngày trước là trả lại;
  - tiền bạn bè chuyển trong 3 ngày sau một bữa ăn hay dịch vụ dùng chung là chia tiền;
  - từ 3 người cùng chuyển một số tiền là gom tiền chung;
  - chuyển đi đúng số vừa nhận trong 2 ngày là chuyển hộ.
- Bộ nhớ dùng tối đa 1.000 lần duyệt gần nhất trong 365 ngày. Chuyển nội bộ, khoản chưa đối soát và kết quả tự động không dùng để học.
- **Codex** (Nhờ Codex gợi ý, Phân tích với Codex) chạy theo yêu cầu, cách nhau ít nhất 30 giây. Mỗi lần khởi động Codex CLI trong container, gọi GPT-OSS 120B qua Workers AI rồi hủy container.

## Kiểm thử

```bash
npm run check          # TypeScript
npm test               # kiểm thử đơn vị
npm run build && npm run doctor
npm run dev            # cửa sổ khác: Worker + D1 local ở cổng 8787
npm run smoke          # tích hợp API và D1, gồm cách ly giữa hai tài khoản
npx playwright install chromium webkit
npm run ui             # giao diện ở nhiều độ rộng; WEBKIT=1 để chạy Safari
node tests/memory-ui.mjs
node tests/shortcut-ui.mjs
node tests/landing.mjs
uv run --with lzfse python scripts/check-shortcut.py public/SoChi.shortcut /tmp/sochi-fixtures.json
```

Các bài giao diện nhận biến `BASE` để đổi địa chỉ đích. `tests/online.mjs` dùng khóa thật của bản triển khai do bạn quản lý; không chạy trên hệ thống của người khác.

## Tài liệu khác

- [docs/research.md](docs/research.md): nghiên cứu thông báo ngân hàng, Phím tắt iOS và giới hạn.
- [docs/landing.md](docs/landing.md): thiết kế trang giới thiệu và tranh minh họa.

## Giấy phép

Phát hành theo [Apache License 2.0](LICENSE). Copyright 2026 MinhOmega.
