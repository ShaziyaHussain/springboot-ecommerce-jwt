# 🛒 E-Commerce Backend (Spring Boot + JWT Security)

This is a Spring Boot based **E-Commerce backend project** that demonstrates implementation of:
- Product Management (Add, View, Delete, Purchase)
- User Authentication & Authorization using **JWT (JSON Web Token)**
- Role Based Access Control (Admin & Customer)
- Secure REST APIs with Spring Security

---

## 🚀 Features

- User Signup & Signin (with password encryption)
- Role based access (ADMIN / CUSTOMER)
- Add, View, Purchase, and Delete products
- JWT Token-based Authentication
- Stateless session management
- Swagger UI integration for API testing

---

## 🏗️ Project Structure

```
📂 src/main/java/com/cdac
 ┣ 📂 controller      # REST Controllers (Product & User APIs)
 ┣ 📂 dto             # Data Transfer Objects (API Request & Response)
 ┣ 📂 entities        # JPA Entities (Product, UserEntity, Enums)
 ┣ 📂 repository      # Spring Data JPA Repositories
 ┣ 📂 security        # JWT Utils, Filters, Security Config
 ┣ 📂 service         # Business Logic Layer (ProductService, UserService)
 ┣ 📂 custom_exceptions # Custom exception handling
```

---

## ⚙️ Tech Stack

- **Spring Boot**
- **Spring Security + JWT**
- **Spring Data JPA + Hibernate**
- **MySQL / PostgreSQL**
- **Maven**
- **Swagger UI**

---

## 🔑 API Endpoints

### Public APIs
- `POST /users/signup` → Register new user
- `POST /users/signin` → Authenticate user & get JWT
- `GET /products/view` → View all products

### Admin APIs
- `POST /products/add` → Add a new product
- `DELETE /products/{id}` → Delete product

### Customer APIs
- `POST /products/purchase/{productId}?qty={qty}` → Purchase product

---

## 🛡️ Security

- Users authenticate via **JWT tokens**
- `ROLE_ADMIN` → Can add & delete products
- `ROLE_CUSTOMER` → Can purchase products
- `permitAll()` → For signup, signin, and viewing products

---

## 🧪 How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/your-username/ecommerce-backend.git
   cd ecommerce-backend
   ```
2. Configure Database in `application.properties`
3. Run the Spring Boot Application:
   ```bash
   mvn spring-boot:run
   ```
4. Access APIs:
   - Swagger UI → `http://localhost:8080/swagger-ui/index.html`
   - Products API → `http://localhost:8080/products/view`

---

## ✨ Future Enhancements

- Cart & Order Management
- Payment Gateway Integration (Stripe / Razorpay)
- Product Categories & Filtering
- Dockerization

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork and raise PRs.

---

## 📜 License

This project is licensed under the MIT License.
