
# Lớp `NovelsAction`

---

## `create_novel_entry(...)`

```python
create_novel_entry(
    login_cookies: dict,
    title: str,
    author: str,
    illustrator: str,
    genres: list,
    summary: str,
    extra: str,
    type_: int = 2,
    group_id: int = 1,
    altname: str = '',
    is_mature: int = 0,
    status: int = 2
) -> int
````

### 📥 Tham số

| Tên             | Bắt buộc | Kiểu | Mô tả                                     |
| --------------- | -------- | ---- | ----------------------------------------- |
| `login_cookies` | ✅        | dict | Cookie đăng nhập từ `get_login_cookies()` |
| `title`         | ✅        | str  | Tựa đề truyện                             |
| `author`        | ❌        | str  | Tác giả                                   |
| `illustrator`   | ❌        | str  | Họa sĩ minh họa                           |
| `genres`        | ❌        | list | Danh sách thể loại                        |
| `summary`       | ❌        | str  | Tóm tắt nội dung                          |
| `extra`         | ❌        | str  | Thông tin bổ sung                         |
| `type_`         | ❌        | int  | Loại truyện (mặc định: 2)                 |
| `group_id`      | ❌        | int  | ID nhóm dịch (mặc định: 1)                |
| `altname`       | ❌        | str  | Tên khác                                  |
| `is_mature`     | ❌        | int  | Nội dung 18+ (0/1)                        |
| `status`        | ❌        | int  | Trạng thái truyện (mặc định: 2)           |

---

### 📤 Giá trị trả về

* `int`: ID của novel vừa được tạo thành công.

---

### 💡 Ví dụ

```python
action = NovelsAction()
novel_id = action.create_novel_entry(
    login_cookies=cookies,
    title="Overpowered Hero",
    author="John Doe",
    genres=["Action", "Fantasy"],
    summary="Một thằng main quá bá đạo.",
)
```
