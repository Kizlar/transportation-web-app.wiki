# Transportation Web Application - Backend

## Overview
This project is a role-based RESTful backend system developed using Spring Boot.  
It simulates a public transportation management system with authentication and authorization mechanisms.

The system supports the following roles:
- Passenger
- Driver
- Admin
- Public (unauthenticated users)

---

## Project Goal
The goal of this project is to design and implement a modular backend architecture that models a public transportation system.

The system aims to:
- Provide public access to route and stop information
- Enable passengers to manage profiles and transport cards
- Allow administrators to manage operational data
- Provide drivers with assigned vehicle information

---

## Tech Stack
- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Spring Security
- MySQL
- Maven

---

## Architecture
The project follows a layered architecture:

Controller → Service → Repository → MySQL

Each layer has a clear responsibility:
- Controller: Handles HTTP requests
- Service: Contains business logic
- Repository: Manages database access
