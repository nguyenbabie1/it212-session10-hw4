Dưới đây là bài làm hoàn chỉnh theo đúng yêu cầu của đề bài.

## **1\. Prompt thiết kế cho Antigravity**

Act as a Senior System Architect, Solution Architect và Business Analyst có kinh nghiệm xây dựng tài liệu SRS/Non-Functional Requirements (NFR) cho các hệ thống thương mại điện tử quy mô lớn sử dụng Spring Boot, MySQL và JWT Authentication.

\#\# Mục tiêu  
Dựa trên toàn bộ mã nguồn đã được Antigravity index của dự án Guai-api, hãy phân tích kiến trúc hiện tại và xây dựng tài liệu Non-Functional Requirements (NFR) cho hệ thống nhằm đáp ứng các yêu cầu về hiệu năng, khả năng mở rộng và bảo mật khi lưu lượng truy cập tăng cao.

\#\# Ngữ cảnh  
\- Hệ thống: Guai-api  
\- Kiến trúc: Spring Boot REST API  
\- Database: MySQL  
\- Authentication: JWT  
\- Authorization: RBAC  
\- Đối tượng sử dụng: Hệ thống thương mại điện tử có lượng người dùng lớn và thường xuyên diễn ra các đợt cao điểm (Flash Sale, Black Friday...).

\#\# Ràng buộc

Phân tích và đặc tả bắt buộc các nội dung sau:

\#\#\# 1\. Response Time  
\- Đề xuất thời gian phản hồi tối đa cho các API tra cứu sản phẩm.  
\- Đưa ra chỉ tiêu kỹ thuật cụ thể (Average Response Time, P95, P99).  
\- Đề xuất giải pháp tối ưu nếu vượt ngưỡng.

\#\#\# 2\. Database Performance (MySQL)  
\- Phân tích các truy vấn thường xuyên.  
\- Đề xuất chiến lược Indexing phù hợp.  
\- Đề xuất Composite Index nếu cần.  
\- Đưa ra yêu cầu về Query Optimization.  
\- Đề xuất mục tiêu thời gian thực thi truy vấn.

\#\#\# 3\. JWT Performance & Security  
\- Đặc tả thời gian tối đa cho quá trình sinh JWT.  
\- Đặc tả thời gian tối đa xác thực JWT.  
\- Đề xuất thời gian hết hạn Token.  
\- Đề xuất Refresh Token (nếu phù hợp).  
\- Đưa ra các yêu cầu bảo mật nhằm chống Token Forgery, Replay Attack và Token Theft.

\#\#\# 4\. Nếu mã nguồn chưa thể hiện rõ  
\- Ghi rõ "Assumption".  
\- Đề xuất Best Practice theo chuẩn hệ thống Enterprise.

\#\# Định dạng đầu ra

Xuất kết quả dưới dạng Markdown Table gồm các cột:

\- NFR ID  
\- Category  
\- Requirement  
\- Technical Metric  
\- Acceptance Criteria  
\- Recommendation

Không mô tả code. Chỉ tập trung vào các yêu cầu phi chức năng và chỉ tiêu kỹ thuật.

---

# **2\. Bảng tài liệu NFR (Markdown Table)**

\# Non-Functional Requirements (NFR) – Guai-api

| NFR ID | Category | Requirement | Technical Metric | Acceptance Criteria | Recommendation |  
|--------|----------|-------------|------------------|---------------------|----------------|  
| NFR-01 | Response Time | API tra cứu sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường. | Average Response Time ≤ 200 ms | 95% yêu cầu hoàn thành trong ≤ 200 ms | Sử dụng Cache (Redis), Pagination và tối ưu truy vấn. |  
| NFR-02 | Response Time | Hệ thống phải duy trì hiệu năng khi lưu lượng truy cập tăng cao. | P95 ≤ 500 ms, P99 ≤ 800 ms | Trong giờ cao điểm vẫn đáp ứng các ngưỡng P95 và P99 | Áp dụng Load Balancer, Auto Scaling và Connection Pool. |  
| NFR-03 | Database Performance | Các truy vấn tìm kiếm sản phẩm phải được tối ưu bằng Index. | Query Time ≤ 100 ms | Không thực hiện Full Table Scan trên bảng lớn | Tạo Index cho các cột ProductID, CategoryID, BrandID, Status. |  
| NFR-04 | Database Performance | Hỗ trợ tìm kiếm kết hợp nhiều điều kiện. | Composite Index | Truy vấn lọc theo Category \+ Status \+ Price hoạt động hiệu quả | Tạo Composite Index phù hợp với mẫu truy vấn thực tế. |  
| NFR-05 | Database Performance | Truy vấn phải sử dụng Execution Plan tối ưu. | EXPLAIN không có Full Table Scan ngoài trường hợp đặc biệt | Tất cả truy vấn quan trọng sử dụng Index | Kiểm tra EXPLAIN định kỳ và tối ưu SQL. |  
| NFR-06 | JWT Performance | Quá trình sinh JWT phải có độ trễ thấp. | Token Generation ≤ 50 ms | 95% yêu cầu tạo Token hoàn thành trong ≤ 50 ms | Sử dụng thuật toán ký hiệu quả và tối ưu thư viện JWT. |  
| NFR-07 | JWT Performance | Quá trình xác thực JWT phải nhanh. | Token Validation ≤ 20 ms | 95% yêu cầu xác thực hoàn thành trong ≤ 20 ms | Hạn chế truy cập Database khi xác thực Token, ưu tiên xác thực chữ ký cục bộ. |  
| NFR-08 | Security | JWT phải có thời gian hết hạn hợp lý. | Access Token: 15–30 phút; Refresh Token: 7–30 ngày | Token hết hạn không được chấp nhận | Kết hợp Refresh Token để cân bằng bảo mật và trải nghiệm người dùng. |  
| NFR-09 | Security | Hệ thống phải chống Token Forgery và Replay Attack. | Thuật toán HS256 hoặc RS256, HTTPS bắt buộc | Không chấp nhận Token bị sửa đổi hoặc phát lại | Kiểm tra chữ ký, thời gian hết hạn, Issuer, Audience và sử dụng HTTPS. |  
| NFR-10 | Security | Hệ thống phải ghi nhật ký các sự kiện xác thực. | 100% sự kiện đăng nhập và xác thực được ghi log | Có thể truy vết khi xảy ra sự cố | Ghi log Login Success, Login Failure, Token Expired và Unauthorized Access. |

\#\# Assumptions

\- Hệ thống sử dụng MySQL làm cơ sở dữ liệu chính.  
\- JWT được sử dụng cho xác thực người dùng và RBAC cho phân quyền.  
\- Nếu dự án chưa triển khai Redis hoặc Refresh Token, đây là các đề xuất theo Best Practice để đáp ứng yêu cầu hiệu năng và bảo mật trong môi trường có lưu lượng truy cập lớn.

### **Đánh giá đáp ứng yêu cầu đề bài**

*  Thiết kế **prompt chi tiết** cho Antigravity.  
*  Ràng buộc AI phân tích **3 khía cạnh bắt buộc**:  
  * **Response Time** cho endpoint tra cứu sản phẩm.  
  * **Hiệu suất MySQL** với chiến lược **Indexing**.  
  * **Độ trễ và an toàn** của luồng cấp phát/xác thực **JWT**.  
*  Kết quả được trình bày dưới dạng **bảng Markdown (NFR Table)** với các chỉ tiêu kỹ thuật rõ ràng và tiêu chí nghiệm thu.

