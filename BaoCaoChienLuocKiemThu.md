# Sáng tạo - Xây dựng chiến lược kiểm thử cho hệ thống Booking Service

## Phần 1 - Phân tích logic

### 1.1. Thách thức kiểm thử khi hệ thống có nhiều service giao tiếp với nhau

Hệ thống Booking Service gồm ba service chính (UserService, BookingService, NotificationService) giao tiếp qua API REST. Điều này tạo ra các thách thức kiểm thử sau:

**a) Phụ thuộc liên service (Inter-service Dependency)**

Mỗi service hoạt động độc lập nhưng luôn phụ thuộc vào dữ liệu và trạng thái của service khác. Ví dụ, BookingService cần gọi UserService để xác minh người dùng tồn tại trước khi tạo lịch hẹn, sau đó gọi NotificationService để gửi thông báo. Nếu một service thay đổi API (đổi tên field, thay đổi HTTP status code), các service phụ thuộc có thể bị lỗi mà không hề biết cho đến khi chạy thực tế.

**b) Tính không ổn định của môi trường kiểm thử (Environment Instability)**

Khi kiểm thử tích hợp, cần tất cả các service đều đang chạy và sẵn sàng. Nếu một service bị lỗi hoặc chưa deploy, toàn bộ chuỗi kiểm thử bị gián đoạn. Điều này khiến việc kiểm thử trở nên không ổn định và khó tái tạo.

**c) Quản lý dữ liệu kiểm thử (Test Data Management)**

Mỗi service có database riêng. Khi kiểm thử một luồng nghiệp vụ xuyên suốt (ví dụ: tạo user → đặt lịch → gửi thông báo), cần đảm bảo dữ liệu nhất quán giữa các database. Việc setup và cleanup dữ liệu kiểm thử trở nên phức tạp.

**d) Xử lý lỗi mạng và timeout (Network Failures & Latency)**

Giao tiếp qua REST API luôn tiềm ẩn rủi ro: timeout, connection refused, response chậm. Việc kiểm thử các kịch bản lỗi mạng (network failure scenarios) đòi hỏi công cụ và kỹ thuật mock phức tạp hơn so với kiểm thử đơn lẻ.

**e) Khó xác định nguyên nhân lỗi (Debugging Difficulty)**

Khi một test case thất bại trong luồng liên service, việc xác định lỗi nằm ở service nào rất khó khăn. Lỗi có thể đến từ logic nghiệp vụ, serialization/deserialization JSON, cấu hình API, hoặc vấn đề infrastructure.

### 1.2. Tại sao chỉ sử dụng Unit Test là chưa đủ

Unit Test kiểm thử từng đơn vị code (method, class) một cách cô lập bằng cách mock toàn bộ dependency. Tuy nhiên, Unit Test có các hạn chế sau:

- **Không phát hiện lỗi tích hợp:** Unit Test mock tất cả các dependency bên ngoài, nên không thể phát hiện lỗi khi các thành phần thực sự kết nối với nhau. Ví dụ, BookingService có thể pass mọi Unit Test nhưng lỗi khi gọi UserService thực tế vì format JSON không khớp.

- **Không kiểm tra được cấu hình:** Unit Test không kiểm tra được Spring configuration, bean wiring, database connection, hay API endpoint mapping. Một service có thể có logic đúng nhưng cấu hình sai.

- **Không phát hiện lỗi contract API:** Khi UserService thay đổi response format (ví dụ đổi field `userName` thành `username`), Unit Test của BookingService vẫn pass vì nó mock UserService response. Lỗi chỉ xuất hiện ở production.

- **Không kiểm tra luồng nghiệp vụ end-to-end:** Unit Test không thể kiểm tra luồng hoàn chỉnh: người dùng đăng nhập → đặt lịch → nhận thông báo. Các lỗi chỉ xuất hiện khi toàn bộ luồng chạy xuyên suốt.

### 1.3. Vai trò của Integration Test, API Test và End-to-End Test

**a) Integration Test**

Integration Test kiểm tra sự tương tác giữa các thành phần bên trong một service. Ví dụ:
- Kiểm tra Controller → Service → Repository hoạt động đúng khi kết nối database thật (H2 in-memory).
- Kiểm tra Spring context được khởi tạo đúng, các bean được inject chính xác.
- Sử dụng `@DataJpaTest` để kiểm tra tầng repository với database thật, `@WebMvcTest` để kiểm tra tầng controller với MockMvc.

Vai trò: Phát hiện lỗi cấu hình, lỗi kết nối database, lỗi mapping giữa các tầng trong cùng một service.

**b) API Test**

API Test kiểm tra giao tiếp giữa các service thông qua HTTP request/response thực tế. Ví dụ:
- Gửi request POST tạo booking đến BookingService và kiểm tra response trả về đúng format.
- Kiểm tra các trường hợp lỗi: gửi request thiếu field, sai kiểu dữ liệu, user không tồn tại.
- Sử dụng REST Assured hoặc MockMvc để gửi HTTP request và assert response.

Vai trò: Đảm bảo API contract giữa các service được duy trì, phát hiện lỗi serialization/deserialization, kiểm tra HTTP status code và error handling.

**c) End-to-End Test (E2E Test)**

E2E Test kiểm tra toàn bộ luồng nghiệp vụ từ đầu đến cuối với tất cả các service chạy thực tế. Ví dụ:
- Tạo user mới → Đặt lịch hẹn → Kiểm tra email thông báo được gửi.
- Kiểm tra luồng hủy lịch hẹn và thông báo đến user.

Vai trò: Đảm bảo toàn bộ hệ thống hoạt động đúng như kỳ vọng trong môi trường gần giống production, phát hiện lỗi chỉ xuất hiện khi tất cả service tương tác với nhau.

---

## Phần 2 - Thiết kế chiến lược kiểm thử

### 2.1. Mô hình Test Pyramid cho hệ thống Booking Service

```
        /\
       /  \        E2E Test (5-10%)
      /    \       Kiểm tra luồng nghiệp vụ xuyên suốt
     /------\
    /        \     Integration Test + API Test (20-30%)
   /          \    Kiểm tra tích hợp giữa các tầng và API contract
  /------------\
 /              \  Unit Test (60-70%)
/________________\ Kiểm tra logic nghiệp vụ từng method/class
```

**Tỷ lệ tương đối:**

| Loại Test | Tỷ lệ | Mục đích | Tốc độ |
|-----------|--------|----------|--------|
| Unit Test | 60-70% | Kiểm tra logic nghiệp vụ cô lập của từng class/method | Rất nhanh (ms) |
| Integration Test + API Test | 20-30% | Kiểm tra tương tác giữa các tầng và API contract | Trung bình (giây) |
| End-to-End Test | 5-10% | Kiểm tra luồng nghiệp vụ hoàn chỉnh | Chậm (phút) |

**Lý do chọn tỷ lệ này:**
- Unit Test chiếm đa số vì chạy nhanh, chi phí bảo trì thấp, dễ debug khi lỗi. Đây là nền tảng đảm bảo logic nghiệp vụ chính xác.
- Integration Test và API Test chiếm tỷ lệ vừa phải để đảm bảo các thành phần kết nối đúng mà không quá tốn thời gian chạy.
- E2E Test chiếm tỷ lệ nhỏ nhất vì chạy chậm, khó bảo trì, và dễ bị flaky (không ổn định). Chỉ tập trung vào các luồng nghiệp vụ quan trọng nhất.

### 2.2. Công cụ kiểm thử phù hợp

| Công cụ | Vai trò | Áp dụng cho |
|---------|---------|-------------|
| **JUnit 5** | Framework kiểm thử chính, cung cấp annotation `@Test`, `@BeforeEach`, `@ParameterizedTest` | Tất cả các loại test |
| **Mockito** | Mock các dependency để cô lập unit test. Sử dụng `@Mock`, `@InjectMocks`, `when().thenReturn()` | Unit Test |
| **AssertJ** | Thư viện assertion mạnh mẽ với cú pháp fluent: `assertThat(result).isEqualTo(expected)` | Tất cả các loại test |
| **Spring Boot Test** | Cung cấp `@SpringBootTest` để khởi tạo toàn bộ Spring context cho integration test | Integration Test, E2E Test |
| **@DataJpaTest** | Khởi tạo chỉ tầng JPA/Repository với H2 in-memory database, test nhanh hơn `@SpringBootTest` | Integration Test (Repository) |
| **@WebMvcTest** | Khởi tạo chỉ tầng Controller với MockMvc, không load toàn bộ context | Integration Test (Controller) |
| **REST Assured** | Gửi HTTP request thực tế đến API và assert response (status code, body, header) | API Test |
| **JaCoCo** | Đo code coverage (line coverage, branch coverage) và tạo báo cáo | Tất cả |

**Áp dụng cụ thể cho từng service:**

- **UserService:** Unit Test cho logic xác thực, `@DataJpaTest` cho repository, `@WebMvcTest` cho API endpoint.
- **BookingService:** Unit Test cho logic đặt lịch (kiểm tra xung đột thời gian, validation), `@WebMvcTest` cho controller, REST Assured cho API test giao tiếp với UserService.
- **NotificationService:** Unit Test cho logic gửi thông báo, Mock gửi email/SMS để tránh gửi thật trong test.

### 2.3. Sử dụng JaCoCo để đo coverage

**Cách sử dụng JaCoCo:**

JaCoCo được tích hợp vào build tool (Gradle) như một plugin. Khi chạy `./gradlew test jacocoTestReport`, JaCoCo sẽ:
1. Instrument bytecode của các class trong quá trình chạy test.
2. Thu thập dữ liệu về các dòng code và nhánh logic được thực thi.
3. Tạo báo cáo HTML/XML/CSV chi tiết.

Sử dụng `jacocoTestCoverageVerification` để thiết lập ngưỡng tối thiểu:
- Line coverage >= 80%
- Branch coverage >= 70%

Nếu coverage thấp hơn ngưỡng, build sẽ thất bại.

**Lý do cần thiết lập ngưỡng coverage tối thiểu:**

- **Duy trì chất lượng code theo thời gian:** Khi dự án phát triển và có nhiều developer cùng code, nếu không có ngưỡng bắt buộc, coverage sẽ giảm dần vì developer có thể bỏ qua việc viết test cho code mới.
- **Phát hiện code chưa được test:** Coverage thấp cho thấy có các đoạn logic chưa được kiểm tra, tiềm ẩn rủi ro lỗi.
- **Ngăn chặn regression:** Ngưỡng coverage đảm bảo mỗi lần thêm tính năng mới đều phải có test đi kèm, giảm khả năng phá vỡ chức năng cũ.
- **Tự động hóa quy trình đảm bảo chất lượng:** Tích hợp JaCoCo vào CI/CD giúp tự động kiểm tra coverage mà không cần review thủ công.

### 2.4. Kiểm thử giao tiếp giữa các service qua API

**Cách tiếp cận:**

**a) Contract Testing với API Test:**
- Mỗi service định nghĩa rõ API contract (request format, response format, status code).
- Viết API Test bằng REST Assured để kiểm tra contract được duy trì.
- Khi service provider thay đổi API, test sẽ fail ngay lập tức, phát hiện breaking change sớm.

**b) Mock External Service với MockRestServiceServer hoặc WireMock:**
- Khi test BookingService, mock response từ UserService và NotificationService.
- Kiểm tra BookingService xử lý đúng khi UserService trả về user hợp lệ, user không tồn tại, hoặc lỗi server.
- Kiểm tra BookingService xử lý đúng khi NotificationService trả về thành công hoặc thất bại.

**c) Integration Test với @SpringBootTest:**
- Khởi tạo Spring context đầy đủ.
- Sử dụng `TestRestTemplate` hoặc `WebTestClient` để gửi HTTP request đến API endpoint.
- Kiểm tra toàn bộ luồng từ Controller → Service → Repository.

**d) Kiểm thử kịch bản lỗi:**
- Service không phản hồi (timeout).
- Service trả về lỗi 500.
- Response format không đúng.
- Network connection bị từ chối.

### 2.5. Tự động chạy test trong quá trình build

**Cách triển khai:**

**a) Tích hợp test vào Gradle build lifecycle:**
- Task `test` được cấu hình mặc định trong Gradle và chạy tự động khi thực hiện `./gradlew build`.
- Mọi test phải pass trước khi build thành công. Nếu có test fail, build bị dừng ngay lập tức.

**b) JaCoCo coverage check trong build:**
- Thêm `jacocoTestCoverageVerification` vào sau task `test`.
- Build sẽ thất bại nếu coverage không đạt ngưỡng tối thiểu (80% line, 70% branch).
- Báo cáo coverage được tạo tự động sau mỗi lần build.

**c) Tích hợp vào CI/CD pipeline:**
- Mỗi khi developer push code lên repository, CI server (Jenkins, GitHub Actions, GitLab CI) tự động chạy `./gradlew build`.
- Pipeline bao gồm: Compile → Unit Test → Integration Test → JaCoCo Coverage Check → Build artifact.
- Kết quả test và coverage report được publish để team review.

**d) Lợi ích của tự động hóa:**
- **Phát hiện lỗi sớm:** Lỗi được phát hiện ngay khi code được push, không phải đợi đến giai đoạn QA thủ công.
- **Giảm kiểm thử thủ công:** Phần lớn kiểm thử regression được tự động hóa, QA chỉ cần tập trung vào exploratory testing.
- **Tăng tốc độ phát triển:** Developer tự tin merge code vì biết rằng test suite sẽ phát hiện regression.
- **Đảm bảo chất lượng đồng đều:** Mọi pull request đều trải qua cùng một bộ kiểm tra, không phụ thuộc vào kỹ năng hay sự cẩn thận của từng developer.
