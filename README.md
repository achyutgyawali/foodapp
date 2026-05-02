# 🍜 Food Delivery Application

A full-stack food delivery web application built with React, Node.js, Express, and MongoDB. Features user authentication, shopping cart, Stripe payment integration, and an admin panel for managing food items.

![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-626CD9?style=for-the-badge&logo=Stripe&logoColor=white)

---

## ✨ Features

### Customer Features
- 🔐 User authentication (Register/Login with JWT)
- 🍕 Browse food menu by categories
- 🛒 Add/remove items from cart
- 📦 Place orders with delivery information
- 💳 Stripe payment integration (complete checkout flow)
- 📋 View order history and track orders

### Admin Features
- ➕ Add new food items with images
- 📋 View and manage food items list
- 🗑️ Remove food items
- 📦 View and manage all orders with status updates

---

## 📌 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Package manager
- **MongoDB** - [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (cloud) or local installation
- **Stripe Account** - [Stripe Dashboard](https://dashboard.stripe.com/) for API keys

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/foodapp.git
cd foodapp
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

### 4. Install Admin Panel Dependencies

```bash
cd ../admin
npm install
```

---

## 🔐 Environment Variables

Create a `.env` file in the `backend` directory with the following variables:

```env
# MongoDB Connection String
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/foodapp?retryWrites=true&w=majority

# JWT Secret Key (use a strong random string)
JWT_SECRET=your_super_secret_jwt_key_here

# Stripe Secret Key (from Stripe Dashboard)
STRIPE_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## 🏃 Running the Application

You need to run all three applications simultaneously:

### Terminal 1 - Backend Server

```bash
cd backend
npm run server
```
> Server runs on: `http://localhost:4000`

### Terminal 2 - Frontend (Customer App)

```bash
cd frontend
npm run dev
```
> App runs on: `http://localhost:5173`

### Terminal 3 - Admin Panel

```bash
cd admin
npm run dev
```
> Admin runs on: `http://localhost:5174` (or next available port)

---



