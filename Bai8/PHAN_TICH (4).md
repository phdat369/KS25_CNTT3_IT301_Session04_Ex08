# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

| Lời gọi | Chuỗi | Giá trị trả về |
| --------- | ------ | ------------------ |
| 1         | "@B"   | True               |

Hàm hiện tại đang kiểm tra: Có ít nhất một ký tự trong chuỗi là chữ in hoa hoặc chữ số, chứ không kiểm tra tất cả ký tự đều hợp lệ

Phần ghép đúng: Thay or bằng and vì ký tự đầu tiên phải hợp lệ và phần còn lại cũng phải hợp lệ

## 2. Cơ sở của valid_chars

Đổi thành: 

```python
if code == "":
    return False
```

## 3. Chạy tay count_digit_chars("MOMO100")



| Lời gọi | Ký tự đầu     | Có thuộc`"123456789"` | Giá trị trả về |
| --------- | ----------------- | ------------------------- | ------------------ |
| 1         | `"MOMO100"`→ M | Không                    | 1                  |
| 2         | `"OMO100"`→ O  | Không                    | 1                  |
| 3         | `"MO100"`→ M   | Không                    | 1                  |
| 4         | `"O100"`→ O    | Không                    | 1                  |
| 5         | `"100"`→ 1     | Có                       | 1                  |
| 6         | `"00"`→ 0      | Không                    | 0                  |
| 7         | `"0"`→ 0       | Không                    | 0                  |
| 8         | `""`            | Chuỗi rỗng              | 0                  |

## 4. Điều kiện độ dài; độ dài biên

Sửa thành: 

`len(code) >= 6 and len(code) <= 10`

## 5. is_valid_code("") và thứ tự điều kiện



Nếu đổi thứ tự và kiểm tra code[0] trước:

```python
return (code[0] in LETTERS and len(code) >= 6 and ...)
```

Khi truyền "", chương trình sẽ truy cập code[0] trong khi chuỗi không có ký tự nào, gây lỗi:

```text
IndexError: string index out of range
```


## 6. Bảng thử

| Mã        | Mã hiện tại | Mong đợi      | Quy định liên quan              |
| ---------- | -------------- | --------------- | ---------------------------------- |
| "MOMO2024" | Hợp lệ       | Hợp lệ        | Thỏa cả 4 quy định             |
| "MOMO@24"  | Hợp lệ       | Không hợp lệ | Có ký tự @ không được phép |
