📚 Online Book Store – Spring Boot


A full-stack Online Book Store built using Java, Spring Boot, Spring MVC, Spring Security, and Thymeleaf. This application enables users to browse and purchase books online and provides an admin dashboard to manage inventory and orders.

📸 Project Preview

/images
   ├── home_page.png
   ├── book_details.png
   ├── cart_page.png
   ├── admin_dashboard.png

🧾 Table of Contents

Overview

Objectives

Technologies Used

Features

System Architecture

Folder Structure

API Documentation

How to Run

Credentials

Future Enhancements

Author

🔍 Overview

The Online Book Store system offers a complete bookstore experience. Users can browse books, perform searches, add books to their cart, checkout, and track order history. Admins can manage books, users, and process orders.

The system is built to be scalable, secure, modular, and easily customizable for real-world use.

🎯 Objectives

Build an intuitive and responsive online book store

Implement secure authentication and authorization

Provide advanced search and filtering

Allow cart management & secure checkout

Provide admin functionalities for inventory & user management

Use a maintainable and scalable Spring Boot architecture

🛠️ Technologies Used
Component	Technology
Backend	Java, Spring Boot, Spring MVC
Security	Spring Security
ORM	Spring Data JPA & Hibernate
Database	H2 (in-memory)
Frontend	Thymeleaf
Build Tool	Maven
Version Control	Git
✨ Features
👤 User Features

Register & login securely

Browse books by title, author, or category

Fast search functionality

Add books to shopping cart

Checkout with order summary

View past order history

🔐 Admin Features

Admin login

Add, update, delete books

Manage stock levels

View & process customer orders

Manage users

🧩 System Architecture

Follows a 3-layered architecture:

Controller Layer  → Handles user requests
Service Layer     → Business logic & validation
Repository Layer  → Database operations via JPA


Entities:

Book

User

CartItem

Order

OrderItem

📂 Folder Structure
OnlineBookStore/
│
├── src/main/java/com/bookstore
│   ├── controller
│   │     ├── BookController.java
│   │     ├── CartController.java
│   │     ├── AuthController.java
│   │     └── AdminController.java
│   │
│   ├── entity
│   │     ├── Book.java
│   │     ├── User.java
│   │     ├── CartItem.java
│   │     ├── Order.java
│   │     └── OrderItem.java
│   │
│   ├── service
│   │     ├── BookService.java
│   │     ├── CartService.java
│   │     ├── OrderService.java
│   │     └── UserService.java
│   │
│   ├── repository
│   │     ├── BookRepository.java
│   │     ├── UserRepository.java
│   │     ├── CartRepository.java
│   │     └── OrderRepository.java
│   │
│   └── security
│         ├── WebSecurityConfig.java
│         └── CustomUserDetailsService.java
│
├── src/main/resources
│   ├── templates (Thymeleaf)
│   ├── static (CSS/JS)
│   └── application.properties
│
└── pom.xml

📘 API Documentation
Books
Method	Endpoint	Description
GET	/books	Get all books
GET	/books/{id}	Get book by ID
POST	/admin/books	Add new book (Admin)
PUT	/admin/books/{id}	Update book (Admin)
DELETE	/admin/books/{id}	Delete book (Admin)
Cart
Method	Endpoint	Description
GET	/cart	View cart
POST	/cart/add/{bookId}	Add book to cart
POST	/cart/remove/{id}	Remove item
Orders
Method	Endpoint	Description
POST	/order/checkout	Place order
GET	/order/history	View past orders
Authentication
Method	Endpoint	Description
GET	/login	User login
POST	/register	Create new account
▶️ How to Run
1. Clone the repository
git clone <repository-url>

2. Navigate to the project
cd OnlineBookStore

3. Build
mvn clean install

4. Run
mvn spring-boot:run

5. Open in browser
http://localhost:8080/

🔒 Default Credentials
👤 User

Email: user@example.com

Password: user123

🔐 Admin

Email: admin@example.com

Password: admin123

(Modify these as needed.)

🚀 Future Enhancements

Add payment gateway integration

Add review & rating system

Add wishlist

Add email notifications

Move database to MySQL/PostgreSQL

Add REST API version (without UI)

