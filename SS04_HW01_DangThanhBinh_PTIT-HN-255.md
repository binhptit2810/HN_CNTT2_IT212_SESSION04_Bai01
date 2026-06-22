# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn

**Chọn: Phương án B**

---

## Phân tích tại sao phương án B là tối ưu nhất

Prompt B:

> "Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Phương án B là lựa chọn tối ưu nhất vì chứa đầy đủ **5 thành phần quan trọng của một Prompt chất lượng cao**:

### 1. Vai trò (Role)

Prompt xác định rõ:

> "Hãy đóng vai trò là một Java Senior Developer"

Điều này giúp AI tiếp cận bài toán dưới góc nhìn của một lập trình viên có kinh nghiệm, ưu tiên các nguyên tắc Clean Code, khả năng bảo trì và tính dễ đọc của mã nguồn.

### 2. Mục tiêu (Objective)

Prompt mô tả chính xác yêu cầu:

> "tái cấu trúc logic rẽ nhánh lồng nhau phức tạp thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"

AI biết chính xác kỹ thuật cần áp dụng thay vì tự suy đoán cách cải tiến mã nguồn.

### 3. Ngữ cảnh (Context)

Prompt đề cập trực tiếp đến:

> "class DiscountService"

và vấn đề là:

> "logic rẽ nhánh lồng nhau phức tạp"

Nhờ đó AI hiểu rõ bối cảnh của bài toán refactor và tập trung giải quyết đúng vấn đề.

### 4. Ràng buộc (Constraints)

Prompt đưa ra các ràng buộc rất quan trọng:

- Giữ nguyên logic nghiệp vụ.
- Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
- Sử dụng Java 11.

Những ràng buộc này giúp tránh việc AI vô tình thay đổi hành vi của chương trình hoặc sử dụng các tính năng không tương thích với môi trường yêu cầu.

### 5. Định dạng đầu ra (Output Format)

Prompt quy định rõ:

> "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Điều này giúp đầu ra nhất quán, dễ đọc và có thể sử dụng ngay.

---

## Phân tích lý do loại trừ phương án A

Prompt A:

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

#### Thiếu vai trò

Không xác định AI đóng vai trò gì nên cách tiếp cận có thể không nhất quán.

#### Mục tiêu quá mơ hồ

Khái niệm "đẹp hơn" mang tính chủ quan:

- Có thể đổi tên biến.
- Có thể tách hàm.
- Có thể dùng switch.
- Có thể dùng pattern khác.

AI không biết chắc phải chuyển sang guard clauses.

#### Không có ràng buộc

AI có thể:

- Thay đổi logic nghiệp vụ.
- Đổi kiểu dữ liệu.
- Tối ưu quá mức dẫn đến lỗi.

#### Không có định dạng đầu ra

Không đảm bảo AI trả về mã nguồn hoàn chỉnh hay chỉ đưa ra nhận xét.

### Kết luận

Prompt A quá chung chung, dễ tạo ra kết quả không đúng yêu cầu bài toán.

---

## Phân tích lý do loại trừ phương án C

Prompt C:

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

#### Sai hướng kỹ thuật

Yêu cầu đề bài là:

> sử dụng Guard Clauses (return sớm)

Trong khi Prompt C lại yêu cầu:

> sử dụng Stream API

Đây là hai mục tiêu hoàn toàn khác nhau.

#### Stream API không phù hợp

Stream API được thiết kế cho:

- Danh sách (List)
- Tập hợp dữ liệu (Collection)
- Xử lý dữ liệu theo luồng

Trong bài toán này chỉ là logic điều kiện đơn giản nên việc dùng Stream API là không cần thiết.

#### Nguy cơ làm giảm khả năng đọc hiểu

Việc cố gắng viết "ngắn gọn nhất có thể" có thể dẫn đến:

- Mã nguồn khó hiểu.
- Logic phức tạp hơn.
- Khó bảo trì.

Điều này trái với tinh thần Clean Code.

#### Có thể làm thay đổi nghiệp vụ

Prompt không yêu cầu:

- Giữ nguyên logic nghiệp vụ.
- Giữ nguyên kiểu dữ liệu.

Do đó AI có thể vô tình thay đổi hành vi chương trình.

### Kết luận

Prompt C tập trung vào độ ngắn của mã nguồn thay vì khả năng bảo trì và không đáp ứng yêu cầu Guard Clauses của đề bài.

---

## Kết luận cuối cùng

**Phương án B là lựa chọn tối ưu nhất** vì cung cấp đầy đủ 5 thành phần của một Prompt hiệu quả:

| Thành phần                       | Có trong B |
| -------------------------------- | ---------- |
| Vai trò (Role)                   | ✔          |
| Mục tiêu (Objective)             | ✔          |
| Ngữ cảnh (Context)               | ✔          |
| Ràng buộc (Constraints)          | ✔          |
| Định dạng đầu ra (Output Format) | ✔          |

Trong khi đó:

- **Phương án A** quá mơ hồ, thiếu định hướng.
- **Phương án C** sử dụng kỹ thuật không phù hợp, có nguy cơ làm sai yêu cầu và thay đổi logic nghiệp vụ.

**=> Đáp án đúng: B.**
