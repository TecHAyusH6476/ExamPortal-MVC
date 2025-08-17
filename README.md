# Exam Management System

A comprehensive online examination platform built with Spring Boot backend and Angular frontend, featuring user authentication, role-based access control, quiz management, and real-time exam taking capabilities.

## 🚀 Features

### Core Functionality

- **User Management**: User registration, login, and profile management
- **Role-Based Access Control**: Admin and Normal user roles with different permissions
- **Quiz Management**: Create, update, and manage quizzes with categories
- **Question Management**: Add, edit, and organize questions with multiple choice answers
- **Exam Taking**: Real-time quiz taking with timer and automatic submission
- **Results Tracking**: View and analyze quiz results and performance

### Security Features

- JWT-based authentication
- Spring Security integration
- Password encryption
- Role-based authorization

## 🏗️ Architecture

This project follows a **full-stack architecture** with:

- **Backend**: Spring Boot REST API with MySQL database
- **Frontend**: Angular 15 SPA with Material Design
- **Database**: MySQL with JPA/Hibernate ORM
- **Authentication**: JWT tokens with Spring Security

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Java**: JDK 17 or higher
- **Maven**: 3.6+ for backend dependencies
- **Node.js**: 16+ and npm for frontend
- **MySQL**: 8.0+ database server
- **Angular CLI**: 15.2.2

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Exam
```

### 2. Backend Setup (Spring Boot)

#### Database Configuration

1. Create a MySQL database named `examportal`
2. Update database credentials in `exam/exam/src/main/resources/application.properties`:

```properties
spring.datasource.username=your_username
spring.datasource.password=your_password
```

#### Run Backend Application

```bash
cd exam/exam
mvn clean install
mvn spring-boot:run
```

The backend will start on `http://localhost:8001`

### 3. Frontend Setup (Angular)

#### Install Dependencies

```bash
npm install
```

#### Run Development Server

```bash
ng serve
```

The frontend will be available at `http://localhost:4200`

## 🗄️ Database Schema

The application uses the following main entities:

- **User**: User accounts with roles and authentication
- **Role**: User roles (ADMIN, NORMAL)
- **Category**: Quiz categories for organization
- **Quiz**: Examination tests with metadata
- **Question**: Individual questions with multiple choice answers
- **UserRole**: Many-to-many relationship between users and roles

## 🔐 API Endpoints

### Authentication

- `POST /api/auth/generate-token` - Generate JWT token
- `POST /api/auth/current-user` - Get current user details

### User Management

- `POST /api/user/` - Create new user
- `GET /api/user/{username}` - Get user by username
- `PUT /api/user/` - Update user profile

### Quiz Management (Admin Only)

- `POST /api/quiz/` - Create new quiz
- `GET /api/quiz/` - Get all quizzes
- `PUT /api/quiz/` - Update quiz
- `DELETE /api/quiz/{quizId}` - Delete quiz

### Question Management (Admin Only)

- `POST /api/question/` - Add new question
- `PUT /api/question/` - Update question
- `GET /api/question/quiz/{quizId}` - Get questions by quiz

### Category Management (Admin Only)

- `POST /api/category/` - Add new category
- `GET /api/category/` - Get all categories

## 🎯 User Roles & Permissions

### Admin User

- Create and manage quizzes
- Add/edit questions and categories
- View all users and their results
- Access admin dashboard

### Normal User

- Take quizzes
- View quiz results
- Access user dashboard
- Update profile information

## 🚀 Running the Application

### Development Mode

1. Start the backend: `mvn spring-boot:run` (from `exam/exam/`)
2. Start the frontend: `ng serve` (from root directory)
3. Access the application at `http://localhost:4200`

### Production Build

1. Build the frontend: `ng build --prod`
2. Build the backend: `mvn clean package`
3. Deploy the generated JAR file

## 🧪 Testing

### Backend Tests

```bash
cd exam/exam
mvn test
```

### Frontend Tests

```bash
ng test
ng e2e
```

## 📁 Project Structure

```
Exam/
├── exam/exam/                 # Spring Boot Backend
│   ├── src/main/java/
│   │   └── com/nagarro/exam/exam/
│   │       ├── config/        # Security & JWT configuration
│   │       ├── controller/    # REST API controllers
│   │       ├── model/         # Entity classes
│   │       ├── repo/          # Repository interfaces
│   │       └── service/       # Business logic services
│   └── src/main/resources/
│       └── application.properties
├── src/app/                   # Angular Frontend
│   ├── components/           # Reusable UI components
│   ├── pages/               # Page components
│   │   ├── admin/           # Admin-specific pages
│   │   ├── user/            # User-specific pages
│   │   └── shared/          # Shared pages (login, signup)
│   └── services/            # Angular services
└── package.json             # Frontend dependencies
```

## 🔧 Configuration

### Backend Configuration

- **Port**: 8001 (configurable in `application.properties`)
- **Database**: MySQL with connection pooling
- **JWT**: Configurable secret and expiration

### Frontend Configuration

- **Port**: 4200 (development)
- **API Base URL**: Configurable in services
- **Build Output**: `dist/` directory

## 🚀 Deployment

### Backend Deployment

1. Build the JAR: `mvn clean package`
2. Deploy the JAR to your server
3. Configure environment variables for production

### Frontend Deployment

1. Build for production: `ng build --prod`
2. Deploy the `dist/` folder to your web server
3. Configure API endpoints for production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the existing issues in the repository
2. Create a new issue with detailed information
3. Contact the development team

## 🔄 Version History

- **v1.0.0**: Initial release with basic exam functionality
- **v1.1.0**: Added JWT authentication and role-based access
- **v1.2.0**: Enhanced UI with Material Design and improved UX

---

**Built with ❤️ using Spring Boot & Angular**
