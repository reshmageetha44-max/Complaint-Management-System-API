# Complaint Management System – Backend API

A RESTful backend application developed using **Java, Spring Boot, Spring Security, MongoDB and JWT Authentication**. This system allows users to register, log in, raise complaints, track complaint status and submit feedback. Support staff can manage complaints, update their status and monitor complaint history.

## 🚀 Live Deployment

- **Backend API:** https://complaint-management-system-completed.onrender.com
- **Swagger UI:** https://complaint-management-system-completed.onrender.com/swagger-ui/index.html
- **API Documentation:** https://complaint-management-system-completed.onrender.com/v3/api-docs
- **GitHub Repository:** https://github.com/reshmageetha44-max/Complaint-Management-System-API

## 🛠️ Technologies Used

- Java 17
- Spring Boot 3.4.2
- Spring Web
- Spring Data MongoDB
- Spring Security
- JWT Authentication
- BCrypt Password Encryption
- MongoDB Atlas
- Maven
- Swagger / OpenAPI
- REST API

## ✨ Features

- User Registration and Login
- JWT-based Authentication
- Role-based Authorization (USER and SUPPORT)
- Create and Manage Complaints
- View Personal Complaint History
- Track Complaint Status
- Support Staff Complaint Management
- Update Complaint Status
- Service Level Agreement (SLA) Configuration
- Complaint Audit Logs
- Customer Feedback and Ratings
- MongoDB Database Integration
- Global Exception Handling

## 🔐 User Roles

| Role | Permissions |
|---|---|
| USER | Register, login, create complaints, view own complaints and submit feedback |
| SUPPORT | View all complaints, update complaint status, view audit logs and manage SLA |

## 📌 API Endpoints

### Authentication APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | User login | Public |
| GET | `/api/auth/csrf` | CSRF status information | Public |

### Complaint APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/complaints` | Create a new complaint | USER |
| GET | `/api/complaints/my` | Get logged-in user's complaints | USER |
| GET | `/api/complaints/{id}` | Get complaint by ID | USER (Owner) |

### Support APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/support/complaints` | View all complaints | SUPPORT |
| PATCH | `/api/support/complaints/{id}/status` | Update complaint status | SUPPORT |
| GET | `/api/support/complaints/{id}/audit-logs` | View complaint audit history | SUPPORT |
| GET | `/api/support/workflow-config` | View workflow configuration | SUPPORT |
| PUT | `/api/support/workflow-config/sla` | Update SLA hours | SUPPORT |

### Feedback APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/feedback/complaints/{complaintId}` | Submit feedback for a closed complaint | USER |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check backend application status |

## 🔑 Authentication

This application uses JWT (JSON Web Token) authentication.

1. Register a new user.
2. Log in using registered credentials.
3. Receive the JWT token in the login response.
4. Include the token in the Authorization header for protected APIs.

**Authorization Header:**

`Authorization: Bearer <your-jwt-token>`

## 🗄️ Database

MongoDB Atlas is used for persistent data storage.

Collections include:

- users
- complaints
- feedbacks
- audit_logs
- workflow_config
- counters
- revoked_tokens

## ⚙️ Run Locally

### Prerequisites

- Java 17 or later
- MongoDB Atlas account or local MongoDB
- Git
- VS Code

### 1. Clone Repository

```bash
git clone https://github.com/reshmageetha44-max/Complaint-Management-System-API.git
```

### 2. Open Project

```bash
cd Complaint-Management-System-API
```

### 3. Configure Environment Variables

Set the following variables in PowerShell:

```powershell
$env:MONGODB_URI="your_mongodb_connection_string"
$env:JWT_SECRET="your_base64_encoded_secret"
$env:JWT_EXPIRATION_MS="86400000"
$env:DEFAULT_SLA_HOURS="48"
```

### 4. Run the Application

```powershell
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

The backend will run at:

`http://localhost:8080`

Swagger documentation:

`http://localhost:8080/swagger-ui/index.html`

## 📂 Project Structure

```text
Complaint-Management-System-API/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/complaintmanagement/
│       │       ├── config/
│       │       ├── controller/
│       │       ├── dto/
│       │       ├── exception/
│       │       ├── model/
│       │       ├── repository/
│       │       ├── security/
│       │       └── service/
│       │
│       └── resources/
│
├── .env.example
├── .gitignore
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 👩‍💻 Developed By

**Reshma**

GitHub: https://github.com/reshmageetha44-max

---

⭐ If you find this project useful, feel free to explore the repository and its API documentation.