# Smart Expense Tracker – ASP.NET Core MVC

## Overview

Smart Expense Tracker is a personal finance management web application built using ASP.NET Core MVC.
The application allows users to track daily expenses, manage monthly budgets, and monitor spending habits
in a secure and structured way.

This project was built to apply real-world ASP.NET Core concepts, focusing on clean architecture,
maintainability, and practical business logic rather than just UI.

---

## Key Features

- User registration and login using ASP.NET Core Identity
- Secure, user-specific expense management
- Create, view, update, and delete expenses
- Category-based expense tracking
- Monthly budget management
- Business rule validation with budget limit warnings
- Centralized user context handling
- Structured logging to console and files
- Clean MVC architecture with a service layer

---

## Tech Stack

- Framework: ASP.NET Core MVC (.NET 6+)
- Database: SQL Server
- ORM: Entity Framework Core
- Authentication: ASP.NET Core Identity
- Logging: ILogger with Serilog (file-based logging)
- UI: Razor Views with Bootstrap
- Tools: Visual Studio, EF Core Migrations

---

## Application Architecture

The application follows a layered and maintainable structure:

- Controllers handle HTTP requests and responses
- Services contain business logic and validations
- Models represent domain entities and view models
- Data Layer uses Entity Framework Core DbContext and migrations

To avoid duplicated logic and improve readability, user-related information such as UserId
is accessed through a dedicated service instead of being repeatedly extracted from claims
inside controllers.

---

## Authentication and Authorization

- Authentication is implemented using ASP.NET Core Identity
- Each user can only access and manage their own data
- Claims-based authentication is used to identify the logged-in user
- The application structure supports future role-based authorization

---

## Business Logic Highlights

- Expenses are validated against the user’s monthly budget
- Warning logs are generated when budget limits are exceeded
- Server-side validation is implemented using ModelState
- Database transactions are used where data consistency is important

---

## Logging

The application uses structured logging to track:

- Important user actions
- Business rule violations
- Application flow for debugging and monitoring

Logs are written to:
- Console during development
- Rolling log files using Serilog

This reflects common logging practices used in real-world applications.

---

## Error Handling and Validation

- Model validation using Data Annotations
- Server-side validation messages displayed in the UI
- Clear separation between validation logic and presentation

---

## How to Run the Project

1. Clone or download the repository
2. Open the solution in Visual Studio
3. Update the database connection string in appsettings.json
4. Run EF Core migrations:

   Update-Database

5. Run the application and register a new user

---

## What This Project Demonstrates

- Strong understanding of ASP.NET Core MVC fundamentals
- Clean separation of concerns
- Real-world authentication and authorization patterns
- Practical use of Entity Framework Core
- Awareness of logging, validation, and maintainability

---

## Future Enhancements

- Expense analytics and reporting
- Pagination and advanced filtering
- Role-based access (Admin/User)
- Exporting expenses to CSV or PDF

---

## Author

Developed by Mohamad Anas M
.NET Developer with experience in building clean, maintainable, and scalable web applications.

---

## Final Note

This project is intentionally kept simple, realistic, and maintainable.
The focus is on demonstrating strong backend fundamentals and real-world development practices rather than over-engineering.
