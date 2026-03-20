Library Management System (LMS) API

A single-project ASP.NET Core Web API for managing library operations, featuring JWT Authentication, Role-Based Authorization, Entity Framework Core, and LINQ-based data queries.

 Features
Authentication & Authorization

JWT-based authentication

Role-based access:

Admin

Full CRUD operations on books

User

Read-only access to book details
 Book Management

Manage books with the following fields:

Id

Title

Author

ISBN

CopiesAvailable

 Database (Entity Framework Core)

Code-first approach using EF Core

Database migrations included

Seeded with at least 5 sample books

 LINQ Queries

Retrieve books grouped by Author

Retrieve Top 3 Most Borrowed Books (mock borrowing data)

 Async Programming

Endpoint to simulate fetching book details from an external API using async/await

 API Documentation

Swagger UI available at:

/swagger

Includes:

Request/response examples

Authorization support (JWT Bearer)

 Security

All endpoints secured using JWT + Role-Based Authorization

 Tech Stack

ASP.NET Core Web API

Entity Framework Core

SQL Server

JWT Authentication

Swagger (Swashbuckle)

 Project Structure
LMS.API/
│
OAOAOAOAOA├── Controllers/
OAOA├── Data/
OAOA├── Models/
├── Services/
OAOA├── Migrations/
OA├── DTOs/
OA├── Program.cs
└── appsettings.json
OA Setup Instructions
 Clone the repository
OAOAgit clone https://github.com/your-username/lms-api.git
cd lms-api
 Configure Database
OA
Update your connection string in:
OAOA
appsettings.json
OA
Example:

"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=LMSDb;Trusted_Connection=True;"
}
OA Apply Migrations
dotnet ef database update
OA Run the Application
dotnet run
 Access Swagger

Open in browser:

https://localhost:{port}/swagger
 Authentication
Generate JWT Token

Use the login endpoint:
OA
POST /api/auth/login

Example Request:

{
  "email": "admin@example.com",
  "password": "Password123"
}
Roles
Role	Permissions
Admin	Create, Update, Delete, View Books
User	View Books Only
Using Token in Swagger

Click Authorize
OBOBOB
Enter:
OB
OBBearer <your_token>
 API Endpoints
OBBooks
OBMethod	Endpoint	Description	Role
GET	/api/books	Get all books	Admin/User
OBOBGET	/api/books/{id}	Get book by ID	Admin/User
OBOBPOST	/api/books	Create book	Admin
PUT	/api/books/{id}	Update book	Admin
OBOBDELETE	/api/books/{id}	Delete book	Admin
LINQ Queries
Endpoint	Description
GET /api/books/grouped-by-author	Books grouped by author
GET /api/books/top-borrowed	Top 3 most borrowed books
OBOBAsync Endpoint
OBEndpoint	Description
GET /api/books/external/{id}	Simulate external API call
OBOBOB Seed Data

OBOBOBThe database is pre-populated with at least 5 sample books on initial migration.

OBTesting

OBYou can test all endpoints using:

Swagger UI

Postman
CI/CD Pipeline

Azure DevOps pipeline setup for:

Build

Test
OBOBOBOB
OBOBDeployment to Azure Web Apps
OBOB
 Deliverables
OBOB
OBOB ASP.NET Core Web API Project
OAOAOAOAOA
EF Core Migrations & Seed Data

OB JWT Authentication & Role-Based Authorization

 Swagger Documentation

OB LINQ Query Endpoints

OBOBOBOBOBOBOB Async Endpoint

OBOBOBOBOBOBAuthor

Developed by [Your Name]

 License

This project is for educational purposes.
