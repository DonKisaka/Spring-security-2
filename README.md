# 🔐 Secure Authentication API

A robust, production-ready Spring Boot REST API featuring comprehensive user authentication, email verification, and JWT-based security. Built with modern Java practices and enterprise-grade security patterns.

![Java](https://img.shields.io/badge/Java-24-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.5-brightgreen?style=for-the-badge&logo=spring)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![JWT](https://img.shields.io/badge/JWT-Authentication-red?style=for-the-badge&logo=jsonwebtokens)
![Maven](https://img.shields.io/badge/Maven-Build%20Tool-yellow?style=for-the-badge&logo=apachemaven)

## 🚀 Features

### 🔑 Authentication & Authorization
- **JWT Token-based Authentication** - Stateless, scalable authentication
- **Secure Password Hashing** - BCrypt encryption for user passwords
- **Role-based Access Control** - Spring Security integration
- **Token Expiration Management** - Configurable JWT expiration times

### 📧 Email Verification System
- **Email Verification Workflow** - Secure account activation process
- **Verification Code Generation** - 6-digit random code system
- **Code Expiration** - 15-minute expiration window for security
- **Resend Functionality** - Users can request new verification codes
- **HTML Email Templates** - Professional, styled email notifications

### 🛡️ Security Features
- **CORS Configuration** - Cross-origin request handling
- **JWT Filter Chain** - Custom authentication filter implementation
- **Password Validation** - Secure password requirements
- **Account Status Management** - Enable/disable user accounts
- **Input Validation** - Comprehensive request validation

### 🗄️ Data Management
- **PostgreSQL Integration** - Production-ready database
- **JPA/Hibernate ORM** - Efficient data persistence
- **Repository Pattern** - Clean data access layer
- **Database Migrations** - Automatic schema updates

## 🏗️ Architecture

### Tech Stack
- **Backend Framework**: Spring Boot 3.5.5
- **Security**: Spring Security 6 with JWT
- **Database**: PostgreSQL with JPA/Hibernate
- **Build Tool**: Maven
- **Java Version**: 24 (Latest LTS)
- **Email Service**: Spring Mail with SMTP

### Key Components

```
src/
├── main/java/com/example/demo/
│   ├── config/           # Security & JWT configuration
│   ├── controller/       # REST API endpoints
│   ├── dto/             # Data Transfer Objects
│   ├── model/           # JPA entities
│   ├── Service/         # Business logic layer
│   └── responses/       # API response models
```

## 📡 API Endpoints

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/auth/signup` | Register new user | ❌ |
| `POST` | `/auth/login` | User authentication | ❌ |
| `POST` | `/auth/verify` | Verify email with code | ❌ |
| `POST` | `/auth/resend` | Resend verification code | ❌ |

### User Management Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `GET` | `/users/me` | Get current user profile | ✅ |
| `GET` | `/users/` | Get all users | ✅ |

## 🚀 Quick Start

### Prerequisites
- Java 24 or higher
- PostgreSQL database
- Maven 3.6+
- SMTP email service (Gmail recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd demo
   ```

2. **Configure Environment Variables**
   Create a `.env` file in the root directory:
   ```properties
   SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/your_database
   SPRING_DATASOURCE_USERNAME=your_username
   SPRING_DATASOURCE_PASSWORD=your_password
   JWT_SECRET_KEY=your_jwt_secret_key_here
   SUPPORT_EMAIL=your_email@gmail.com
   APP_PASSWORD=your_app_password
   ```

3. **Build and Run**
   ```bash
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```

4. **Access the API**
   - Base URL: `http://localhost:8080`
   - API Documentation: Available via Swagger (if configured)

## 🔧 Configuration

### Database Setup
The application uses PostgreSQL with automatic schema generation. Configure your database connection in the environment variables.

### JWT Configuration
- **Secret Key**: Configurable via environment variable
- **Expiration**: 1 hour (3600000 ms) - configurable in `application.properties`
- **Algorithm**: HMAC SHA-256

### Email Configuration
- **Provider**: Gmail SMTP (configurable)
- **Port**: 587 with STARTTLS
- **Authentication**: Required

## 📊 Key Implementation Highlights

### Security Implementation
```java
@Configuration
@EnableWebSecurity
public class SecurityConfiguration {
    // Custom JWT filter chain
    // CORS configuration
    // Password encoder setup
    // Authentication manager configuration
}
```

### JWT Service
```java
@Service
public class JwtService {
    // Token generation and validation
    // Claims extraction
    // Expiration management
}
```

### Email Verification Flow
1. User registers → Account created (disabled)
2. Verification code sent via email
3. User enters code → Account activated
4. User can now authenticate

## 🧪 Testing

Run the test suite:
```bash
./mvnw test
```

The project includes:
- Unit tests for services
- Integration tests for controllers
- Security configuration tests

## 🔒 Security Considerations

- **Password Encryption**: BCrypt with salt
- **JWT Secret**: Environment-based configuration
- **Email Verification**: Prevents spam registrations
- **Code Expiration**: Limits verification window
- **Input Validation**: Prevents injection attacks
- **CORS Policy**: Configurable cross-origin access

## 📈 Performance Features

- **Stateless Authentication**: JWT tokens for scalability
- **Database Indexing**: Optimized queries on email/username
- **Connection Pooling**: Efficient database connections
- **Lazy Loading**: JPA optimization for large datasets

## 🚀 Deployment Ready

This application is production-ready with:
- Environment-based configuration
- Docker containerization support
- Health check endpoints
- Logging configuration
- Error handling and validation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Your Name**
- LinkedIn: [Your LinkedIn Profile]
- Email: [Your Email]
- Portfolio: [Your Portfolio Website]

---

*This project demonstrates proficiency in Spring Boot, Spring Security, JWT authentication, email services, PostgreSQL, and modern Java development practices. Built with clean architecture principles and enterprise-grade security patterns.*
