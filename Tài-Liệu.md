# retrieve_larvile_token(url: str, login_cookies: dict)
## Tham số
(Bắt buộc) Url : url (url của page có dùng laravel)

(Bắt buộc) login_cookies: lấy từ hàm get_login_cookies.
## Trả về
Trả về token và cookies dưới dạng dict, Nếu không tìm thấy sẽ trả về False
# get_login_cookies(username: str, password: str, isTemporary: bool = False)
## Tham số
(Bắt buộc) username : email tài khoản (bot)

(Bắt buộc) password : mật khẩu tài khoản (bot)
isTemporary : Tạm thời hay không? mặc định không
## Trả về
Trả về str "E2" nếu lỗi pattern

Trả về str "E1" nếu status không phải 200

Trả về cookies dưới dạng dict 

(Cách dùng: thêm cái này vào cookies)



