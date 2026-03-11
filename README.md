# 🛒 Full Stack E-Commerce Platform

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/SpringBoot-Framework-brightgreen)
![Spring MVC](https://img.shields.io/badge/SpringMVC-Architecture-green)
![React](https://img.shields.io/badge/React-Frontend-blue)
![Vite](https://img.shields.io/badge/Vite-BuildTool-purple)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![REST API](https://img.shields.io/badge/API-REST-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 Project Overview

This project is a **Full Stack E-Commerce Web Application** built using modern technologies including **React (Vite)** for the frontend, **Spring Boot + Spring MVC** for backend services, and **PostgreSQL** for database management.

The application follows the **MVC architecture pattern** and provides RESTful APIs to handle communication between the frontend and backend layers.

The goal of this project is to demonstrate how a scalable e-commerce system can be developed using **Java backend technologies combined with modern JavaScript frameworks**.

---

# 🚀 Key Highlights

- Full Stack Web Application  
- MVC Architecture Implementation  
- RESTful API Design  
- React-based Dynamic User Interface  
- PostgreSQL Database Integration  
- Clean Code using Lombok  
- Scalable Backend using Spring Boot  
- Modular Project Structure  

---

# 🧑‍💻 Technology Stack

## Frontend
- React.js
- Vite
- JavaScript (ES6+)
- HTML5
- CSS3

Frontend responsibilities include:
- Rendering product data
- Sending API requests
- Handling UI interactions
- Displaying dynamic components

---

## Backend

- Java  
- Spring Boot  
- Spring MVC  
- Lombok  
- REST APIs  
- Maven  

Backend responsibilities include:

- Business logic implementation  
- API endpoint development  
- Database communication  
- Server-side validation  

---

## Database

- PostgreSQL

Database stores:
- Product information
- Application data
- System records

---

# 🏗 System Architecture

```
Client Browser
      │
      ▼
React Frontend (Vite)
http://localhost:5174
      │
      │ REST API Requests
      ▼
Spring Boot Backend
http://localhost:5678
      │
      ▼
PostgreSQL Database
```

---

# 📂 Project Folder Structure

```
fullstack-ecommerce-springboot-react

│
├── frontend
│   │
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── services
│   │   └── App.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── backend
│   │
│   ├── src
│   │   ├── main
│   │   │   ├── java
│   │   │   │   ├── controller
│   │   │   │   ├── service
│   │   │   │   ├── repository
│   │   │   │   └── model
│   │   │
│   │   └── resources
│   │       └── application.properties
│   │
│   └── pom.xml
│
└── README.md
```

---

# ✨ Features

- Product Listing
- RESTful API Integration
- MVC Architecture
- React Component-Based UI
- PostgreSQL Data Storage
- Modular Backend Structure

---

# 🔄 Application Workflow

1. User opens the web application.

2. React frontend loads the interface.

3. User interactions trigger API calls.

4. Spring Boot backend processes requests.

5. Backend communicates with PostgreSQL.

6. Data is returned to frontend as JSON.

7. UI updates dynamically.

---

# ⚙️ Installation & Setup

## Clone Repository

```bash
git clone https://github.com/your-username/fullstack-ecommerce-springboot-react.git
```

```
cd fullstack-ecommerce-springboot-react
```

---

# Backend Setup

Navigate to backend folder:

```
cd backend
```

Run backend server:

```
mvn spring-boot:run
```

Backend runs on:

```
http://localhost:5678
```

---

# Frontend Setup

Navigate to frontend folder:

```
cd frontend
```

Install dependencies:

```
npm install
```

Start development server:

```
npm run dev
```

Frontend runs on:

```
http://localhost:5174
```

---

# 🔌 API Example

Example API request:

```
GET http://localhost:5678/products
```

Response format:

```
JSON
```

---

# 🗄 Database Configuration Example

Inside `application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce
spring.datasource.username=postgres
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# 📸 Screenshots

You can add project screenshots later.

Example structure:

```
/screenshots/homepage.png
/screenshots/products.png
```

---

# 📈 Future Improvements

- User Authentication (JWT)
- Shopping Cart
- Payment Gateway Integration
- Order Management
- Admin Dashboard
- Product Search
- Product Filtering
- Recommendation System

---

# 🔐 Security Enhancements (Future)

- JWT Authentication
- Role-based Authorization
- API Security
- Password Encryption
- Request Validation

---

# 🧠 Learning Outcomes

This project demonstrates knowledge of:

- Full Stack Development
- MVC Architecture
- REST API Development
- Database Integration
- React Component Design
- Backend Service Layer Architecture
- API Testing using Postman

---

# 👨‍💻 Author

Akash Samanta  

B.Tech – Computer Science & Engineering  
Full Stack Developer

Technologies:

Java | Spring Boot | React | PostgreSQL | REST APIs

---

# ⭐ Support

If you like this project:

⭐ Star the repository  
🍴 Fork the repository  

---

# 📜 License

This project is licensed under the MIT License.
