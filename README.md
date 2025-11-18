# Invoice Generator - NestJS Boilerplate

A production-ready NestJS boilerplate with JWT authentication, Prisma ORM, and PostgreSQL.

## 🚀 Features

- 🔐 JWT Authentication with role-based access control
- 🗄️ Type-safe PostgreSQL queries with Prisma ORM
- 📝 Request validation with class-validator
- 🎨 ESLint, Prettier, and TypeScript configured
- 📚 Auto-generated Swagger/OpenAPI documentation
- 🛡️ Global exception filters and CORS
- 📊 Custom logging service
- 🔄 Standardized API responses
- ✅ Jest testing setup
- 🧩 Modular NestJS architecture

## 🛠️ Tech Stack

**Framework:** NestJS 10 | **Language:** TypeScript 5 | **Database:** PostgreSQL + Prisma 5
**Auth:** JWT + Passport.js | **Validation:** class-validator | **Docs:** Swagger/OpenAPI

## 📁 Project Structure

```
src/
├── common/          # Shared utilities (decorators, filters, interceptors, logger, prisma)
├── config/          # Configuration modules (app, database, jwt)
├── modules/         # Feature modules (auth, users)
├── app.controller.ts # Health check endpoints
├── app.module.ts    # Root module
└── main.ts          # Bootstrap
```

## 🏁 Quick Start

### Prerequisites

- Node.js 18+
- PostgreSQL
- Yarn

### Installation

```bash
git clone <repository-url>
cd invoice-generator
yarn install
cp .env.example .env  # Configure database credentials
yarn prisma:generate && yarn prisma:migrate && yarn prisma:seed
yarn dev
```

**API:** `http://localhost:3000/api/v1` | **Docs:** `http://localhost:3000/api/docs`

**Default Login:** `admin@example.com` / `Admin@123`

## 📖 API Endpoints

### Authentication

- `POST /api/v1/auth/register` - Register user
- `POST /api/v1/auth/login` - Login user

### Users (JWT required)

- `GET /api/v1/users` - List users (paginated)
- `GET /api/v1/users/:id` - Get user by ID
- `PATCH /api/v1/users/:id` - Update user (ADMIN only)
- `DELETE /api/v1/users/:id` - Soft delete (ADMIN only)
- `DELETE /api/v1/users/:id/permanent` - Hard delete (ADMIN only)

### Health

- `GET /api/v1` - Welcome message
- `GET /api/v1/health` - Health check

## 🔧 Configuration

### Environment Variables

```env
NODE_ENV=development
PORT=3000
DATABASE_URL="postgresql://user:pass@localhost:5432/db"
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN=7d
API_PREFIX=api/v1
```

### Database Schema

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  firstName String?
  lastName  String?
  role      UserRole @default(USER)
  status    UserStatus @default(ACTIVE)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  deletedAt DateTime?
}

enum UserRole { ADMIN USER }
enum UserStatus { ACTIVE INACTIVE SUSPENDED }
```

## 📜 Scripts

```bash
yarn dev              # Development server
yarn build            # Production build
yarn start:prod       # Run production build
yarn test             # Run tests
yarn lint             # Lint code
yarn format           # Format code
yarn prisma:studio    # Open Prisma Studio
```

## 🧪 API Testing

```bash
# Register
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@test.com","password":"Pass123","firstName":"John","lastName":"Doe"}'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"Admin@123"}'

# Get users (use token from login)
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/v1/users
```

## 📚 Resources

- **[📖 Detailed Documentation](./DOCUMENTATION.md)** - Comprehensive guides
- **[Swagger UI](http://localhost:3000/api/docs)** - Interactive API docs
- **[NestJS Docs](https://docs.nestjs.com)** - Framework documentation
- **[Prisma Docs](https://www.prisma.io/docs)** - Database toolkit docs

## 📄 License

MIT License

## Features

- 🔐 **JWT Authentication** - Secure authentication with Passport.js
- 🗄️ **Prisma ORM** - Type-safe database access with PostgreSQL
- 📝 **Validation** - Request validation using class-validator
- 🎨 **Code Quality** - ESLint and Prettier configured
- 📚 **API Documentation** - Swagger/OpenAPI documentation
- 🛡️ **Security** - Role-based access control (RBAC)
- 🔄 **Error Handling** - Global exception filters
- 📊 **Logging** - Custom logging service
- 🚀 **Response Formatting** - Standardized API responses
- ✅ **Best Practices** - Following NestJS code review guidelines

## Tech Stack

- **Framework**: NestJS 10
- **Language**: TypeScript 5
- **Database**: PostgreSQL with Prisma
- **Authentication**: JWT with Passport
- **Validation**: class-validator & class-transformer
- **Documentation**: Swagger/OpenAPI
- **Code Quality**: ESLint & Prettier

## Project Structure

```
src/
├── common/                    # Shared modules
│   ├── decorators/           # Custom decorators
│   │   ├── public.decorator.ts
│   │   └── pagination.decorator.ts
│   ├── filters/              # Exception filters
│   │   └── http-exception.filter.ts
│   ├── interceptors/         # Interceptors
│   │   ├── transform.interceptor.ts
│   │   └── logging.interceptor.ts
│   ├── logger/               # Logging service
│   │   └── logger.service.ts
│   └── prisma/               # Prisma module
│       ├── prisma.module.ts
│       └── prisma.service.ts
├── config/                    # Configuration files
│   ├── app.config.ts
│   ├── database.config.ts
│   └── jwt.config.ts
├── modules/                   # Feature modules
│   ├── auth/                 # Authentication module
│   │   ├── decorators/
│   │   ├── dto/
│   │   ├── guards/
│   │   ├── interfaces/
│   │   ├── strategies/
│   │   ├── auth.controller.ts
│   │   ├── auth.module.ts
│   │   └── auth.service.ts
│   └── users/                # Users module
│       ├── dto/
│       ├── users.controller.ts
│       ├── users.module.ts
│       └── users.service.ts
├── app.module.ts
└── main.ts
```

## Architecture Overview

### Application Bootstrap (`main.ts`)

The application entry point configures:

- **Global Validation Pipe** - Automatic DTO validation
- **Global Exception Filter** - Centralized error handling
- **Global Interceptors** - Response transformation and logging
- **CORS** - Cross-Origin Resource Sharing enabled
- **Swagger Documentation** - Auto-generated API docs
- **Environment Configuration** - Type-safe config management

### Module Structure

#### 1. **Auth Module** (`src/modules/auth/`)

Handles user authentication and authorization.

**Key Components:**

- `auth.controller.ts` - Login and registration endpoints
- `auth.service.ts` - Authentication business logic
- `jwt.strategy.ts` - JWT validation strategy
- `jwt-auth.guard.ts` - JWT authentication guard with public route support
- `roles.guard.ts` - Role-based access control guard
- `@Public()` decorator - Mark routes as public (no auth required)
- `@CurrentUser()` decorator - Extract current user from request
- `@Roles()` decorator - Specify required roles for routes

**Features:**

- User registration with password hashing (bcrypt)
- Login with email/password
- JWT token generation and validation
- Role-based authorization (ADMIN, USER)

#### 2. **Users Module** (`src/modules/users/`)

Manages user CRUD operations.

**Key Components:**

- `users.controller.ts` - User endpoints with pagination
- `users.service.ts` - User business logic
- `update-user.dto.ts` - Update validation schema

**Features:**

- List users with pagination
- Get user by ID
- Update user (admin only)
- Soft delete user (admin only)
- Password excluded from responses

#### 3. **Prisma Module** (`src/common/prisma/`)

Database abstraction layer.

**Key Components:**

- `prisma.service.ts` - Prisma client with lifecycle hooks
- `prisma.module.ts` - Global module for database access

**Features:**

- Auto-connect on module init
- Auto-disconnect on module destroy
- Type-safe database queries
- Migration support

### Common Utilities

#### Decorators (`src/common/decorators/`)

- **`@Public()`** - Bypass JWT authentication
- **`@CurrentUser()`** - Get authenticated user data
- **`@Roles(...roles)`** - Require specific user roles
- **`@ApiPagination()`** - Extract pagination params

#### Filters (`src/common/filters/`)

- **`AllExceptionsFilter`** - Catches all exceptions and formats error responses
  - Logs errors with stack traces
  - Returns standardized error format
  - Handles both HTTP and unexpected exceptions

#### Interceptors (`src/common/interceptors/`)

- **`TransformInterceptor`** - Wraps successful responses in standard format:
  ```json
  {
    "statusCode": 200,
    "message": "Success",
    "data": { ... },
    "timestamp": "2025-11-17T10:00:00.000Z"
  }
  ```
- **`LoggingInterceptor`** - Logs all HTTP requests with:
  - Method and URL
  - Status code
  - Response time

#### Logger Service (`src/common/logger/`)

Custom logging service with:

- Timestamped logs
- Context tracking
- Environment-aware debug/verbose logs
- Error logging with stack traces

### Configuration (`src/config/`)

Type-safe configuration modules:

**`app.config.ts`** - Application settings

```typescript
{
  nodeEnv: 'development',
  port: 3000,
  apiPrefix: 'api/v1'
}
```

**`database.config.ts`** - Database connection

```typescript
{
  url: 'postgresql://...';
}
```

**`jwt.config.ts`** - JWT settings

```typescript
{
  secret: 'your-secret',
  expiresIn: '7d'
}
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL database
- Yarn (package manager)

### Installation

1. **Clone the repository**

   ```bash
   cd invoice-generator
   ```

2. **Install dependencies**

   ```bash
   yarn install
   ```

3. **Configure environment variables**

   ```bash
   cp .env.example .env
   ```

   Update `.env` with your configuration:

   ```env
   NODE_ENV=development
   PORT=3000
   DATABASE_URL="postgresql://username:password@localhost:5432/invoice_generator?schema=public"
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   JWT_EXPIRES_IN=7d
   API_PREFIX=api/v1
   ```

4. **Setup database**

   ```bash
   # Generate Prisma client
   yarn prisma:generate

   # Run migrations
   yarn prisma:migrate

   # Seed database with admin user
   yarn prisma:seed
   ```

5. **Start development server**
   ```bash
   yarn dev
   ```

The API will be available at `http://localhost:3000/api/v1`

## API Documentation

Swagger documentation is available at: `http://localhost:3000/api/docs`

## Default Credentials

After running the seed script, you can login with:

- **Email**: admin@example.com
- **Password**: Admin@123

## Available Scripts

```bash
# Development
yarn dev                # Start with watch mode (recommended)
yarn start:dev          # Start with watch mode (alternative)
yarn start:debug        # Start with debug mode

# Build
yarn build              # Build for production
yarn start:prod         # Start production build

# Code Quality
yarn lint               # Lint code
yarn format             # Format code with Prettier

# Testing
yarn test               # Run unit tests
yarn test:watch         # Run tests in watch mode
yarn test:cov           # Generate coverage report
yarn test:e2e           # Run e2e tests

# Database
yarn prisma:generate    # Generate Prisma client
yarn prisma:migrate     # Run database migrations
yarn prisma:studio      # Open Prisma Studio
yarn prisma:seed        # Seed database
```

## API Endpoints

### Public Endpoints

| Method | Endpoint         | Description                   |
| ------ | ---------------- | ----------------------------- |
| GET    | `/api/v1`        | Welcome message with API info |
| GET    | `/api/v1/health` | Health check endpoint         |

### Authentication

| Method | Endpoint                | Description       | Auth Required |
| ------ | ----------------------- | ----------------- | ------------- |
| POST   | `/api/v1/auth/register` | Register new user | No            |
| POST   | `/api/v1/auth/login`    | Login user        | No            |

### Users

| Method | Endpoint            | Description               | Auth Required | Role Required |
| ------ | ------------------- | ------------------------- | ------------- | ------------- |
| GET    | `/api/v1/users`     | Get all users (paginated) | Yes           | -             |
| GET    | `/api/v1/users/:id` | Get user by ID            | Yes           | -             |
| PATCH  | `/api/v1/users/:id` | Update user               | Yes           | ADMIN         |
| DELETE | `/api/v1/users/:id` | Delete user (soft)        | Yes           | ADMIN         |

## Authentication

This boilerplate uses JWT tokens for authentication:

1. Register or login to get an access token
2. Include the token in the Authorization header:
   ```
   Authorization: Bearer <your-token>
   ```

### Quick Test Examples

**Register a new user:**

```bash
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "Password@123",
    "firstName": "John",
    "lastName": "Doe"
  }'
```

**Login:**

```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "Admin@123"
  }'
```

**Access protected route:**

```bash
curl -X GET http://localhost:3000/api/v1/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Role-Based Access Control

Available roles:

- `USER` - Standard user
- `ADMIN` - Administrator with elevated privileges

Use the `@Roles()` decorator to protect routes:

```typescript
@Roles(UserRole.ADMIN)
@Get('admin-only')
adminRoute() {
  return 'Only admins can access this';
}
```

## Database Schema

### User Model

```prisma
model User {
  id        String      @id @default(uuid())
  email     String      @unique
  password  String
  firstName String?
  lastName  String?
  role      UserRole    @default(USER)
  status    UserStatus  @default(ACTIVE)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt
  deletedAt DateTime?   // For soft deletes
}

enum UserRole {
  ADMIN
  USER
}

enum UserStatus {
  ACTIVE
  INACTIVE
  SUSPENDED
}
```

**Field Descriptions:**

- `id` - UUID primary key
- `email` - Unique user email
- `password` - Hashed password (bcrypt)
- `firstName/lastName` - Optional user names
- `role` - User role (ADMIN or USER)
- `status` - Account status
- `createdAt` - Account creation timestamp
- `updatedAt` - Last update timestamp
- `deletedAt` - Soft delete timestamp (null = active)

## Environment Variables

| Variable       | Description                          | Default     |
| -------------- | ------------------------------------ | ----------- |
| NODE_ENV       | Environment (development/production) | development |
| PORT           | Server port                          | 3000        |
| DATABASE_URL   | PostgreSQL connection string         | -           |
| JWT_SECRET     | JWT signing secret                   | -           |
| JWT_EXPIRES_IN | JWT expiration time                  | 7d          |
| API_PREFIX     | API route prefix                     | api/v1      |

## Best Practices Implemented

✅ Modular architecture  
✅ DTOs for request validation  
✅ Global exception filters  
✅ Request/response interceptors  
✅ Custom decorators  
✅ Dependency injection  
✅ Configuration management  
✅ Logging service  
✅ Authentication & authorization  
✅ Swagger documentation  
✅ Code formatting & linting  
✅ Database migrations  
✅ Soft deletes  
✅ Pagination support

## Development Guidelines

### Adding a New Module

```bash
# Generate module, service, and controller
nest g module modules/example
nest g service modules/example
nest g controller modules/example
```

### Project Conventions

**1. Module Organization:**

- Each feature in its own module folder
- DTOs in separate `dto/` folder
- Interfaces in `interfaces/` folder
- Keep modules focused and cohesive

**2. Naming Conventions:**

- Files: `kebab-case.type.ts` (e.g., `user.service.ts`)
- Classes: `PascalCase` (e.g., `UserService`)
- Variables/functions: `camelCase`
- Constants: `UPPER_SNAKE_CASE`

**3. Error Handling:**

```typescript
// Use NestJS built-in exceptions
throw new NotFoundException('User not found');
throw new UnauthorizedException('Invalid credentials');
throw new ConflictException('Email already exists');
throw new BadRequestException('Invalid input');
```

**4. Validation:**
Always use DTOs with class-validator decorators:

```typescript
import { IsString, IsEmail, IsNotEmpty, MinLength } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'user@example.com' })
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @ApiProperty({ example: 'Password@123', minLength: 6 })
  @IsString()
  @MinLength(6)
  password: string;
}
```

**5. Database Queries:**

```typescript
// Always use Prisma for type-safe queries
const user = await this.prisma.user.findUnique({
  where: { email },
  select: { id: true, email: true }, // Exclude password
});
```

**6. Response Types:**

```typescript
// Define return types for clarity
type UserWithoutPassword = Omit<User, 'password'>;

async findOne(id: string): Promise<UserWithoutPassword> {
  // ...
}
```

### Creating DTOs

```typescript
import { IsString, IsNotEmpty } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreateExampleDto {
  @ApiProperty()
  @IsString()
  @IsNotEmpty()
  name: string;
}
```

### Using Guards

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.ADMIN)
@Get('protected')
protectedRoute() {
  return 'Protected content';
}
```

## Testing

```bash
# Unit tests
yarn test

# E2E tests
yarn test:e2e

# Test coverage
yarn test:cov
```

## Production Deployment

1. Update environment variables for production
2. Build the application:
   ```bash
   yarn build
   ```
3. Run migrations:
   ```bash
   yarn prisma:migrate
   ```
4. Start the server:
   ```bash
   yarn start:prod
   ```

## Security Considerations

- Change `JWT_SECRET` in production
- Use strong passwords
- Enable HTTPS in production
- Implement rate limiting
- Add helmet middleware for security headers
- Regular dependency updates

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For issues and questions, please create an issue in the repository.
