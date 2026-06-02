# Short Link Project

A URL shortening web application built with **C#**, **ASP.NET Core MVC**, **Entity Framework Core**, and **Clean Architecture**. This project is designed to generate, manage, and redirect short links efficiently while maintaining a clean and scalable project structure.

## 🚀 Overview

This repository contains the source code for a Short Link system that allows users to convert long URLs into shorter, more manageable links. The application is developed using **ASP.NET Core MVC** for the web interface and follows **Clean Architecture** principles to ensure separation of concerns, maintainability, and scalability. Data persistence is implemented using **Entity Framework Core** with a **Code First** approach.

## 🛠️ Technologies Used

- **Language:** C#
- **Framework:** ASP.NET Core MVC
- **Architecture:** Clean Architecture
- **ORM:** Entity Framework Core
- **Database Design:** Code First
- **Database:** SQL Server

## 💡 Key Features

- Create short links from long URLs
- Redirect users from short links to the original destination
- Store and manage generated links in a SQL Server database
- Edit and delete short link records
- Validate URLs before saving
- Clean and modular architecture for easy maintenance and extension
- MVC-based user interface for managing short links

## 📂 Project Structure
```text
├── Domain/              # Core entities and business rules
├── Application/         # Use cases, interfaces, and business logic
├── Infrastructure/      # EF Core DbContext, repositories, and database configurations
├── Web/                 # ASP.NET Core MVC UI layer
└── Migrations/          # EF Core Code First migrations
