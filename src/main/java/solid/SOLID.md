# 🔰 Hướng Dẫn Áp Dụng Nguyên Tắc SOLID

---

## 1. Xác định mục tiêu áp dụng SOLID

Trước khi áp dụng **SOLID**, hãy tự trả lời:

- 🧩 **Dự án có mở rộng trong tương lai không?**
- 🛠 **Có bao nhiêu người cùng làm việc trong codebase?**
- 🔄 **Code có cần dễ test, dễ thay đổi, dễ bảo trì?**

➡️ Nếu câu trả lời là **có**, hãy tuân thủ **SOLID** càng sớm càng tốt để tiết kiệm chi phí dài hạn.

---

## 2. Hiểu rõ từng nguyên tắc SOLID và thời điểm áp dụng

### **S – Single Responsibility Principle (SRP)**

- Áp dụng khi **một class đang làm quá nhiều việc** hoặc phải sửa đổi vì nhiều lý do khác nhau.
- **Giải pháp:** Tách thành nhiều class nhỏ, mỗi class **chỉ phụ trách một nhiệm vụ duy nhất**.

### **O – Open/Closed Principle (OCP)**

- Áp dụng khi cần **thêm tính năng mới** nhưng **không muốn sửa code cũ**.
- **Giải pháp:** Thiết kế code **mở rộng qua kế thừa hoặc interface**, không sửa lại logic hiện tại.

### **L – Liskov Substitution Principle (LSP)**

- Áp dụng khi sử dụng **kế thừa** hoặc **đa hình**.
- **Giải pháp:** Đảm bảo class con **có thể thay thế class cha** mà không thay đổi hành vi chương trình.

### **I – Interface Segregation Principle (ISP)**

- Áp dụng khi interface **quá lớn** chứa nhiều phương thức không cần thiết cho tất cả class.
- **Giải pháp:** Chia nhỏ interface, để mỗi class **chỉ implement những gì cần thiết**.

### **D – Dependency Inversion Principle (DIP)**

- Áp dụng khi muốn **tách rời các tầng** như Controller, Service, Repository.
- **Giải pháp:** Code nên **phụ thuộc vào abstraction (interface)** thay vì class cụ thể.

---

## 3. Cách áp dụng SOLID trong quá trình phát triển

### ✳️ Bước 1: Khi viết code mới hoặc refactor

- **Câu hỏi:** Class này có **hơn một lý do** để thay đổi không?
    - Nếu có → Tách theo **SRP**
- **Câu hỏi:** Nếu khách hàng thêm yêu cầu mới, tôi có phải **sửa class cũ** không?
    - Nếu có → Thiết kế lại theo **OCP**

### ✳️ Bước 2: Khi thiết kế kiến trúc hệ thống

- Sử dụng **Interface** + **Dependency Injection** để:
    - Giảm phụ thuộc giữa các module (**DIP**)
    - Dễ viết unit test với mock class
    - Chia nhỏ interface cho từng use case (**ISP**)

### ✳️ Bước 3: Khi review code hoặc thiết kế

- Class có quá nhiều trách nhiệm? → **SRP**
- Thêm tính năng mới có phải sửa code cũ? → **OCP**
- Class con thay thế class cha không lỗi? → **LSP**
- Interface có dư thừa cho class? → **ISP**
- Có phụ thuộc cứng vào class cụ thể? → **DIP**

---

## 4. Kết hợp SOLID với Design Pattern

| Design Pattern            | Nguyên tắc liên quan |
|---------------------------|----------------------|
| Strategy, Observer        | OCP, LSP             |
| Factory, Abstract Factory | DIP, OCP             |
| Adapter, Decorator        | OCP, LSP             |
| Repository                | SRP, DIP             |
| Builder                   | SRP                  |

---

## 📌 Kết luận

> “**SOLID không phải là bộ luật cứng nhắc**, mà là kim chỉ nam giúp bạn viết phần mềm **sạch**, **dễ mở rộng** và *
*phát triển lâu dài**.”