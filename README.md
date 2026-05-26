🛒 E-Commerce Store – MERN Stack

A modern full-stack E-Commerce web application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js).
This project is designed to provide a complete online shopping experience with secure authentication, product management, cart system, payment integration, order tracking, and admin dashboard.


---

📌 Project Overview

This E-Commerce Store is a scalable and responsive web application where users can:

Browse products

Search & filter items

Add products to cart

Place orders securely

Track orders

Manage profiles

Make online payments


The project also includes a powerful Admin Panel for managing:

Products

Categories

Orders

Users

Inventory

Analytics



---

🚀 Tech Stack

Frontend

React.js

Redux Toolkit / Context API

React Router DOM

Axios

Tailwind CSS / Bootstrap

Framer Motion


Backend

Node.js

Express.js


Database

MongoDB

Mongoose


Authentication & Security

JWT Authentication

bcrypt.js

Cookies & Sessions


Payment Gateway

Stripe / PayPal


Deployment

Vercel (Frontend)

Render / Railway / Cyclic (Backend)

MongoDB Atlas



---

📂 Project Structure

ecommerce-store/
│
├── client/                 # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── App.js
│   │
│   └── package.json
│
├── server/                 # Node Backend
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── uploads/
│   └── server.js
│
├── .env
├── README.md
└── package.json


---

✨ Features

👤 User Features

User Registration & Login

JWT Authentication

Forgot Password

Profile Management

Product Search

Product Filters

Product Reviews & Ratings

Shopping Cart

Wishlist

Checkout System

Order History

Payment Integration

Responsive UI



---

🛍️ Product Features

Product Categories

Product Variants

Product Images

Stock Management

Featured Products

Related Products

Discounts & Coupons



---

🧑‍💼 Admin Features

Admin Dashboard

Add/Edit/Delete Products

Manage Users

Manage Orders

Sales Analytics

Inventory Management

Category Management



---

🔐 Authentication Flow

User Signup/Login
        ↓
JWT Token Generated
        ↓
Token Stored in Cookies/Local Storage
        ↓
Protected Routes Access


---

🧩 Core Modules

1️⃣ Authentication Module

Login

Signup

Logout

Password Reset

JWT Verification


2️⃣ Product Module

Add Product

Update Product

Delete Product

Product Details

Product Search


3️⃣ Cart Module

Add to Cart

Remove from Cart

Quantity Update

Cart Total Calculation


4️⃣ Order Module

Place Order

Order Tracking

Order History

Order Status


5️⃣ Payment Module

Stripe Integration

PayPal Integration

Payment Verification


6️⃣ Admin Module

Dashboard

Product Management

User Management

Order Management



---

⚙️ Installation Guide

Clone Repository

git clone https://github.com/your-username/ecommerce-store.git

Navigate into Project

cd ecommerce-store

Install Dependencies

Backend

cd server
npm install

Frontend

cd client
npm install


---

🔑 Environment Variables

Create a .env file inside the server folder.

PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_jwt_secret

NODE_ENV=development

STRIPE_SECRET_KEY=your_key

PAYPAL_CLIENT_ID=your_id


---

▶️ Run the Project

Backend

cd server
npm run dev

Frontend

cd client
npm start


---

🌐 API Endpoints

Auth Routes

POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/profile

Product Routes

GET    /api/products
GET    /api/products/:id
POST   /api/products
PUT    /api/products/:id
DELETE /api/products/:id

Cart Routes

POST   /api/cart/add
DELETE /api/cart/remove
GET    /api/cart

Order Routes

POST   /api/orders
GET    /api/orders/:id
GET    /api/orders/user


---

🧠 Database Models

User Model

{
  name,
  email,
  password,
  role
}

Product Model

{
  title,
  description,
  price,
  category,
  images,
  stock,
  ratings
}

Order Model

{
  user,
  products,
  totalPrice,
  paymentStatus,
  orderStatus
}


---

🎨 UI Pages

Home Page

Shop Page

Product Details Page

Cart Page

Checkout Page

Login/Register Page

User Dashboard

Admin Dashboard

Order History Page



---

📱 Responsive Design

This project is fully responsive and optimized for:

Mobile Devices

Tablets

Desktop Screens



---

🔒 Security Features

Password Hashing

JWT Authentication

Protected Routes

Role-Based Authorization

Secure API Handling

Input Validation



---

📊 Future Improvements

AI Product Recommendations

Real-Time Chat Support

Multi-Vendor System

Dark Mode

PWA Support

Mobile App Version

Email Notifications

SMS Verification



---

🧪 Testing

Tools for testing:

Postman

Thunder Client

Jest

React Testing Library



---

🚀 Deployment

Frontend Deployment

Vercel / Netlify

Backend Deployment

Render / Railway

Database Hosting

MongoDB Atlas


---

🤝 Contribution

Contributions are welcome!

Fork the repo
Create your feature branch
Commit your changes
Push to branch
Create Pull Request


---

📄 License

This project is licensed under the MIT License.


---

👨‍💻 Developer

Anoosha Naeem
MERN Stack Developer
Business Development & Tech Enthusiast


---

⭐ Support

If you like this project:

⭐ Star the repository
🍴 Fork the project
📢 Share with others


---
