# Spring Boot Web Application

## Project Description

A comprehensive e-commerce web application built with Spring Boot, featuring user authentication, product management, advanced search capabilities, and role-based access control. The application demonstrates enterprise-level practices including security configuration, RESTful API design, and responsive web interface.

## Technologies Used

- **Backend Framework**: Spring Boot 2.x
- **Web Framework**: Spring Web MVC
- **Security**: Spring Security with role-based access control
- **Database**: JPA/Hibernate ORM
- **Template Engine**: Thymeleaf
- **Frontend**: HTML5, CSS3, JavaScript
- **Build Tool**: Maven
- **Java Version**: JDK 11+

## Project Architecture

### Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/webapp/
│   │       ├── controller/        # Web controllers handling HTTP requests
│   │       ├── service/           # Business logic services
│   │       ├── repository/        # Data access layer (JPA)
│   │       ├── entity/            # JPA entity models
│   │       ├── security/          # Security configuration
│   │       └── config/            # Application configuration
│   └── resources/
│       ├── templates/             # Thymeleaf HTML templates
│       ├── static/                # CSS, JavaScript assets
│       └── application.properties # Configuration file
└── test/                          # Unit and integration tests

screenshots/                       # Application screenshots
web_app/                          # Additional web resources
```

### Key Components

- **Security Configuration**: Custom authentication and authorization setup
- **Product Management**: CRUD operations with filtering and sorting
- **User Authentication**: Login/logout with session management
- **Search Functionality**: Advanced product search with keyword matching
- **Pagination**: Efficient product listing with configurable page sizes
- **Error Handling**: Custom error pages (403, 404, 500)

## Installation Steps

### Prerequisites

- JDK 11 or higher
- Maven 3.6 or higher
- Git

### Clone & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/AYMEN-RN/TP2-Spring.git
   cd TP2-Spring
   ```

2. Install dependencies:
   ```bash
   mvn clean install
   ```

3. Build the project:
   ```bash
   mvn package
   ```

## Execution Steps

### Running the Application

1. Start the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

2. Alternative - Run the generated JAR:
   ```bash
   java -jar target/webapp-1.0.0.jar
   ```

3. Access the application:
   - Open your browser and navigate to `http://localhost:8080`
   - Login with your credentials
   - Browse products, search, filter, and manage inventory

### Default Configuration

- Server Port: 8080
- Context Path: /
- Database: Configured in `application.properties`

## Features

- ✅ User Authentication & Authorization
- ✅ Product Listing with Pagination
- ✅ Advanced Search with Filtering
- ✅ Product Sorting Options
- ✅ Product Management (Create, Read, Update, Delete)
- ✅ Role-Based Access Control
- ✅ Security Configuration with CSRF Protection
- ✅ Custom Error Pages
- ✅ Responsive UI Design
- ✅ Session Management

## Screenshots

*Application screenshots demonstrating key features such as login page, product listing, search functionality, and admin dashboard are located in the `screenshots/` directory.*

## Project Statistics

- **Total Commits**: 13
- **Build Status**: ✅ Success
- **Author**: Aymen Riani
- **Email**: aymenriani001@gmail.com

## Contributing

This is an academic project developed as part of a Spring Boot course. For improvements or bug fixes, please fork the repository and submit a pull request.

## License

This project is provided as-is for educational purposes.

---

**Author**: Aymen Riani  
**Email**: aymenriani001@gmail.com  
**Repository**: https://github.com/AYMEN-RN/TP2-Spring.git  
**Last Updated**: May 2026
