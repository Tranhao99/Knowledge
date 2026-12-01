# 9 câu hỏi vấn đáp: Spring Security + OAuth2 JWT + Redis

## Câu 1: Tạo JWT khi đăng nhập
**Câu hỏi**: Trong dự án E-Commerce của bạn, khi ngưòi dùng đăng nhập thành công, hệ thống tạo ra JWT như thế nào? Cụ thể:
- Token chứa những thông tin (claims) nào, và vì sao bạn chọn những claims đó?
- Bạn dùng thuật toán ký nào (HS256 hay RS256) và vì sao?
- Thời gian sống (expiration) của access token bạn đặt là bao lâu, dựa trên lý do gì?

**Trả lời**:
- **Claims**: dùng claim chuẩn `sub` (username), `iat`, `exp`, `jti` (UUID định dạng riêng cho từng token) và `roles`
  + Claim chuẩn giúp tương thích thư viện và các service khác
  + `jti` cho phép thu hồi từng token
- **Thuật toán**: HS256 phù hợp monolith vì chỉ cần 1 ứng dụng vừa ký vừa verify
  + Secret phải dài từ 256 bit trở lên, lấy từ biến môi trường
  + Khi tách microservice nên chuyển sang RS256
- **Thời gian sống**: 15 phút để cửa sổ rủi ro bị lộ nhỏ, đổi lại khi cần refresh token đi kèm.
- **Đánh đổi** của `roles` trong token: Phân quyền không cân query DB, nhưng đổi quyền sẽ không có hiệu lực ngay cho đến khi token hết hạn.

## Câu 2: Thu hồi token
**Câu hỏi**: Giả sử có 2 tình huống thực tế trong shop của bạn:
1. Người dùng bấm đăng xuất. Access token của họ vẫn còn 10 phút hạn
2. Admin khóa tài khoản của 1 user mua hàng, hoặc đổi quyền từ `ADMIN` xuống `USER`

Bạn hãy trả lời theo dự án của mình:
- Ở mỗi tình huống, hệ thống làm gì để token cũ không còn dùng được?
- Redis lưu key và value gì (ví dụ `blacklist:{jti}` hay `user:{id}:...`?
- TTL đặt bao nhiêu và dựa trên lý do gì?
- Mỗi request đến, filter của bạn kiểm tra Redis ở bước nào trong chuỗi xử lý?

**Trả lời**
- **Logout**: lưu `blacklist:{jti}`, value đơn giản như `"1"`, TTL = `exp - now` để key tự xóa khi token hết hạn
- **Khóa tài khoản / đổi quyền**: Đổi trạng thái trong DB và ghi `user:revoked-before:{id} = timestamp`
  + TTL bằng thời gian sống tối đa của accessToken (15 phút)
  + Filter từ chối mọi token có `iat` nhỏ hơn mốc này, không cần biết user có bao nhiêu token
  + Không blacklist username vĩnh viễn, vì sẽ xóa luôn lần đăng nhập mới sau khi mở khóa
- **Vị trí kiểm tra**: ngay bước verify token trong `SecurityFilterChain`, trước khi vào controller
- **Khi Redis lỗi**:
  + Fail-closed cho thao tác nhạy cảm như thanh toán
  + Fail-open kèm cảnh báo cho API đọc ít nhạy cảm
 
## Câu 3: Refresh token
**Câu hỏi**: Access tokn chỉ sống trong 15 phút, vậy khi hết hạn người dùng đang thanh toán dở thì không thể bắt đăng nhập lại. Trong dự án của bạn, refesh token hoạt động thế nào?
- Refresh token được lưu ở đâu (DB, Redis, cookie, localStorage phía client) và vì sao chọn chỗ đó?
- Thời gian sống của refresh token là bao lâu?
- Khi client gọi refresh, bạn có cấp luôn refresh token mới (rotation) và vô hiệu hóa cái cũ không? Nếu chưa bạn nghĩ rủi ro là gì?

**Trả lời**
- **Nơi lưu**: cookie `HttpOnly` để javascript không đọc được, chống XSS. Thêm các thuộc tính:
  + `Secure`
  + `Samesite=Strict/Lax`
  + `Path=/auth/refresh`
- **Thời gian sống**: 30 ngày là dài, nên kết hợp rotation
- **Rotation**: mỗi lần refresh cấp token mới, vô hiệu hóa token cũ, trình duyệt gửi đè qua `Set-Cookie`
  + Lo ngại tốn bộ nhớ Redis là lo nhầm: ghi đè theo key `refresh:{userId}:{deviceId}` nên số key chỉ theo số key thiết bị
  + Thuộc tính cookie (name, domain, path) phải khớp giữa các lần set, nếu không trình duyệt sẽ giữ 2 cookie
- **Không rotation**: tokn bị trộm dùng đủ 30 ngày mà không bị phát hiện
- **Lưu redis**: chỉ lưu hash hoặc `jti`, không lưu token thô


## Câu 4; Phân quyền
**Câu hỏi**: Dự án E-Commerce có ít nhất 2 vai trò, ví dụ `USER` và `ADMIN` (có thể thêm `SELLER`). Phần phân quyền bạn cấu hình như thế nào?
- Bạn dùng cách nào để chặn truy cập: cấu hình URL trong `SecurityFilterChain` (`requestMatchers(...).hasRole(...)`), hay annotation `@PreAuthorize` trên method, hay cả 2? Vì sao chọn cách đó?
- Với 1 API như `GET /orders/{id}`, user A không dược xem đơn hàng của user B dù cả 2 đều có role `USER`. Bạn xử lý chuyển này ở đâu và bằng cách nào?

**Trả lời**
- **URL-based** (`requestMatchers(...).hasRole(...)`): dùng cho phân quyền thô theo role, vì cấu hình tập trung ở 1 chỗ, dễ quan sát.
  + Kết thúc bằng `anyRequest().authenticated()` hoặc `denyAll()` để không endpoint nào lọt
  + **Chặn sớm hơn** không đồng nghĩa "an toàn hơn", độ an toàn phụ thuọc việc có bị sót hay không
- `@PreAuthorize`: dùng cho quy tắc chi tiết, đặt ở tầng service
  + Phải bật `@EnableMethodSecurity`, nếu không annotation không có tác dụng và không báo lỗi
  + `@PostAuthorize` chỉ nên dùng cho thao tác đọc
- Quyền sở hữu (chống IDOR):
  + Truy vấn `findByIdAndUserId(id, curentUserId)`
  + User hiện tại lấy từ `SecurityContext`/JWT, không lấy từ tham số client
  + Không thuộc user thì trả `404` để không lộ đơn có tồn tại
  + ADMIN là ngoại lệ
  + Id đơn hàng nên là UUID thay vì số tự tăng
 
## Câu 5: Luồng xác thực và roles
**Câu hỏi**: Trong luồng xác thực, khi một request mang JWT đến, bạn nói đã verify token vfa check Redis ngay trong `SecurityFilterChain`. Hãy mô tả chi tiết thứ tự các bước từ lúc request vào đến lúc controller được gọi:
- Bạn cấu hình `oauth2ResourceServer().jwt()` với `JwtDecoder` mặc định, hay có `JwtDecoder` tùy chỉnh? Phần check Redis (blacklist `jti`) nằm ở đâu: trong `OAuth2Tokenvalidator`, trong một custom filter, hay chỗ khác?
- Sau khi verify xong, thông tin roles từ claim được chuyển thành `GrantedAuthority` bằng cách nào (`JwtAuthenticationConverter`)? Bạn có cấu hình prefix `ROLE_` hay `SCOPE_` không và vì sao?

**Trả lời**
- Thứ tự:
  1. Request vào `SecurityFilterChain`
  2. `JwtDecoder` verify chữ ký và hạn dùng
  3. Kiểm tra `jti` trong Redis
  4. `JwtAuthenticationConverter` chuyển claim thành `GrantedAuthority`
  5. `authorizeHttpRequests` kiểm tra quyền
  6. Controller được gọi
- Check Redis: verify chữ ký trước rồi mới tra Redis, để token rác không làm quá tải Redis
  + Nên đặt trong `OAuth2TokenValidator<Jwt>` gắn vào `NimbusJwtDecoder`, kết hợp `JwtValidators.createDefault()`, cho gọn và dễ test
- Chuyển roles: mặc định Spring đọc claim `scope` với prefix `SCOPE_`. Với claim `roles` tùy chỉnh cần cấu hình:
- Lý do cần `ROLE_`: `hasRole("ADMIN")` thực chất tìm authority `ROLE_ADMIN`
  + Tránh thêm prefix hai lần thành `ROLE_ROLE_ADMIN`
 
## Câu 6: Mật khẩu và chống dò mật khẩu
**Câu hỏi**: Dự án của bạn có đăng nhập bằng tài khoản mật khẩu. Hãy mô tả phần lưu và kiểm tra mật khẩu, cũng như chống tấn công dò mật khẩu:
  + Mật khẩu lưu trong DB bằng gì (`BcryptPasswordEncoder`), hash khác, hay chưa mã hóa? Vì sao không dùng MD5/SHA256 thuần?
  + Kẻ tấn công thử hàng nghìn mật khẩu vào một tài khoản (brute force) hoặc một mật khẩu phổ biến vào hàng nghìn tài khoản (cretential stuffing), dự án của bạn có cơ chế gì để chặn (rate limit, khóa tạm tài khoản, CAPTCHA)? Nếu chưa có, bạn, thiết kế thế nào, và Redis giúp được gì?

**Trả lời**:
- **Lưu mật khẩu**: Bcrypt, nên dùng qua `DelegatingPasswordEncoder` để dễ nâng cấp thuật toán sau này.
  + MD5/SHA-256 quá nhanh nên dễ bị dò hàng tỷ lần mỗi giây
  + Bcrypt có cost factor điều chỉnh được và salt tự sinh (lưu ngay trong chuỗi hash)
- **Giới hạn của Bcrypt**: chỉ chống tấn công offline khi DB bị lộ
  + Không thay thế rate limit cho tấn công offline
  + Mỗi lần verify tốn CPU, có thể lợi dụng để DoS
- **Thiết kế chống tấn công brute force và credential stuffing với Redis**
  + Dùng `INCR` + `EXPIRE` đếm lần sai theo cả username và IP
  + Kiểm tra bộ đếm trước khi gọi Bcrypt
  + Vượt ngưỡng thì khóa tạm với TTL tăng dần, không khóa vĩnh viễn (tránh kẻ xấu cố tình xóa tài khoản của nạn nhân)
  + Thông báo lỗi chung chung, chống user enumeration
  + Thêm CAPTCHA, 2FA, rate limit ở gateway/WAF
  + Nếu sau proxy, chỉ tin `X-Forwarded-For` từ proxy đáng tin

## Câu 7: CORS và CSRF
**Câu hỏi**: Dự án E-Commerce có các API công khai và các API cần đăng nhập, được gọi từ front-end (ví dụ React chạy từ domain khác). Phần CORS và CSRF bạn cấu hình như thế nào?
- Bạn có cấu hình CORS không? `allowedOrigins` đặt giá trị gì, có dùng `*` không, và nếu cần gửi cookie refresh token (`credentials`) thì `*` có dùng được không? Vì sao?
- Bạn đang `csrf().disable()` hay để bật? Với kiến trúc JWT trong header `Authorization` cho API, vì sao nhiều dự án tắt CSRF được? Còn endpoint `/auth/refresh` dùng cookie khi lập luận đó còn đúng không?

**Trả lời**:
- CORS: `allowedOrigins` đặt origin cụ thể frontend
  + Có `allowCredentials(true)` thì không dùng được `*`: trình duyệt từ chối và Spring ném lỗi, vì nếu không bất kỳ site nào cũng gọi API bằng cookie của người dùng
  + Frontend phải goij với `credentials: 'include'` hoặc `withCredentials: true`
  + CORS chỉ là cơ chế của trình duyệt, không chặn Postman hay curl
- CSRF với API Bearer token: tắt được, vì trình duyệt không tự gắn header `Authorization`. Điều kiện là xác thực không dựa vào cookie
- CSRF với `/auth/refresh/ (dùng cookie): lập luận trên không còn đúng nguyên vẹn, cần bảo vệ bằng:
  + `SameSite`, `Sercure`, `Path` hẹp
  + Chỉ nhận `POST`
  + Kiểm tra `Origin`/`Referer` hoặc yêu cầu custom header
 
## Câu 8: Xử lý sự cố nghi lộ token
**Câu hỏi**: Giả sử một sự cố thực tế: một khách hàng báo tài khoản của họ bị người lạ đặt đơn hàng và bạ nghi ngờ access token hoặc refresh token của họ bị lộ
- Bạn sẽ làm những bước nào, theo thứ tự, để chặn kẻ tấn công ngay lập tức (thu hòi token, đổi mật khẩu, ...)? Với thiết kế hiện tại của dự án (blacklist theo token, refresh token không rotation), bạn thu hồi được toàn bộ phiên của user đó không?
- Làm sao bạn điều tra được token bị lộ từ đâu (log gì, thông tin gì cần ghi lại)? Và bạn sẽ thay đổi thiết kế nào để lần sau xử lý số cố này dễ hơn?

**Trả lời**:
- Thứ tự xử lý:
  1. Chặn ngay: khóa tạm tài khoản, ghi mốc `revoked-before`, xóa mọi refresh token của user
  2. Vô hiệu mật khẩu cũ, buộc reset bằng link một lần, hết hạn ngắn. Không gửi mật khẩu mặc định qua email/SMS
  3. Rà soát và tạm giữ đơn bất thường, hỗ trợ hoàn tiền
  4. Kiểm tra email, SDT, địa chỉ, thẻ có bị đổi không
  5. Điều tra nguyên nhân
- **Thiết kế hiện tại**: blacklist theo từng token chỉ chặn được token bạn biết, chưa chắc thu hồi toàn bộ. Nên thu hồi theo user
- **Log điều tra**:
  + Sự kiện: đăng nhập, refresh, logout, đổi thông tin, đặt hàng
  + Kèm: `userId`, `jti`, IP, User-Agent, thời gian
  + Tuyệt đối không ghi token thô hay mật khẩu
- **Cải thiện thiết kế**:
  + Rotation kèm reuse detection
  + Danh sách phiên theo thiết bị và chức năng logout all
  + Email cảnh báo thiết bị lạ
  + Step-up authentication cho hành động nhạy cảm và 2FA
 
## Câu 9: Tách microservice
**Câu hỏi**: Giả sử dự án phát triển, bạn phải tách thành microservice (Auth, Order, Payment, Product) và các service đều cần xác thực request. Bạn thiết kế thế nào để vẫn kiểm tra được blacklist/thu hồi token mà không làm mọi request đều gọi Auth Service?
- Mỗi Service tự verify JWT thế nào (HS256 hiện tại hay RS256 + JWTS)? Blacklist trong Redis được dùng chung ra sao, ai ghi, ai đọc?
- Request đi từ client qua API Gateway rồi đến các service: bạn xác thực ở Gateway, ở từng service, hay cả hai? Vì sao? và khi Order Service gọi sang Payment Service, token của ai được dùng?

**Trả lời**
- **Verify JWT**: RS256, private key chỉ ở Auth Service, các service verify qua JWTS (`jwt-set-uri`, có `kid`) nên xoay key không phải deploy lại
- **Blacklist dùng chung**: một Redis, nhưng chỉ AuthService được ghi, các service khác chỉ đọc (Redis ACL)
  + Cần replica/Sentinel và quyết định fail-open hay fail-closed
  + Có thể giảm tải bằng cache cục bộ vài giây hoặc phát sự kiện thu hồi
- **Xác thực ở đâu**: cả hai tầng:
  + Gateway: verify, check blacklist, rate limit, phân quyền thô theo route
  + Từng service: vẫn verify lại theo zero trust và tự phân quyền nghiệp vụ
- **Service-to-Service**:
  + Token riêng của service (client credentials, least privilege), kèm thông tin user khi cần
  + Hoặc chuyển tiếp token user để biết ai đang thực hiện
  + Thêm mTLS giữa các service
- **Thanh toán**: Payment nên tự kiểm tra lại blacklist, không chỉ kết quả gateway
  
