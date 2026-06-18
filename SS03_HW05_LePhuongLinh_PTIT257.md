# Bài 5: Thiết kế Module AI Product Recommendation cho Shop AI

## 1. Phân tích và Thiết kế nghiệp vụ

### Mục tiêu

Khi người dùng đang xem một sản phẩm trên Shop AI, hệ thống sẽ tự động gợi ý các sản phẩm phù hợp dựa trên:

* Lịch sử mua hàng của người dùng.
* Danh mục sản phẩm đang xem.
* Các sản phẩm liên quan hoặc thường được mua cùng.
* Mức độ phổ biến của sản phẩm.

### Input

| Tên dữ liệu     | Kiểu dữ liệu | Mô tả                |
| --------------- | ------------ | -------------------- |
| userId          | Long         | Mã người dùng        |
| productId       | Long         | Mã sản phẩm đang xem |
| purchaseHistory | List<Order>  | Lịch sử mua hàng     |
| categoryId      | Long         | Danh mục sản phẩm    |

### Output

| Tên dữ liệu         | Kiểu dữ liệu  | Mô tả                        |
| ------------------- | ------------- | ---------------------------- |
| recommendations     | List<Product> | Danh sách sản phẩm gợi ý     |
| recommendationScore | Double        | Điểm đánh giá mức độ phù hợp |

### Luồng xử lý (ASCII Diagram)

```text id="8zndye"
User opens Product Detail
          |
          v
Get productId + userId
          |
          v
Load Purchase History
          |
          v
Find Related Products
(Category + Purchase History)
          |
          v
Calculate Recommendation Score
          |
          v
Sort Descending by Score
          |
          v
Return Top N Products
          |
          v
Display Recommendation List
```

---

## 2. Workflow Prompt cho Antigravity

### Prompt 1 - Phân tích Use Case

```text id="uhm53w"
Act as a Senior System Analyst.

Hãy phân tích module AI Product Recommendation của hệ thống Shop AI.

Yêu cầu:

- Xây dựng Use Case Description.
- Xác định Actor.
- Xác định Trigger.
- Mô tả Pre-condition.
- Mô tả Main Flow.
- Mô tả Alternative Flow.
- Mô tả Exception Flow.
- Mô tả Post-condition.

Bối cảnh:

Khi người dùng xem một sản phẩm, hệ thống tự động đề xuất các sản phẩm liên quan dựa trên:

1. Lịch sử mua hàng.
2. Danh mục sản phẩm.
3. Các sản phẩm thường được mua cùng.
4. Mức độ phổ biến.

Xuất kết quả theo định dạng SRS.
```

### Prompt 2 - Functional Requirements

```text id="g4kgx1"
Tiếp tục đóng vai Senior System Analyst.

Hãy xây dựng Functional Requirements cho module AI Product Recommendation.

Yêu cầu:

- FR ID.
- Requirement Name.
- Description.
- Input.
- Processing Logic.
- Output.
- Validation Rules.
- Exceptions.

Bao gồm:

FR-01: Lấy lịch sử mua hàng.

FR-02: Tìm sản phẩm liên quan.

FR-03: Tính Recommendation Score.

FR-04: Sắp xếp và trả về Top N sản phẩm.

FR-05: Xử lý trường hợp người dùng chưa có lịch sử mua hàng.
```

### Prompt 3 - Data Dictionary

```text id="0ysxzt"
Tiếp tục tạo Data Dictionary cho module AI Product Recommendation.

Bao gồm:

- userId
- productId
- categoryId
- purchaseHistory
- recommendationScore
- recommendedProducts
- createdAt

Mỗi trường cần:

- Field Name
- Data Type
- Description
- Constraint
- Example Value
```

---

## 3. Minh chứng thực tế (Text Log)

### Prompt chạy thử

```text id="jlwmnr"
Act as a Senior System Analyst.

Hãy xây dựng Use Case Description cho module AI Product Recommendation.

Bối cảnh:

Khi người dùng xem một sản phẩm, hệ thống sẽ tự động đề xuất các sản phẩm liên quan dựa trên:

- Lịch sử mua hàng.
- Danh mục sản phẩm.
- Các sản phẩm thường được mua cùng.
```

### Phản hồi của AI

```text id="hlgzwd"
Use Case Name:
AI Product Recommendation

Primary Actor:
Customer

Trigger:
Customer mở trang chi tiết sản phẩm.

Pre-condition:

- Người dùng đã đăng nhập.
- Sản phẩm tồn tại.
- Hệ thống có dữ liệu lịch sử mua hàng.

Main Flow:

1. Người dùng mở trang chi tiết sản phẩm.
2. Hệ thống lấy productId và userId.
3. Hệ thống truy vấn lịch sử mua hàng.
4. Hệ thống tìm các sản phẩm liên quan.
5. Hệ thống tính Recommendation Score.
6. Sắp xếp giảm dần theo điểm phù hợp.
7. Trả về Top N sản phẩm gợi ý.
8. Hiển thị danh sách sản phẩm đề xuất.

Alternative Flow:

Nếu người dùng chưa có lịch sử mua hàng:
- Hệ thống đề xuất sản phẩm phổ biến nhất.

Exception Flow:

- Product not found.
- Recommendation engine unavailable.
- User information invalid.

Post-condition:

Danh sách sản phẩm đề xuất được hiển thị thành công cho người dùng.
```

Kết quả trên cho thấy workflow prompt đã chuyển đổi thành công yêu cầu nghiệp vụ thô
thành các thành phần chuẩn của tài liệu SRS gồm Use Case, Functional Requirements và Data Dictionary.
