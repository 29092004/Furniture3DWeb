# Furniture3DWeb

## Mục đích
Tài liệu này mô tả chi tiết ý nghĩa của từng file và thư mục trong `frontend` và `backend`, kèm ví dụ cấu trúc chuẩn để bạn dễ theo dõi và phát triển.

---

## 1. Tổng quan

Workspace tách thành hai phần chính:

- `frontend/` : ứng dụng React (Vite)
- `backend/` : API server (Express)

Mục tiêu: giữ frontend tách biệt khỏi backend, dễ phát triển và deploy độc lập.

---

## 2. Giải thích chi tiết `frontend/`

Danh sách file và folder quan trọng (với giải thích):

- `package.json` : khai báo dependencies và script (ví dụ `dev`, `build`, `preview`, `lint`).
- `vite.config.js` : cấu hình dev server, plugin React, proxy để chuyển tiếp API trong dev.
- `index.html` : entry HTML; nơi mount root element (ví dụ `<div id="root"></div>`).
- `public/` : tài nguyên tĩnh (favicon, hình ảnh) được copy nguyên khi build.
- `src/main.jsx` : điểm vào React app; mount `App` vào DOM và bọc providers.
- `src/App.jsx` : component gốc quản lý layout và route chính.
- `src/index.css`, `src/App.css` : style toàn cục và style ứng dụng.
- `src/components/` : chứa các component tái sử dụng, chia theo category (ví dụ `common`, `layout`, `product`).
- `src/pages/` : các màn hình (pages) lớn như Login, Dashboard; mỗi page có thể là folder riêng kèm subcomponents.
- `src/context/` : React Context provider và logic state toàn cục (Auth, Theme).
- `src/hooks/` : custom hooks (ví dụ `useFetch`, `useAuth`) để tách logic tái sử dụng.
- `src/lib/` : helper functions và API wrappers (ví dụ axios/fetch wrapper).

Quy tắc gợi ý:

- Component files: PascalCase (ví dụ `ProductCard.jsx`).
- Custom hooks: bắt đầu bằng `use` (ví dụ `useFetch.js`).
- Tách rõ presentation vs container components.

```
src/
│
├── App.jsx
├── main.jsx
├── index.css
│
├── components/
│   ├── common/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   └── Loading.jsx
│   │
│   ├── layout/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── Navbar.jsx
│   │
│   └── product/
│       ├── ProductCard.jsx
│       ├── ProductGrid.jsx
│       └── ProductFilter.jsx
│
├── pages/
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Register.jsx
│   ├── ProductDetail.jsx
│   ├── Cart.jsx
│   └── AdminDashboard.jsx
│
├── context/
│   ├── AuthContext.jsx
│   └── CartContext.jsx
│
├── hooks/
│   ├── useAuth.js
│   └── useCart.js
│
└── lib/
    ├── axios.js
    ├── productApi.js
    └── authApi.js
```

Common dùng để viết các button dùng chung cho cả web
Ví dụ: login là dùng riêng cho login thì không viết vào file common
Layout là header,footer dùng chung cho tất cả trang
Mỗi trang tạo một folder trong compoments
Ví dụ như là commpoments/product/productCard.jsx
Context, Hook,lib là cái file chứa xử lí logic và api 
App.jsx sẽ là trang router định tuyến cho mỗi trang khi tạo ở folder Page
Ví dụ Page/Homepage.jsx sẽ phải định tuyến ở trang app.jsx 

```
## Code ví dụ định tuyến ở App.jsx
import { Routes, Route } from "react-router-dom";

import Home from "./pages/Home";
import Login from "./pages/Login";
import Register from "./pages/Register";
import ProductDetail from "./pages/ProductDetail";
import Cart from "./pages/Cart";

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/login" element={<Login />} />
      <Route path="/register" element={<Register />} />
      <Route path="/product/:id" element={<ProductDetail />} />
      <Route path="/cart" element={<Cart />} />
    </Routes>
  );
}

export default App;
```

## Cách đặt tên nhánh push lên Git
Git checkout -b Feature/tên chức năng
Push lên tạo pull resquest nhớ chuyển sang nhánh develop để merge vào nhánh develop (nếu không hiểu chỗ này thì nhớ hỏi)




## 3. Giải thích chi tiết `backend/`

Danh sách file và folder quan trọng (với giải thích):

- `package.json` : khai báo dependencies (ví dụ `express`) và script (`start`, có thể thêm `dev` với nodemon).
- `src/server.js` : entry point server; cấu hình middleware chung, mount routes và start server.
- `src/config/` : config môi trường, database connection, đọc biến môi trường.
- `src/routes/` : định nghĩa route groups; mỗi file export `express.Router()`.
- `src/controllers/` : logic xử lý request (handlers) — controller gọi service/model và trả response.
- `src/middlewares/` : middleware chung (auth, errorHandler, logger).
- `src/models/` : định nghĩa schema / model (Mongoose, Sequelize, hoặc đơn giản JS objects).
- `src/utils/` : helper functions, logger, validators.

Quy tắc gợi ý:

- Giữ routes mỏng: route chỉ điều hướng tới controller.
- Controller xử lý validation cơ bản và orchestration; gọi model/service để thao tác DB.
- Middleware xử lý cross-cutting concerns (auth, errors, logging).

Ví dụ cấu trúc (chỉ cây thư mục):

```
backend/
├─ package.json
└─ src/
   ├─ server.js
   ├─ config/
   ├─ routes/
   ├─ controllers/
   ├─ middlewares/
   ├─ models/
   └─ utils/
```

---

## 4. Hướng dẫn tạo file mới đúng chuẩn

4.1 Thêm component frontend

- Tạo file trong `src/components/<category>/`.
- Tên file PascalCase, export mặc định.
- Nếu component cần dữ liệu, tách logic fetch sang `src/hooks/` hoặc `src/lib/`.

4.2 Thêm page frontend

- Tạo folder trong `src/pages/` với file chính `PageName.jsx`.
- Đặt subcomponents trong cùng thư mục.

4.3 Thêm route + controller backend

1. Tạo file route trong `src/routes/`, export router.
2. Tạo controller tương ứng trong `src/controllers/` (export các handler functions).
3. Import và mount router trong `src/server.js` dưới `/api` hoặc prefix phù hợp.

Quy trình ngắn:

- `src/routes/products.js`
- `src/controllers/productsController.js`
- `src/server.js` mount route: `app.use('/api/products', require('./routes/products'))`

---

## 5. Các lệnh chạy (nhanh)

Frontend (dev):

```bash
cd frontend
npm install
npm run dev
```

Backend:

```bash
cd backend
npm install
npm start
```

Backend đọc `process.env.PORT` hoặc mặc định `3000`.

---


