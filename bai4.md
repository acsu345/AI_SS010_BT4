# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

## Prompt thiết kế

```text
=== VAI TRÒ ===
Bạn là một Software Architect & Site Reliability Engineer (SRE) chuyên về thiết kế hệ thống thương mại điện tử hiệu năng cao.

=== MỤC TIÊU ===
Sinh ra phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements) cho hệ thống Guai-api của Shop AI — một nền tảng thương mại điện tử với các module: Product Catalog, Cart, Checkout, Authentication (JWT + RBAC).

=== NGỮ CẢNH ===
- Hệ thống backend Java Spring Boot, kết nối MySQL 8.x là database chính.
- API phục vụ trung bình 10,000 requests/phút, dự kiến peak lên 50,000 requests/phút trong các đợt flash sale.
- Authentication sử dụng JWT access token (15 phút) + refresh token (7 ngày), lưu trong HttpOnly cookie.
- Hệ thống đang triển khai trên Kubernetes với 3 pods tối thiểu.

=== RÀNG BUỘC PHÂN TÍCH ===
Prompt phải yêu cầu AI phân tích và đưa ra chỉ tiêu kỹ thuật rõ ràng (có số liệu cụ thể) cho 3 khía cạnh sau:

1. **THỜI GIAN PHẢN HỒI (RESPONSE TIME)**
   - Endpoint tra cứu sản phẩm: /api/v1/products (GET), /api/v1/products/{id} (GET)
   - Yêu cầu: Phân biệt response time cho trường hợp cache hit vs cache miss. Đề xuất giải pháp caching (Redis/CDN). Đưa ra SLA cụ thể (percentile P95, P99).

2. **HIỆU SUẤT CSDL MYSQL (INDEXING)**
   - Các bảng chính: products (1M+ rows), orders, cart_items, users
   - Yêu cầu: Đề xuất chiến lược Indexing cụ thể cho từng bảng dựa trên các cột thường xuyên xuất hiện trong WHERE/JOIN/ORDER BY. Phân tích trade-off giữa read performance và write overhead.

3. **ĐỘ TRỄ & AN TOÀN BẢO MẬT CỦA JWT**
   - Luồng cấp phát token (login) và xác thực (mỗi request)
   - Yêu cầu: Đo độ trễ (latency) của JWT signing/verification. Đề xuất cơ chế bảo mật (token rotation, blacklist, refresh token rotation). Phân tích rủi ro bảo mật khi access token bị đánh cắp.

=== FORMAT ĐẦU RA ===
Trình bày dưới dạng bảng Markdown với các cột: Mã NFR, Khía cạnh, Chỉ tiêu kỹ thuật, Chi tiết triển khai, Phương pháp đo lường.
```

---

## Tài liệu NFR do AI sinh ra

| Mã NFR | Khía cạnh | Chỉ tiêu kỹ thuật | Chi tiết triển khai | Phương pháp đo lường |
|--------|-----------|-------------------|--------------------|----------------------|
| NFR-PERF-01 | Response Time — Product Listing (GET /api/v1/products) | P95 ≤ 200ms, P99 ≤ 500ms (cache hit). P95 ≤ 800ms, P99 ≤ 1500ms (cache miss). | Triển khai Redis cache với TTL = 5 phút cho danh sách sản phẩm. Cache key theo pattern: "products:page:{pageNo}:size:{pageSize}:sort:{sortBy}". Cache miss → query DB → ghi cache → response. | Sử dụng Micrometer + Prometheus để đo http_server_requests_seconds. Alert khi P95 > 300ms trong 5 phút. |
| NFR-PERF-02 | Response Time — Product Detail (GET /api/v1/products/{id}) | P95 ≤ 100ms, P99 ≤ 300ms (cache hit). P95 ≤ 300ms, P99 ≤ 600ms (cache miss). | Redis cache với key "product:{id}", TTL = 10 phút. Kết hợp CDN (CloudFront) cho ảnh sản phẩm. Cache-aside pattern: read → cache miss → load DB → set cache. | Distributed tracing với Jaeger. Đo thời gian từ lúc request đến lúc response tại API Gateway. |
| NFR-DB-01 | MySQL Indexing — Bảng products | Index trên các cột: (category_id, status) cho WHERE lọc danh mục; (name) FULLTEXT INDEX cho search; (created_at) cho sorting; (price, status) cho filter giá. | `CREATE INDEX idx_products_cat_status ON products(category_id, status); CREATE FULLTEXT INDEX idx_products_name ON products(name); CREATE INDEX idx_products_created ON products(created_at); CREATE INDEX idx_products_price_status ON products(price, status);` | Dùng EXPLAIN để verify query plan. Monitor slow_query_log (threshold > 200ms). Kiểm tra Index cardinality định kỳ. |
| NFR-DB-02 | MySQL Indexing — Bảng orders | Index trên các cột: (user_id, created_at) cho lịch sử đơn hàng; (order_status, created_at) cho dashboard admin; (id) PRIMARY. | `CREATE INDEX idx_orders_user_created ON orders(user_id, created_at); CREATE INDEX idx_orders_status_created ON orders(order_status, created_at);` | Trade-off: Mỗi index thêm ~10% overhead write. Ưu tiên read performance cho tính chất e-commerce (95% read / 5% write). |
| NFR-DB-03 | MySQL Indexing — Bảng cart_items | Index trên (user_id, product_id) cho composite unique; (session_id) cho guest cart. | `CREATE UNIQUE INDEX idx_cart_user_product ON cart_items(user_id, product_id); CREATE INDEX idx_cart_session ON cart_items(session_id);` | Monitor index usage thông qua performance_schema.table_io_waits_summary_by_index_usage. |
| NFR-JWT-01 | Độ trễ JWT — Signing (Login) | Thời gian ký JWT (RSA256) ≤ 5ms/token. | Sử dụng thư viện io.jsonwebtoken (jjwt) với RSA key pair (2048-bit). Cache private key trong memory. Pre-generate token pool nếu cần. | Micrometer @Timed annotation trên login endpoint. Đo riêng thời gian jwt.sign(). |
| NFR-JWT-02 | Độ trễ JWT — Verification (Mỗi request) | Thời gian xác thực JWT ≤ 3ms/token. | Cache public key (immutable). Sử dụng Jwts.parserBuilder() với parser singleton. Tránh parse JWT nhiều lần trong cùng một request chain. | Thêm custom metric jwt_verification_duration trong JwtAuthenticationFilter. |
| NFR-JWT-03 | Bảo mật JWT — Token Rotation | Refresh token chỉ sử dụng một lần (rotation). Khi dùng refresh token cũ → thu hồi toàn bộ family token. | Implement RefreshTokenRotationFilter: mỗi lần refresh, thu hồi refresh token cũ, cấp refresh token mới + access token mới. Lưu family_id trong DB để phát hiện token reuse. | Audit log tất cả sự kiện refresh. Alert khi phát hiện reuse (dấu hiệu token bị đánh cắp). |
| NFR-JWT-04 | Bảo mật JWT — Blacklist & Revocation | Access token hết hạn nhanh (15 phút) để giảm thiểu rủi ro. Khi logout → thêm access token vào Redis blacklist với TTL bằng thời gian còn lại của token. | Redis set với key "blacklist:jti:{tokenId}", TTL = exp - now. JwtAuthenticationFilter kiểm tra blacklist trước khi xác thực. | Monitor kích thước blacklist Redis. Đo latency overhead của Redis lookup (~1ms). |
| NFR-JWT-05 | An toàn — Chống đánh cắp token | Lưu access token trong HttpOnly cookie (không доступно cho JavaScript). Sử dụng CSRF token. Triển khai bind token với device fingerprint. | Device fingerprint: hash(user-agent + IP + deviceId) → embed vào JWT claim "device_fp". Xác thực device_fp tại JwtAuthenticationFilter. Nếu không khớp → yêu cầu đăng nhập lại. | Simulate tấn công XSS, CSRF. Kiểm tra cookie attribute thông qua security scan (OWASP ZAP). |
