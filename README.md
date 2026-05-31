E-Commerce Full Stack Application

A full-stack E-Commerce web application built using Spring Boot, React (Vite), Redux Toolkit, MySQL, Spring Security, JWT Authentication, and Razorpay Payment Gateway.

Features
Customer Features
User Registration & Login
JWT Authentication & Authorization
Browse Products
Product Details Page
Add to Cart
Manage Cart Items
Checkout Process
Order Placement
Order Tracking
Product Reviews & Ratings
Razorpay Payment Integration
Admin Features
Admin Dashboard
Product Management (Create, Update, Delete)
Order Management
View Customer Orders
Inventory Management
Tech Stack
Backend
Java 21
Spring Boot 3
Spring Security
Spring Data JPA
Hibernate
JWT Authentication
MySQL
Razorpay API
Maven
Frontend
React 18
Vite
Redux Toolkit
React Router
Axios
Material UI (MUI)
Tailwind CSS
React Alice Carousel
Backend Architecture
Controller Layer
      ↓
Service Layer
      ↓
Repository Layer
      ↓
MySQL Database
Main Modules
Authentication
User Management
Product Management
Cart Management
Order Management
Payment Management
Review & Rating Management
Project Structure
Backend
├── Controller
├── Service
├── Repository
├── Model
├── Config
├── Request
├── Response
└── Exception

Frontend
├── Admin
├── Customer
├── Redux Store
├── Router
├── Components
└── API Configuration
Database Configuration

Update the database credentials in:

src/main/resources/application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecom-full
spring.datasource.username=root
spring.datasource.password=root
Run Backend
git clone <repository-url>

cd My-Ecommerce-Backend-main

mvn clean install

mvn spring-boot:run

Backend runs on:

http://localhost:8485
Run Frontend
cd My-Ecommerce-FrontEnd-main

npm install

npm run dev

Frontend runs on:

http://localhost:5173
Screens Included
Home Page
Product Listing
Product Details
Cart
Checkout
Payment Success
Orders
Admin Dashboard
Product Management
Order Management
Future Improvements
Wishlist Feature
Product Search & Filters
Email Notifications
Coupon System
Cloud Image Storage
Docker Deployment
CI/CD Pipeline


Author
Musarraf Parwez
MCA Graduate | Java Full Stack Developer
