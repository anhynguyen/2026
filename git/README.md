# 🚀 Hướng Dẫn Sử Dụng Git Command Toàn Tập

Tài liệu này tổng hợp các câu lệnh Git cơ bản và nâng cao, giúp bạn quản lý mã nguồn một cách chuyên nghiệp.

---

## 1. Khởi tạo Repository (Tạo mới dự án)

Để bắt đầu một dự án mới với Git:

* **Khởi tạo Git tại thư mục hiện hành:**
    ```bash
    git init
    ```
* **Sao chép một dự án có sẵn từ trên mạng về máy:**
    ```bash
    git clone <URL_REPOSITORY>
    ```

---

## 2. Quản lý Nhánh (Branching)

Nhánh giúp bạn làm việc trên các tính năng riêng biệt mà không ảnh hưởng đến code chính.

* **Tạo nhánh mới:**
    ```bash
    git branch <TEN_NHANH>
    ```
* **Chuyển sang một nhánh khác (Checkout):**
    ```bash
    git checkout <TEN_NHANH>
    ```
* **Tạo và chuyển sang nhánh mới ngay lập tức:**
    ```bash
    git checkout -b <TEN_NHANH_MOI>
    ```
* **Xem danh sách các nhánh:**
    ```bash
    git branch
    ```

---

## 3. Lưu trữ thay đổi (State, Commit)

Quy trình lưu code từ máy vào lịch sử Git.

* **Kiểm tra trạng thái các file (Staging area):**
    ```bash
    git status
    ```
* **Đưa file vào hàng chờ (Stage):**
    - Đưa 1 file cụ thể: `git add <TEN_FILE>`
    - Đưa toàn bộ thay đổi: `git add .`
* **Lưu lại các thay đổi vào lịch sử (Commit):**
    ```bash
    git commit -m "Mô tả nội dung thay đổi"
    ```

---

## 4. Làm việc với Remote (Pull, Fetch, Push)

Tương tác giữa máy tính của bạn và server (GitHub, GitLab...).

* **Kết nối với server từ xa (Lần đầu):**
    ```bash
    git remote add origin <URL_REPOSITORY>
    ```
* **Đẩy code lên server (Push):**
    ```bash
    git push origin <TEN_NHANH>
    ```
* **Cập nhật code mới nhất từ server về máy (Pull):**
    ```bash
    git pull origin <TEN_NHANH>
    ```
* **Lấy thông tin mới từ server nhưng chưa gộp vào code (Fetch):**
    ```bash
    git fetch origin
    ```

---

## 5. Hoàn tác và Chỉnh sửa lịch sử (Revert, Rebase)

* **Đảo ngược một commit (Revert):**
    Tạo một commit mới có nội dung ngược lại để xóa bỏ thay đổi của commit cũ mà không mất lịch sử.
    ```bash
    git revert <MA_COMMIT>
    ```
* **Tái cấu trúc lịch sử commit (Rebase):**
    Gộp các thay đổi từ nhánh này vào nhánh khác để có một đường lịch sử thẳng, sạch đẹp.
    ```bash
    git rebase <TEN_NHANH_GOC>
    ```
    *Lưu ý: Thận trọng khi dùng rebase trên các nhánh dùng chung.*

---

## 6. Tổng kết luồng làm việc cơ bản

1. `git checkout -b feature-xyz` (Tạo nhánh làm tính năng mới)
2. *Lập trình xong...*
3. `git add .` (Đưa vào staging)
4. `git commit -m "Thêm tính năng xyz"` (Lưu commit)
5. `git pull origin main` (Cập nhật code mới nhất từ server)
6. `git push origin feature-xyz` (Đẩy code lên server để đồng nghiệp review)


## 7. Quản lý file bỏ qua (.gitignore)

File `.gitignore` chứa danh sách các file và thư mục mà Git sẽ hoàn toàn lờ đi.

#### **Cách tạo file theo hệ điều hành:**

**🍎 Linux / macOS / Git Bash:**
```bash
touch .gitignore
```

**🍎 Windows:**
```terminal
ni .gitignore
```

* **Các quy tắc viết trong .gitignore:**
    - `node_modules/` : Bỏ qua toàn bộ thư mục thư viện.
    - `.env` : Bỏ qua file chứa bí mật, mật khẩu, API key.
    - `*.log` : Bỏ qua tất cả các file có đuôi .log.
    - `dist/` hoặc `build/` : Bỏ qua các thư mục chứa code đã biên dịch.

* **Lưu ý quan trọng:**
    Nếu bạn lỡ commit một file rồi mới thêm nó vào `.gitignore`, Git vẫn sẽ tiếp tục theo dõi file đó. Để sửa lỗi này, bạn cần xóa file khỏi bộ nhớ đệm (cache) của Git bằng lệnh:
    ```bash
    git rm -r --cached <TEN_FILE_HOAC_THU_MUC>
    ```

# 🌊 Luồng Đẩy Code Lên GitHub (Workflow)

Để đưa dự án từ máy tính cá nhân lên GitHub lần đầu tiên, bạn cần thực hiện theo đúng trình tự "Trong trước - Ngoài sau" như dưới đây:

### 1. Quy trình thực hiện (Step-by-Step)

| Bước | Lệnh Git | Giải thích |
| :--- | :--- | :--- |
| **1** | `git init` | **Bắt buộc đầu tiên.** Biến thư mục hiện tại thành kho chứa Git. |
| **2** | `git add .` | Quét toàn bộ file và đưa vào "vùng chờ" (Staging Area). |
| **3** | `git commit -m "Initial commit"` | Đóng gói các thay đổi và gắn nhãn mô tả. |
| **4** | `git branch -M main` | Đổi tên nhánh mặc định thành `main` (chuẩn GitHub). |
| **5** | `git remote add origin <URL>` | Kết nối kho ở máy với kho online trên GitHub. |
| **6** | `git push -u origin main` | Đẩy code lên và ghi nhớ nhánh cho các lần sau. |

---

### 2. Sơ đồ tư duy (Mental Model)



1. **Local Repository (Máy của bạn):** Nơi bạn thực hiện `init`, `add`, `commit`.
2. **Remote Repository (GitHub/GitLab):** Nơi bạn `push` code lên để lưu trữ và chia sẻ.

> **⚠️ Lưu ý quan trọng:** Bạn không thể chạy lệnh `remote add` nếu chưa `git init`. Nếu làm sai thứ tự, Git sẽ báo lỗi: `fatal: not a git repository`.

---

### 3. Các lần đẩy code tiếp theo
Sau khi đã hoàn thành 6 bước trên lần đầu, từ lần sau bạn chỉ cần:
```bash
git add .
git commit -m "Cập nhật tính năng mới"
git push
```

---
# 🔗 Cách lấy URL Repository (Remote URL)

Cái URL bạn dùng trong lệnh `git remote add origin <URL>` thực chất là "địa chỉ nhà" của dự án trên server. Bạn cần thực hiện các bước sau để lấy nó:

### 1. Tạo Repository trên GitHub
1. Đăng nhập vào [GitHub](https://github.com/).
2. Nhấn vào dấu **[ + ]** ở góc trên cùng bên phải màn hình -> Chọn **New repository**.
3. **Repository name**: Nhập tên dự án (nên trùng với tên thư mục ở máy bạn).
4. Chọn **Public** (ai cũng thấy) hoặc **Private** (chỉ mình bạn thấy).
5. **Lưu ý quan trọng**: Đừng tích vào các ô "Add a README file", "Add .gitignore" hay "Choose a license" nếu bạn đã có code sẵn ở máy. Hãy để nó là một **kho trống hoàn toàn**.
6. Nhấn nút **Create repository**.
![Tao repositoy](images/new-repository.png)

### 2. Copy URL
Sau khi nhấn Create, GitHub sẽ hiện ra một trang hướng dẫn. Bạn sẽ thấy URL ở phần trên cùng, có 2 dạng chính:

* **HTTPS (Phổ biến nhất):** Có dạng `https://github.com/ten-user/ten-du-an.git`
    * *Ưu điểm:* Dễ dùng, chỉ cần đăng nhập tài khoản GitHub khi được hỏi.
* **SSH:** Có dạng `git@github.com:ten-user/ten-du-an.git`
    * *Ưu điểm:* Bảo mật cao, không cần nhập mật khẩu mỗi lần push (nhưng phải cài đặt SSH Key trước).

### 3. Ví dụ áp dụng
Khi đã có URL (ví dụ dạng HTTPS), bạn quay lại Terminal và gõ:
```bash
git remote add origin [https://github.com/nguyenvana/my-cool-project.git](https://github.com/nguyenvana/my-cool-project.git)