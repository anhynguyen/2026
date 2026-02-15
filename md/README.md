# 📘 Hướng Dẫn Sử Dụng Markdown Toàn Tập

Chào mừng bạn đến với thế giới của **Markdown**! Đây là ngôn ngữ đánh dấu nhẹ giúp bạn viết tài liệu cực nhanh và đẹp mắt.

---

## 1. Định dạng Chữ (Text Formatting)

Bạn có thể làm nổi bật nội dung bằng các cách sau:
- **Chữ đậm**: Dùng `**nội dung**` -> **Kết quả**
- *Chữ nghiêng*: Dùng `*nội dung*` -> *Kết quả*
- ~~Gạch ngang~~: Dùng `~~nội dung~~` -> ~~Kết quả~~
- `Mã nguồn dòng`: Dùng dấu huyền đơn \`nội dung\` -> `kết quả`

---

## 2. Các Cấp Độ Tiêu Đề (Headings)

Sử dụng dấu `#` để tạo tiêu đề. Càng ít dấu `#`, tiêu đề càng to.

# Tiêu đề H1 (To nhất)
## Tiêu đề H2
### Tiêu đề H3
#### Tiêu đề H4

---

## 3. Danh sách (Lists)

### Danh sách không thứ tự
Sử dụng dấu `*`, `-`, hoặc `+`:
* Mục A
* Mục B
    * Mục con B1

### Danh sách có thứ tự
Sử dụng số kèm dấu chấm:
1. Bước 1
2. Bước 2

### Danh sách công việc (Checklist)
- [x] Việc đã xong
- [ ] Việc đang làm
- [ ] Việc dự định

---

## 4. Chèn Link và Hình ảnh

- **Chèn Link**: `[Tên hiển thị](URL)`
  - Ví dụ: [Ghé thăm Google](https://google.com)
- **Chèn Ảnh**: `![Mô tả ảnh](URL_ảnh)`
  - Ví dụ: ![Logo Markdown](https://upload.wikimedia.org/wikipedia/commons/4/48/Markdown-mark.svg)

---

## 5. Khối Mã Nguồn (Code Blocks)

Để viết code nhiều dòng, hãy dùng 3 dấu huyền (\` \` \`) và ghi tên ngôn ngữ để có màu sắc đẹp:

```javascript
function hello() {
  console.log("Chào bạn đến với Markdown!");
}
````

---

## 6. Tạo Bảng (Tables)

Sử dụng `|` để ngăn cột và `-` để ngăn dòng tiêu đề:

| Tính năng | Cú pháp | Độ khó |
| :--- | :---: | ---: |
| Tiêu đề | `#` | Dễ |
| Bảng | `\|` | Trung bình |
| Link | `[]()` | Dễ |

*(Mẹo: Dấu `:` ở dòng gạch ngang giúp căn lề trái, giữa, hoặc phải).*

---

## 7. Trích dẫn và Đường kẻ

> Đây là một khối trích dẫn (Blockquote). Dùng dấu `>` ở đầu dòng để làm nổi bật ý tưởng hoặc lời khuyên.

Dùng 3 dấu gạch ngang `---` để tạo đường kẻ ngăn cách các phần:

---

## 8. Công thức Toán học (LaTeX)

Nếu trình xem (như GitHub/VS Code) hỗ trợ, bạn có thể viết toán học bằng cách bao quanh bởi dấu `$`:

- **Căn bậc hai (Inline):** $\sqrt{x^2 + y^2}$
- **Công thức phức tạp (Display):**
$$E = mc^2$$

---

## 9. Mẹo nhỏ (Tips)

1.  **Xuống dòng:** Để xuống dòng thật sự, hãy nhấn **Enter 2 lần** (để tạo đoạn mới) hoặc thêm **2 dấu cách** ở cuối dòng cũ rồi mới nhấn Enter.
2.  **Ký tự đặc biệt:** Nếu bạn muốn in dấu `*` mà không bị biến thành chữ nghiêng, hãy thêm dấu gạch chéo ngược `\` phía trước: `\*`.
3.  **Ghi chú ẩn:** Bạn có thể dùng `` để ghi chú cho chính mình mà không hiện ra trên bản xem trước.

---