# GitHub Actions Deploy Guide �배

Hướng dẫn chi tiết về cấu hình tự động deploy website lên GitHub Pages.

## 📋 Tổng quan về Workflow

File `deploy.yml` thiết lập quy trình tự động:
- **Kích hoạt**: Mỗi khi push code lên branch `main` hoặc `master`
- **Xử lý**: Tải file website lên GitHub Pages
- **Kết quả**: Website được publish tự động mà không cần làm gì thêm

---

## 🔍 Chi tiết từng phần

### 1. **Tên Workflow**
```yaml
name: Deploy to GitHub Pages
```
- Tên hiển thị trên tab "Actions" của GitHub
- Giúp bạn dễ nhận diện workflow này

### 2. **Kích hoạt (Triggers)**
```yaml
on:
  push:
    branches:
      - main
      - master
  workflow_dispatch:
```

| Phần | Ý nghĩa |
|-----|---------|
| `push` | Chạy khi bạn push code |
| `branches: [main, master]` | Chỉ chạy với 2 branch này (không phải tất cả branch) |
| `workflow_dispatch` | Cho phép kích hoạt thủ công từ Actions tab |

### 3. **Phân quyền (Permissions)**
```yaml
permissions:
  contents: read        # Đọc code
  pages: write          # Ghi dữ liệu Pages
  id-token: write       # Cấp token xác thực
```
- GitHub yêu cầu rõ ràng quyền gì được phép làm
- Áp dụng nguyên tắc "nhất thiểu" — chỉ cấp quyền cần thiết

### 4. **Đồng thời (Concurrency)**
```yaml
concurrency:
  group: "pages"
  cancel-in-progress: false
```

| Cài đặt | Tác dụng |
|--------|---------|
| `group: "pages"` | Chỉ cho phép 1 deployment chạy cùng lúc |
| `cancel-in-progress: false` | Không hủy deployment đang chạy khi có push mới |

---

## ⚙️ Các bước Deploy (Steps)

### Step 1: Checkout Code
```yaml
- name: Checkout
  uses: actions/checkout@v4
```
- Tải toàn bộ code từ repository về server
- `@v4` = version 4 của action này (phiên bản mới nhất)

### Step 2: Setup GitHub Pages
```yaml
- name: Setup Pages
  uses: actions/configure-pages@v4
```
- Chuẩn bị môi trường GitHub Pages
- Kích hoạt tính năng publish trên GitHub

### Step 3: Upload Artifact (Tệp)
```yaml
- name: Upload artifact
  uses: actions/upload-pages-artifact@v3
  with:
    path: '.'
```

| Tham số | Ý nghĩa |
|--------|---------|
| `path: '.'` | Upload **tất cả file từ thư mục gốc** |
| | `.` = thư mục hiện tại (root) |

**💡 Lưu ý**: Website tĩnh không cần build step, tất cả file sẵn sàng publish

### Step 4: Deploy to GitHub Pages
```yaml
- name: Deploy to GitHub Pages
  id: deployment
  uses: actions/deploy-pages@v4
```
- Bước cuối cùng: publish website lên GitHub Pages
- `id: deployment` cho phép tham chiếu output của step này

---

## 🚀 Cách sử dụng

### 1️⃣ **Cấu hình lần đầu**

```bash
# Khởi tạo Git repository (nếu chưa có)
git init

# Thêm repository remote
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git

# Commit tất cả file
git add .
git commit -m "Initial commit"

# Push lên GitHub
git push -u origin main
```

### 2️⃣ **Bật GitHub Pages**

1. Vào **Settings** → **Pages** (trên GitHub)
2. Chọn:
   - **Source**: "Deploy from a branch"
   - **Branch**: `main` (hoặc `master`)
   - **Folder**: `/ (root)`
3. Nhấn **Save**

### 3️⃣ **Theo dõi Deployment**

- Vào tab **Actions** trên GitHub
- Xem workflow "Deploy to GitHub Pages" đang chạy
- Sau 1-2 phút, website sẽ live tại:
  ```
  https://YOUR-USERNAME.github.io/YOUR-REPO/
  ```

---

## 📝 Cách sử dụng hàng ngày

### Sau khi chỉnh sửa code:

```bash
# Xem các thay đổi
git status

# Thêm file vào staging
git add .

# Commit với tin nhắn mô tả
git commit -m "Update design: add new photo"

# Push lên GitHub
git push origin main
```

**Khi push xong, GitHub Actions sẽ:**
1. ✅ Tự động phát hiện push
2. ✅ Chạy workflow deploy
3. ✅ Cập nhật website trong vòng 1-2 phút

---

## ❌ Lỗi thường gặp & Giải pháp

| Lỗi | Nguyên nhân | Giải pháp |
|-----|------------|----------|
| Workflow không chạy | GitHub Pages chưa bật | Vào Settings → Pages → chọn branch |
| Website không cập nhật | Push lên branch sai | Kiểm tra `git branch`, push lên `main` |
| Deploy failed | Quyền không đủ | Vào Settings → Actions → xóa & tạo lại |
| URL không đúng | Tên repo có chữ hoa | GitHub Pages url luôn chữ thường |

---

## 🔐 Bảo mật

- ✅ Workflow này **không lưu trữ credentials** 
- ✅ GitHub tự động cấp token tạm thời
- ✅ Token hết hiệu lực sau mỗi job
- ✅ Thích hợp cho public repositories

---

## 📚 Tài liệu tham khảo

- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [GitHub Pages Deployment Guide](https://github.com/actions/deploy-pages)
- [Checkout Action](https://github.com/actions/checkout)

---

## 💡 Tips & Tricks

### Kích hoạt thủ công
- Vào tab **Actions**
- Chọn workflow "Deploy to GitHub Pages"
- Nhấn **Run workflow** (không cần push)

### Kiểm tra logs
- Vào **Actions** → chọn workflow job
- Xem **Logs** để debug lỗi

### Tự động deploy từ subdirectory
Nếu website ở folder `docs/`, thay đổi:
```yaml
with:
  path: './docs'  # Thay vì '.'
```

---

**Được tạo lúc**: 2026-06-22  
**Workflow Version**: v1.0
