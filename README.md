# EnterpriseCRM

EnterpriseCRM is a scalable, secure, and modular **Enterprise Customer Relationship Management (CRM)** system built using **ASP.NET Core 8** and **Microsoft SQL Server**.  
It is designed following **enterprise architecture principles**, clean separation of concerns, and modern .NET best practices.

---

## 🚀 Tech Stack

- **Framework:** ASP.NET Core 8 (MVC / Web API)
- **Language:** C#
- **Database:** Microsoft SQL Server (MSSQL)
- **ORM:** Entity Framework Core 8
- **Architecture:** Clean Architecture + Repository Pattern
- **Authentication:** ASP.NET Core Identity / JWT (optional)
- **Frontend:** Razor Views / API-ready (SPA friendly)
- **Logging:** Serilog
- **Validation:** Data Annotations + Fluent Validation (optional)
- **Dependency Injection:** Built-in .NET DI
- **API Documentation:** Swagger (OpenAPI)

---

## 🧱 Architecture Overview

EnterpriseCRM
│
├── EnterpriseCRM.Web        → UI Layer (MVC / API)
├── EnterpriseCRM.Application → Business Logic
├── EnterpriseCRM.Domain     → Core Domain Models
├── EnterpriseCRM.Infrastructure → Data Access & External Services
└── EnterpriseCRM.Tests      → Unit & Integration Tests

### Key Principles
- Separation of Concerns
- SOLID Principles
- Testability
- Maintainability
- Scalability

---

## 📦 Features

- Customer Management (CRUD)
- Leads & Opportunities
- Role-based Authorization
- Audit Logging
- Search & Filtering
- Pagination & Sorting
- Soft Deletes
- Exception Handling Middleware
- Centralized Validation
- RESTful APIs

---

## ⚙️ Prerequisites

Ensure you have the following installed:

- .NET SDK **8.0**
- Microsoft SQL Server 2019+
- SQL Server Management Studio (SSMS)
- Visual Studio 2022 / VS Code

---

## 🛠️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/EnterpriseCRM.git
cd EnterpriseCRM


⸻

2️⃣ Configure Database Connection

Update appsettings.json:

"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=EnterpriseCRMDB;Trusted_Connection=True;TrustServerCertificate=True;"
}


⸻

3️⃣ Apply Database Migrations

dotnet ef database update


⸻

4️⃣ Run the Application

dotnet run

Application will be available at:

https://localhost:5001


⸻

🔐 Authentication & Authorization
	•	Role-based access control (Admin, Manager, User)
	•	Secure password hashing
	•	JWT-ready for API usage
	•	Policy-based authorization

⸻

🧪 Testing

Run tests using:

dotnet test

Includes:
	•	Unit Tests
	•	Repository Tests
	•	Business Logic Tests

⸻

📄 API Documentation

Swagger UI is available at:

/swagger

Automatically generated from controllers and models.

⸻

📈 Performance & Scalability
	•	Async/Await throughout
	•	Optimized EF Core queries
	•	Indexing support
	•	Ready for caching (Redis)
	•	Cloud deployable (Azure / AWS)

⸻

🏗️ Future Enhancements
	•	Multi-tenancy support
	•	Microservices decomposition
	•	Event-driven architecture
	•	CQRS implementation
	•	GraphQL support
	•	Frontend SPA (Angular / React)

⸻

🤝 Contributing

Contributions are welcome.
	1.	Fork the repository
	2.	Create a feature branch
	3.	Commit your changes
	4.	Submit a Pull Request

⸻

📜 License

This project is licensed under the MIT License.

⸻

👤 Author

Regved
Enterprise Software Engineer
.NET | Cloud | Distributed Systems

⸻

⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub.

---
