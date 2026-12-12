# 🛍️ SalesSavvy – Full Stack E-Commerce Website

<p align="center">
  <b>A modern e-commerce platform for seamless online shopping and easy store management.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React-blue?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/Backend-Spring%20Boot-green?style=for-the-badge&logo=springboot" />
  <img src="https://img.shields.io/badge/Database-MySQL-orange?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/Payment-Razorpay-blueviolet?style=for-the-badge" />
</p>

---

## 📌 About the Project

**SalesSavvy** is a full-stack e-commerce web application developed to make online shopping simple and convenient.

Customers can register, log in, explore products, add items to their cart, make payments, and track their orders.

The application also provides a separate Admin Dashboard to manage products, users, and business revenue.

## ✨ Key Features

### 🛒 Customer Features
- User registration and login.
- Browse and explore available products.
- Filter products by category.
- Add products to the shopping cart.
- Secure online payment integration using Razorpay.
- View order history.
- Manage customer profile.

### 👨‍💼 Admin Features
- Admin authentication.
- Add and delete products.
- Manage user information.
- View user details using User ID.
- Monitor daily business revenue.
- View monthly and yearly revenue.
- Track overall business revenue.

## 💻 Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Java 17, Spring Boot |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Authentication | JWT, BCrypt |
| Payment Gateway | Razorpay |
| Build Tool | Maven |
| Frontend Tool | Vite |
| API Communication | REST APIs |

## 🏗️ Application Architecture

```text
       CUSTOMER / ADMIN
              |
              v
       REACT FRONTEND
              |
          REST APIs
              |
              v
       SPRING BOOT
              |
       SERVICE LAYER
              |
      REPOSITORY LAYER
              |
              v
           MYSQL
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jesikagovind/Sales-Savvy---E-commerce-Website.git
```

### 2. Frontend Setup

Navigate to the frontend project folder:

```bash
cd SalesSavvyFrontEnd-main
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

### 3. Backend Setup

Open the Spring Boot backend project in your IDE.

- Configure your MySQL database connection.
- Configure the required JWT and Razorpay credentials.
- Make sure MySQL Server is running.
- Run the Spring Boot application.

Alternatively, if Maven is available:

```bash
mvn spring-boot:run
```

### 4. Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE salessavvy;
```

Update the database connection details in your backend configuration.

Make sure the database schema is initialized according to the project's JPA configuration.

### 5. Access the Application

Open the frontend URL displayed by Vite in your browser.

## 🔐 Security Features

- JWT-based authentication.
- Role-based access for Admin and Customer.
- BCrypt password hashing.
- Backend payment signature verification.

**Note:** Keep database passwords, JWT secrets, and Razorpay credentials private. Do not upload real credentials to GitHub.

## 📸 Screenshots

Add your application screenshots here:

| Customer Home Page | Admin Dashboard |
|---|---|
| Add customer homepage screenshot | Add admin dashboard screenshot |

| Product Page | Shopping Cart |
|---|---|
| Add product page screenshot | Add cart screenshot |

## 🚀 Future Enhancements

- Product search functionality.
- Wishlist management.
- Product reviews and ratings.
- Order tracking improvements.
- Responsive design enhancements.

## 👩‍💻 Developed By

**Jesika G**

Computer Science and Engineering

GitHub: [@jesikagovind](https://github.com/jesikagovind)

---

<p align="center">
  ⭐ If you like this project, consider giving it a star!
</p>

<p align="center">
  <b>SalesSavvy – Making Online Shopping Smarter! 🛍️</b>
</p>
