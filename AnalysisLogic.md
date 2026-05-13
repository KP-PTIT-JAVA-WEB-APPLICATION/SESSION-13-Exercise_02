# Phần 1 - Phân tích

## 1. Tại sao Hibernate bắt buộc phải có `@Id`?

Hibernate yêu cầu mỗi Entity phải có khóa chính (`Primary Key`) để:

- Định danh duy nhất từng bản ghi trong Database
- Quản lý trạng thái của Entity
- Thực hiện các thao tác CRUD:
  - Create
  - Read
  - Update
  - Delete
- Theo dõi dữ liệu trong Persistence Context

Nếu Entity không có `@Id`:

- Hibernate không biết đâu là bản ghi duy nhất
- Không thể ánh xạ Entity với Table
- Không thể thực hiện các thao tác lưu hoặc cập nhật dữ liệu

Khi đó Hibernate sẽ báo lỗi:

```text
No identifier specified for entity
```

Ví dụ đúng:

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

---

## 2. Cách cấu hình để tên bảng trong DB khác với tên Class trong Java

Mặc định Hibernate sẽ lấy:

- Tên Class Java → làm tên bảng Database

Ví dụ:

```java
class Medicine
```

sẽ tạo bảng:

```sql
Medicine
```

Để đặt tên bảng khác với tên Class, sử dụng annotation:

```java
@Table(name = "medicines")
```

Ví dụ:

```java
@Entity
@Table(name = "medicines")
public class Medicine {
}
```

Khi đó Hibernate sẽ ánh xạ:

| Java Class | Database Table |
|---|---|
| `Medicine` | `medicines` |