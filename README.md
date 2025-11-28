{"id":"66742","variant":"standard","title":"Takeout-sky README.md"}
# Takeout-sky
A full-stack takeaway management system, including **Frontend (Vue 3 + Element Plus)** and **Backend (Spring Cloud + Spring Boot + MySQL)**.

---

## 📂 Project Structure
```
takeout-sky/
├── frontend/                   # Vue 3 frontend
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/                    # Spring Cloud microservices
│   ├── common/                 # Common module (POJOs, utils)
│   ├── service-employee/       # Employee microservice
│   ├── service-dish/           # Dish microservice
│   ├── service-setmeal/        # Setmeal microservice
│   ├── service-order/          # Order microservice
│   ├── service-user/           # User microservice
│   ├── gateway/                # API Gateway
│   ├── config/                 # Nacos configuration server or shared configs
│   └── pom.xml
└── README.md
```

---

## 💻 Frontend
- Built with **Vue 3**, **Element Plus**, and **Vite**.
- Features:
  - Employee management
  - Menu & order management
  - Shopping cart
  - User login & profile

### Install dependencies
```bash
cd frontend
npm install
```

### Run development server
```bash
npm run dev
```

### Build for production
```bash
npm run build
npm run preview
```

---

## 🖥️ Backend (Spring Cloud Microservices)
- Multiple microservices built with **Spring Boot**.
- Each service can have its own database (or share a database if configured).
- Microservices:
  - Employee Service
  - Dish Service
  - Setmeal Service
  - Order Service
  - User Service
  - Gateway (API routing)
  - Nacos (configuration & service discovery)

### Configure database
Each microservice has its own `application.yml`. Example:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/service_db?useSSL=false&serverTimezone=UTC
    username: root
    password: your_password
```

### Run services
1. Start **Nacos** (service registry & configuration).
2. Run each microservice individually:
```bash
cd backend/service-employee
mvn spring-boot:run
```
Repeat for other services.  
3. Start **Gateway** last.

- Default gateway URL: `http://localhost:8080`  
- Frontend API requests point to the gateway by default.

---

## ⚡ Notes
- Ensure **Nacos** is running before starting microservices.
- If using Docker for services, update `application.yml` to match container database settings.
- This project is for demo purposes and uses sample data.
- Do **not** upload sensitive configurations (like passwords or Nacos shared configs) to GitHub.

---

## 📌 GitHub Upload Tips
- Add `.gitignore` to ignore `.idea/`, `target/`, `node_modules/`, and Nacos sensitive config files.
- Commit the frontend, backend code, and README.md.
- Example `.gitignore` entries:
```
*.iml
*.log
.idea/
target/
node_modules/
config/application-*.yml
```
