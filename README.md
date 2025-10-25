# NestJS JWT Authentication API

A robust REST API built with NestJS, TypeScript, MySQL, and JWT authentication featuring Users and Posts management.

## 🏗️ Project Architecture

### Design Pattern: Modular Layered Architecture

This project follows a **Modular Layered Architecture** pattern, which is the recommended approach for NestJS applications. Here's why this pattern was chosen:

#### Architecture Benefits

1. **Separation of Concerns**: Each module is responsible for a specific domain (Auth, Users, Posts)
2. **Scalability**: New features can be added as independent modules without affecting existing code
3. **Testability**: Each layer can be tested independently with clear boundaries
4. **Maintainability**: Changes in one module have minimal impact on others
5. **Reusability**: Services and components can be easily shared across modules

#### Layer Structure
```
├── Presentation Layer (Controllers)
│   ├── Handle HTTP requests/responses
│   ├── Input validation
│   └── Route definitions
│
├── Business Logic Layer (Services)
│   ├── Core business rules
│   ├── Data transformation
│   └── Complex operations
│
├── Data Access Layer (Repositories)
│   ├── Database operations
│   ├── Query building
│   └── Data persistence
│
└── Cross-Cutting Concerns
    ├── Authentication (Guards, Strategies)
    ├── Validation (Pipes, DTOs)
    └── Configuration (Environment, Database)
```

#### Module Organization
```
src/
├── auth/                    # Authentication module
│   ├── dto/                # Data Transfer Objects
│   ├── guards/             # JWT Auth Guards
│   ├── strategies/         # Passport Strategies
│   └── auth.module.ts
│
├── users/                   # Users module
│   ├── dto/
│   ├── entities/           # TypeORM Entities
│   └── users.module.ts
│
├── posts/                   # Posts module
│   ├── dto/
│   ├── entities/
│   └── posts.module.ts
│
└── app.module.ts           # Root module
```

### Why This Pattern?

- **NestJS Native**: Aligns with NestJS's modular design philosophy
- **Dependency Injection**: Leverages NestJS's powerful DI container
- **Clear Boundaries**: Each module has well-defined responsibilities
- **Easy Testing**: Mock dependencies at module boundaries
- **Team Collaboration**: Multiple developers can work on different modules simultaneously

## 🚀 Features

- ✅ JWT Authentication (Register/Login)
- ✅ User Management (CRUD)
- ✅ Post Management (CRUD)
- ✅ Relationship Management (Users -> Posts)
- ✅ Input Validation
- ✅ Error Handling
- ✅ E2E Testing
- ✅ API Documentation (Postman)

## 📋 Prerequisites

- Node.js (v16 or higher)
- MySQL (v8 or higher)
- npm or yarn

## 🛠️ Installation

### 1. Clone the repository
```bash
git clone <repository-url>
cd nestjs-jwt-api
```

### 2. Install dependencies
```bash
npm install
```

### 3. Database Setup

Create MySQL databases:
```sql
CREATE DATABASE nestjs_jwt_api CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE nestjs_jwt_api_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 4. Environment Configuration

Create `.env` file in the root directory:
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_DATABASE=nestjs_jwt_api

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRATION=1h

# Application
PORT=3000
NODE_ENV=development
```

Create `.env.test` for testing:
```env
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_DATABASE=nestjs_jwt_api_test

JWT_SECRET=test-secret-key
JWT_EXPIRATION=1h

PORT=3001
NODE_ENV=test
```

### 5. Run the application
```bash
# Development mode
npm run start:dev

# Production mode
npm run build
npm run start:prod
```

The API will be available at `http://localhost:3000`

## 🧪 Testing
```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 📚 API Documentation

### Authentication Endpoints

#### Register
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "username": "username",
  "password": "password123"
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

### User Endpoints (Protected)

All user endpoints require JWT token in Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

#### Get All Users
```http
GET /users
```

#### Get User by ID
```http
GET /users/:id
```

#### Update User
```http
PATCH /users/:id
Content-Type: application/json

{
  "username": "newusername"
}
```

#### Delete User
```http
DELETE /users/:id
```

### Post Endpoints (Protected)

#### Create Post
```http
POST /posts
Content-Type: application/json
Authorization: Bearer <token>

{
  "title": "Post Title",
  "content": "Post content here",
  "isPublished": true
}
```

#### Get All Posts
```http
GET /posts
Authorization: Bearer <token>
```

#### Get Post by ID
```http
GET /posts/:id
Authorization: Bearer <token>
```

#### Get Posts by User
```http
GET /posts/user/:userId
Authorization: Bearer <token>
```

#### Update Post
```http
PATCH /posts/:id
Content-Type: application/json
Authorization: Bearer <token>

{
  "title": "Updated Title",
  "content": "Updated content"
}
```

#### Delete Post
```http
DELETE /posts/:id
Authorization: Bearer <token>
```

## 📦 Postman Collection

Import the `postman_collection.json` file into Postman for complete API documentation with:
- Pre-configured requests
- Environment variables
- Automatic token management
- Example requests and responses

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: Using bcrypt with salt rounds
- **Input Validation**: DTOs with class-validator
- **Authorization Guards**: Route-level protection
- **Ownership Verification**: Users can only modify their own resources

## 📁 Project Structure
```
nestjs-jwt-api/
├── src/
│   ├── auth/
│   │   ├── dto/
│   │   ├── guards/
│   │   ├── strategies/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── auth.module.ts
│   ├── users/
│   │   ├── dto/
│   │   ├── entities/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   ├── posts/
│   │   ├── dto/
│   │   ├── entities/
│   │   ├── posts.controller.ts
│   │   ├── posts.service.ts
│   │   └── posts.module.ts
│   ├── app.module.ts
│   └── main.ts
├── test/
│   ├── auth.e2e-spec.ts
│   └── jest-e2e.json
├── .env
├── .env.test
├── postman_collection.json
├── package.json
└── README.md
```

## 🚦 Development Workflow

1. **Start Development Server**
```bash
   npm run start:dev
```

2. **Make Changes**
   - Modify code in `src/` directory
   - Hot reload is enabled

3. **Test Your Changes**
```bash
   npm run test:e2e
```

4. **Commit and Deploy**
```bash
   git add .
   git commit -m "Your message"
   git push
```

## 🐛 Troubleshooting

### Database Connection Issues
- Ensure MySQL is running
- Verify credentials in `.env`
- Check database exists

### JWT Token Issues
- Ensure token is included in Authorization header
- Format: `Bearer <token>`
- Check token hasn't expired

### Test Failures
- Ensure test database is created
- Clear test database between runs
- Check `.env.test` configuration

## 📝 License

This project is licensed under the MIT License.

## 👥 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For issues and questions, please open an issue on GitHub.
```

---

## 🎯 Final Steps

### Step 8.1: Create .gitignore

Create/update `.gitignore`:
```
# dependencies
/node_modules

# IDE
/.idea
.project
.classpath
.c9/
*.launch
.settings/
*.sublime-workspace
.vscode/*

# misc
/.sass-cache
/connect.lock
/coverage
/libpeerconnection.log
npm-debug.log
yarn-error.log
testem.log
/typings

# System Files
.DS_Store
Thumbs.db

# Environment
.env
.env.test
.env.local
.env.production

# Build
/dist
/tmp
/out-tsc

# Testing
/coverage
/.nyc_output