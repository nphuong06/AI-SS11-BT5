1. ## **Prompt tối ưu:**

**Prompt 1:**

Bạn là Senior Business Analyst và System Analyst.

Nhiệm vụ:

Từ yêu cầu thô sau:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy xây dựng đầy đủ tài liệu SRS cho module AI Product Recommendation.

Yêu cầu tài liệu gồm:

1\. Business Goal

2\. Scope

3\. Actors

4\. Preconditions

5\. Trigger

6\. Main Flow

7\. Alternative Flow

8\. Exception Flow

9\. Post Condition

10\. Functional Requirements

\- FR-ID

\- Description

\- Priority

11\. Non Functional Requirements

12\. Business Rules

13\. Data Dictionary

14\. Assumptions

15\. Acceptance Criteria

Viết theo chuẩn IEEE SRS.

**Prompt 2:**

**Từ tài liệu SRS vừa tạo hãy sinh Use Case Description đầy đủ**

**Bao gồm:**Use Case ID , Use Case Name, Goal, Primary Actor, Secondary Actor, Precondition, Trigger, Main Flow, Alternative Flow, Exception Flow, Postcondition, Business Rules, Special Requirement

**Prompt 3:**

Từ Use Case trên hãy sinh Functional Requirement Table

Mỗi FR gồm:FR-ID, Requirement, Priorit, Input, Output, Validation Rule, Business Rule, Related Use Case

**Prompt 4:**

**Sinh Data Dictionary.**

Mỗi trường gồm: Field Name, Description, Data Type, Length, Nullable, Validation, Example, Source, Target

**2\. AI trả lời:**

# **Software Requirements Specification (SRS)**

## **Module: AI Product Recommendation**

### **1\. Business Goal**

Xây dựng chức năng gợi ý sản phẩm liên quan khi người dùng xem chi tiết một sản phẩm, dựa trên lịch sử mua hàng (nếu có) nhằm cải thiện trải nghiệm mua sắm và tăng khả năng mua thêm sản phẩm.

## **2\. Scope**

**Module bao gồm các chức năng:**

* Phân tích sản phẩm đang xem.  
* Phân tích lịch sử mua hàng của người dùng.  
* Gợi ý danh sách sản phẩm liên quan.  
* Hỗ trợ gợi ý mặc định nếu người dùng chưa đăng nhập hoặc chưa có lịch sử mua hàng.

---

## **3\. Actors**

| Actor | Mô tả |
| ----- | ----- |
| **Customer** | **Người xem sản phẩm và nhận gợi ý** |
| **Recommendation Engine** | **Xử lý và sinh danh sách gợi ý** |
| **Product Service** | **Cung cấp thông tin sản phẩm** |

---

## **4\. Use Case Description**

### **Use Case ID**

**UC-01**

### **Use Case Name**

**Gợi ý sản phẩm liên quan**

### **Goal**

**Hiển thị danh sách sản phẩm phù hợp với người dùng khi xem một sản phẩm.**

### **Preconditions**

* **Người dùng đang xem trang chi tiết sản phẩm.**  
* **Sản phẩm tồn tại.**

### **Trigger**

**Người dùng mở trang chi tiết sản phẩm.**

### **Main Flow**

1. **Người dùng mở trang sản phẩm.**  
2. **Hệ thống lấy thông tin sản phẩm.**  
3. **Nếu người dùng đã đăng nhập, lấy lịch sử mua hàng.**  
4. **Hệ thống tìm các sản phẩm phù hợp.**  
5. **Hiển thị tối đa 5 sản phẩm gợi ý.**

### **Alternative Flow**

* **Người dùng chưa đăng nhập → Gợi ý theo cùng danh mục.**  
* **Người dùng chưa có lịch sử mua hàng → Gợi ý sản phẩm bán chạy.**

### **Exception Flow**

* **Sản phẩm không tồn tại → Hiển thị thông báo lỗi.**  
* **Không có sản phẩm phù hợp → Hiển thị danh sách rỗng.**

### **Postcondition**

**Danh sách sản phẩm gợi ý được hiển thị trên giao diện.**

---

## **5\. Functional Requirements**

| FR-ID | Requirement | Priority |
| ----- | ----- | ----- |
| **FR-01** | **Lấy thông tin sản phẩm đang xem** | **High** |
| **FR-02** | **Lấy lịch sử mua hàng của người dùng (nếu có)** | **High** |
| **FR-03** | **Tìm sản phẩm liên quan** | **High** |
| **FR-04** | **Loại bỏ sản phẩm đang xem khỏi danh sách gợi ý** | **Medium** |
| **FR-05** | **Hiển thị tối đa 5 sản phẩm gợi ý** | **Medium** |

---

## **6\. Non-Functional Requirements**

| ID | Yêu cầu |
| ----- | ----- |
| **NFR-01** | **Thời gian phản hồi ≤ 2 giây** |
| **NFR-02** | **Hệ thống hoạt động ổn định trong điều kiện bình thường** |
| **NFR-03** | **Chỉ hiển thị dữ liệu của người dùng đã đăng nhập** |
| **NFR-04** | **Giao diện dễ sử dụng và dễ đọc** |

---

## **7\. Business Rules**

| BR-ID | Quy tắc |
| ----- | ----- |
| **BR-01** | **Không gợi ý chính sản phẩm đang xem** |
| **BR-02** | **Chỉ gợi ý sản phẩm còn hoạt động (Active)** |
| **BR-03** | **Nếu không có lịch sử mua hàng thì gợi ý theo cùng danh mục** |
| **BR-04** | **Hiển thị tối đa 5 sản phẩm** |

---

## **8\. Data Dictionary**

### **User**

| Field | Data Type | Mô tả |
| ----- | ----- | ----- |
| **UserID** | **UUID** | **Mã người dùng** |
| **FullName** | **String** | **Họ tên** |

### **Product**

| Field | Data Type | Mô tả |
| ----- | ----- | ----- |
| **ProductID** | **UUID** | **Mã sản phẩm** |
| **ProductName** | **String** | **Tên sản phẩm** |
| **Category** | **String** | **Danh mục** |
| **Price** | **Decimal** | **Giá bán** |

### **PurchaseHistory**

| Field | Data Type | Mô tả |
| ----- | ----- | ----- |
| **UserID** | **UUID** | **Người mua** |
| **ProductID** | **UUID** | **Sản phẩm đã mua** |
| **PurchaseDate** | **Date** | **Ngày mua** |

### **RecommendedProduct**

| Field | Data Type | Mô tả |
| ----- | ----- | ----- |
| **ProductID** | **UUID** | **Sản phẩm được gợi ý** |
| **Score** | **Decimal** | **Điểm phù hợp** |

---

## **9\. Assumptions**

* Dữ liệu sản phẩm luôn tồn tại trong hệ thống.  
* Lịch sử mua hàng được lưu đầy đủ.  
* Mỗi lần gợi ý hiển thị tối đa 5 sản phẩm.

---

## **10\. Acceptance Criteria**

| AC-ID | Tiêu chí |
| ----- | ----- |
| **AC-01** | **Khi mở trang sản phẩm, hệ thống hiển thị danh sách gợi ý** |
| **AC-02** | **Danh sách không chứa sản phẩm đang xem** |
| **AC-03** | **Nếu chưa đăng nhập, hệ thống vẫn hiển thị gợi ý theo danh mục** |
| **AC-04** | **Nếu không có dữ liệu phù hợp, hệ thống không bị lỗi và trả về danh sách rỗng** |

**3\. Phân tích** 

## **1\. Phân tích & Thiết kế nghiệp vụ**

### **Mô tả nghiệp vụ**

Khách hàng chỉ đưa ra yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Từ yêu cầu này có thể xác định:

* Người dùng đang xem một sản phẩm  
* Hệ thống phân tích:  
  * sản phẩm hiện tại  
  * lịch sử mua hàng  
  * các sản phẩm liên quan  
* AI tạo danh sách đề xuất  
* Người dùng nhìn thấy danh sách sản phẩm gợi ý.

---

# **2\. Input / Output**

## **Input**

| Thành phần | Mô tả |
| ----- | ----- |
| **UserID** | **Người dùng đang đăng nhập** |
| ProductID | Sản phẩm đang xem |
| Purchase History | Lịch sử mua hàng |
| Product Catalog | Danh sách sản phẩm |

## **Output**

| Thành phần | Mô tả |
| ----- | ----- |
| Recommendation List | Danh sách sản phẩm gợi ý |
| Recommendation Score | Điểm phù hợp |
| Recommendation Reason | Lý do được gợi ý |

---

# **3\. Luồng xử lý**

User mở Product → Lấy Product hiện tại→ Lấy Purchase History →  AI Recommendation Engine → Tính điểm phù hợp → Trả danh sách gợi ý → Hiển thị cho User

