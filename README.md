# XÂY DỰNG WEBSITE HỖ TRỢ SINH VIÊN HỌC CÁC THUẬT TOÁN STACK VÀ QUEUE

## 1. Giới thiệu đề tài

Đây là đồ án thực tập cơ sở ngành với nội dung xây dựng một website hỗ trợ học tập các cấu trúc dữ liệu cơ bản, tập trung vào Stack và Queue. Hệ thống được thiết kế theo hướng trực quan, giúp sinh viên dễ dàng quan sát sự thay đổi dữ liệu sau từng thao tác và hiểu rõ hơn nguyên tắc hoạt động của từng cấu trúc dữ liệu.

Ngoài hai chức năng mô phỏng chính là Stack và Queue, hệ thống còn có thêm các nội dung mở rộng như chuyển đổi biểu thức Infix sang Postfix, minh họa thuật toán BFS và phần luyện tập trắc nghiệm.

---

## 2. Thông tin sinh viên

- Họ và tên: Cao Trường An  
- Mã số sinh viên: 170124227  
- Lớp: DX24TT2  
- Khóa: 2024-2028  
- Email: anct070499@tvu-onschool.edu.vn
- SĐT: 0932873833
- Giảng viên hướng dẫn: Lê Phong Dũ  

---

## 3. Mục tiêu của hệ thống

Hệ thống được xây dựng nhằm hỗ trợ sinh viên học tập các cấu trúc dữ liệu cơ bản theo cách trực quan và dễ tiếp cận hơn. Website cho phép người dùng thao tác trực tiếp trên giao diện để quan sát:

- Nguyên tắc LIFO của Stack  
- Nguyên tắc FIFO của Queue  
- Chuyển đổi biểu thức Infix sang Postfix  
- Ứng dụng Queue trong thuật toán BFS  

---

## 4. Các chức năng chính

- Mô phỏng cấu trúc dữ liệu Stack  
- Mô phỏng cấu trúc dữ liệu Queue  
- Chuyển đổi biểu thức Infix sang Postfix  
- Minh họa thuật toán BFS  
- Luyện tập trắc nghiệm Stack và Queue  
- Trang giới thiệu hệ thống  

---

## 5. Công nghệ sử dụng

- React  
- TypeScript  
- Vite  
- Tailwind CSS  
- React Router  
- Vitest  

---

## 6. Cách cài đặt và chạy dự án

### 6.1. Yêu cầu môi trường

- Node.js  
- npm  

### 6.2. Cài đặt thư viện

```bash
npm install
```

### 6.3. Chạy dự án ở chế độ phát triển

```bash
npm run dev
```

Sau khi chạy thành công, truy cập:

```
http://localhost:5173/
```

### 6.4. Build dự án

```bash
npm run build
```

---

## 7. Link triển khai hệ thống

https://learner-app-puce.vercel.app/

---

## 8. Cấu trúc thư mục chính

```bash
learner-app-main/
├─ src/
│  ├─ features/
│  │  ├─ about/
│  │  ├─ practice/
│  │  ├─ queue/
│  │  └─ stack/
│  ├─ shared/
│  ├─ App.tsx
│  ├─ index.css
│  └─ main.tsx
├─ public/
├─ package.json
└─ README.md
```

---

## 9. Mô tả ngắn các module

- **features/stack**: mô phỏng Stack và chuyển đổi Infix → Postfix  
- **features/queue**: mô phỏng Queue và BFS  
- **features/practice**: luyện tập trắc nghiệm  
- **features/about**: trang giới thiệu  
- **shared**: thành phần dùng chung  

---

## 10. Kết quả đạt được

Hệ thống đã xây dựng được một website hỗ trợ học Stack và Queue với giao diện trực quan, dễ sử dụng, chạy trực tiếp trên trình duyệt. Người dùng có thể thao tác trực tiếp để hiểu rõ cách hoạt động của cấu trúc dữ liệu và thuật toán.

---

## 11. Hướng phát triển

- Bổ sung backend và cơ sở dữ liệu  
- Thêm chức năng đăng nhập  
- Lưu tiến độ học tập  
- Mở rộng thêm cấu trúc dữ liệu và thuật toán  
- Nâng cấp hệ thống luyện tập  
