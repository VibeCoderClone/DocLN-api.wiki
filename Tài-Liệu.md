# Thư viện `moeDocLN` – Tài liệu kỹ thuật đầy đủ

---

# 1. Giới thiệu

`moeDocLN` là một thư viện Python dùng để tự động hóa các thao tác quản lý nội dung trên website **docln.sbs**, bao gồm:

* Đăng nhập tài khoản
* Tạo / chỉnh sửa / xóa truyện
* Quản lý tập (book/volume)
* Đăng chương
* Tạo ghi chú

Thư viện sử dụng `curl_cffi.requests` để giả lập trình duyệt nhằm vượt qua các cơ chế bảo vệ như Cloudflare.

---

# 2. Phụ thuộc

```python
from curl_cffi import requests
from re import search, findall
from time import time
```

---

# 3. Mapping hệ thống

## 3.1. Thể loại (`Genres`)

Dictionary ánh xạ tên thể loại sang ID hệ thống của DocLN.

```python
Genres = {
  "Action": 1,
  "Adapted to Anime": 49,
  ...
  "Yuri": 48
}
```

Dùng trong tham số `genres` khi tạo hoặc chỉnh sửa truyện.

---

## 3.2. Trạng thái truyện (`Status`)

```python
Status = {
    "Đang tiến hành": 1,
    "Tạm ngừng": 2,
    "Đã hoàn thành": 3
}
```

---

## 3.3. Loại truyện (`Type`)

```python
Type = {
    "Truyện Dịch": 1,
    "AI Dịch": 2,
    "Sáng tác": 3
}
```

VD : 
```python
from docln_api import woh
# Genres Example
print("My favourite genre is yuri! ID : " + woh.Mapping["Genres"]["Yuri"])

# Type Example
print(woh.Mapping["Type"]["Truyện Dịch"])

# Status Example
print(woh.Mapping["Status"]["Đang tiến hành"]
```

---

# 4. Debug Logger

```python
isDebug = False
def log(msg):
    if isDebug:
        print(f"[DBG]: {msg}")
```

Dùng để in log nội bộ khi debug.

---

# 5. Lớp `moeDocLN`

Thư viện được tổ chức theo các namespace class tĩnh:

```text
moeDocLN
 ├─ Authentication
 ├─ NovelsActions
 ├─ BookActions
 └─ ChapterActions
```

---

# 6. Authentication

## 6.1. retrieve_larvile_token(url: str, login_cookies: dict = {}) -> dict

Lấy CSRF token và Laravel `_token`.

### Tham số

* `url: str`
  URL trang cần lấy token.

* `login_cookies: dict`
  Cookie đăng nhập (nếu trang yêu cầu xác thực).

### Giá trị trả về

```python
{
    "token": "<laravel_token>",
    "cookies": {...}
}
```

### Lỗi

* Ném `Exception` nếu không tìm thấy token trong HTML.

---

## 6.2. get_login_cookies(username: str, password: str, isTemporary=False) -> dict | str

Đăng nhập vào DocLN và trả về cookie phiên làm việc.

### Tham số

* `username: str` – Tên đăng nhập
* `password: str` – Mật khẩu
* `isTemporary: bool` – Nếu False thì không bật remember-me

### Giá trị trả về

| Giá trị | Ý nghĩa                        |
| ------- | ------------------------------ |
| dict    | Cookie đăng nhập thành công    |
| False   | HTTP status login không hợp lệ |

---

# 7. Lớp `NovelsActions`

## 7.1. create_novel_entry(...) -> bool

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
)
```

### Tham số

(Bắt buộc) `login_cookies: dict`
Cookie đăng nhập từ `get_login_cookies`.

(Bắt buộc) `title: str`
Tựa đề truyện.

(Bắt buộc) `author: str`
Tên tác giả.

(Bắt buộc) `illustrator: str`
Tên họa sĩ minh họa.

(Bắt buộc) `genres: list[str]`
Danh sách thể loại. Mỗi phần tử phải tồn tại trong `TheLoai`.

(Bắt buộc) `summary: str`
Tóm tắt nội dung.

(Bắt buộc) `extra: str`
Thông tin bổ sung.

(Tùy chọn) `type_: int`
Loại truyện theo `Loai`. Mặc định: 2 (AI Dịch).

(Tùy chọn) `group_id: int`
ID nhóm đăng truyện. Mặc định: 1.

(Tùy chọn) `altname: str`
Tên thay thế của truyện.

(Tùy chọn) `is_mature: int`
Đánh dấu nội dung người lớn (placeholder, chưa dùng trong payload).

(Tùy chọn) `status: int`
Trạng thái truyện theo `TrangThai`. Mặc định: 2 (Tạm ngừng).

### Giá trị trả về

* `True` nếu thành công
* `False` nếu thất bại

---

## 7.2. get_series_id(login_cookies: dict, title: str) -> int

Chưa code.

---

## 7.3. edit_novel_entry(...) -> bool

```python
edit_novel_entry(
    login_cookies: dict,
    series_id: int,
    title: str,
    altname: str,
    author: str,
    illustrator: str,
    summary: str,
    genres: list,
    status: str,
    extra: str
)
```

Chỉnh sửa thông tin series.

### Giá trị trả về

* `True` nếu thành công
* `False` nếu thất bại

---

## 7.4. update_cover(cover_path: str, series_id: int, login_cookies: dict) -> bool

Upload ảnh bìa truyện.

### Tham số

* `cover_path: str` – Đường dẫn file ảnh
* `series_id: int` – ID truyện
* `login_cookies: dict` – Cookie đăng nhập

---

## 7.5. delete_novel_entry(login_cookies: dict, series_id: int) -> bool

Xóa truyện khỏi hệ thống.

---

# 8. Lớp `BookActions`

## 8.1. get_book_id(login_cookies: dict, series_id: int) -> list[str]

Lấy danh sách ID tập (volume/book) trong một series.

### Giá trị trả về

* List các book_id dạng string.

---

## 8.2. create_book_entry(login_cookies: dict, series_id: int, title: str) -> bool

Tạo volume mới trong series.

---

# 9. Lớp `ChapterActions`

## 9.1. create_chapter_entry(login_cookies: dict, book_id: int, title: str, content: str = "") -> bool

Đăng chương mới vào volume.

### Tham số

* `book_id: int` – ID volume
* `title: str` – Tiêu đề chương
* `content: str` – Nội dung HTML

---

## 9.2. create_note_entry(login_cookies: dict, book_id: int, content: str, larvile_token: str) -> int

Tạo ghi chú trong volume.

### Giá trị trả về

| Giá trị | Ý nghĩa        |
| ------- | -------------- |
| note_id | Tạo thành công |
| False   | Thất bại       |

---

# 10. Ví dụ sử dụng

## 10.1. Đăng nhập

```python
cookies = moeDocLN.Authentication.get_login_cookies("user", "pass")
```

---

## 10.2. Tạo truyện

```python
moeDocLN.NovelsActions.create_novel(
    cookies,
    title="Test Novel",
    author="Author",
    illustrator="Artist",
    genres=["Action", "Fantasy"],
    summary="Summary here",
    extra="Extra metadata"
)
```

---

## 10.3. Tạo volume

```python
moeDocLN.BookActions.create_book(cookies, 123, "Volume 1")
```

---

## 10.4. Đăng chương

```python
moeDocLN.ChapterActions.create_chapter(
    cookies,
    456,
    "Chapter 1",
    "<p>Hello world</p>" #HTML, <br> khong hoat dong, dung \n
)
```

---

# 11. Lưu ý kỹ thuật

* Dùng regex để parse HTML → dễ hỏng khi site đổi layout
* Không có retry hoặc rate limit
* Không có exception handling toàn cục
* Token Laravel phải lấy lại cho mỗi action
* Cookie phải hợp lệ và chưa hết hạn

---

# 12. TODO / Roadmap

* Implement `get_series_id`
* Thêm async API           
* Chuyển mapping sang Enum 
* CLI tool quản lý DocLN   

---

# 13. Disclaimer

Thư viện không chính thức, chỉ dùng cho mục đích nghiên cứu và cá nhân.
Người dùng chịu trách nhiệm về mọi hành vi tự động hóa.
