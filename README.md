# Flow Board - Backend API

A RESTful API backend for a task management application built with Express.js, TypeScript, MongoDB, and Redis.

## Features

- **User Authentication**: Secure signup/login with JWT tokens stored in HTTP-only cookies
- **Task Management**: Full CRUD operations for tasks
- **MongoDB Integration**: Data persistence using Mongoose ODM
- **Redis Caching**: Performance optimization with Redis
- **TypeScript**: Type-safe codebase
- **Comprehensive Testing**: Unit and integration tests with Jest

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: MongoDB (via Mongoose)
- **Cache**: Redis
- **Authentication**: JWT (JSON Web Tokens) + bcrypt
- **Validation**: Zod
- **Testing**: Jest + mongodb-memory-server + redis-mock

##  Project Structure

```
Flow_Backend_WLDD/
├── src/
│   ├── app.ts                 # Express app configuration
│   ├── server.ts              # Application entry point
│   ├── config/
│   │   ├── db.ts              # MongoDB connection
│   │   └── redis.ts           # Redis connection
│   ├── controllers/
│   │   ├── authController.ts  # Authentication logic
│   │   └── taskController.ts  # Task CRUD logic
│   ├── middleware/
│   │   └── auth.ts            # JWT verification middleware
│   ├── models/
│   │   ├── userSchema.ts      # User Mongoose schema
│   │   └── taskSchema.ts      # Task Mongoose schema
│   ├── routes/
│   │   ├── auth.ts            # Auth API routes
│   │   └── task.ts            # Task API routes
│   └── types/
│       └── express.d.ts      # Custom TypeScript types
├── tests/
│   ├── unit/                  # Unit tests
│   ├── integration/           # Integration tests
│   └── mocks/                 # Test mocks
├── coverage/                  # Test coverage reports
├── package.json
├── tsconfig.json
├── jest.config.js
└── README.md
```

## 🔌 API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint   | Description        | Auth Required |
|--------|------------|--------------------|---------------|
| POST   | `/api/auth/signup`    | Register a new user      | ❌ |
| POST   | `/api/auth/login`     | Login user               | ❌ |
| POST   | `/api/auth/logout`    | Logout user              | ✅ |
| GET    | `/api/auth/me`        | Get current user         | ✅ |

### Task Routes (`/api/tasks`)

All task routes require authentication.

| Method | Endpoint      | Description           |
|--------|---------------|----------------------|
| POST   | `/api/tasks`       | Create a new task    |
| GET    | `/api/tasks`       | Get all tasks        |
| PUT    | `/api/tasks/:id`   | Update a task        |
| DELETE | `/api/tasks/:id`   | Delete a task        |

### Request/Response Examples

#### POST /api/auth/signup
**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### POST /api/auth/login
**Request:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "Login successful"
}
```
*JWT token is set as an HTTP-only cookie*

#### POST /api/tasks
**Request:**
```json
{
  "title": "Complete project",
  "description": "Finish the backend API",
  "dueDate": "2024-12-31T23:59:59.000Z"
}
```

#### Task Model Schema
```typescript
{
  title: string;          // Required
  description: string;   // Optional, default: ""
  status: "pending" | "completed";  // Default: "pending"
  dueDate: Date;          // Required
  owner: ObjectId;        // Reference to User (auto-set)
}
```

## ⚙️ Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Server
PORT=3001

# MongoDB
MONGODB_URI=mongodb://localhost:27017/flow_board

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-super-secret-jwt-key

# Frontend (for CORS)
FRONTEND_URL=http://localhost:3000
```

##  Installation

1. **Clone the repository:**
   ```bash
   cd Flow_Backend_WLDD
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file (see Environment Variables section above)

4. **Start MongoDB and Redis:**
   Make sure you have MongoDB and Redis running locally or update the connection strings in `.env`

5. **Build the project:**
   ```bash
   npm run build
   ```

6. **Start the server:**
   ```bash
   npm start
   ```

   Or use development mode:
   ```bash
   npm run dev
   ```

## 🧪 Testing

Run all tests:
```bash
npm test
```

Run tests in watch mode:
```bash
npm run test:watch
```

Run tests with coverage:
```bash
npm run test:coverage
```

View coverage report:
```bash
npm run test:coverage
# Open coverage/lcov-report/index.html in your browser
```

## 🔨 Available Scripts

| Script           | Description                          |
|------------------|--------------------------------------|
| `npm run build`  | Compile TypeScript to JavaScript     |
| `npm start`     | Run the production server            |
| `npm run dev`   | Build and start the server           |
| `npm test`      | Run all tests                        |
| `npm run test:watch` | Run tests in watch mode      |
| `npm run test:coverage` | Run tests with coverage |

##  Dependencies

### Production
- `express` - Web framework
- `mongoose` - MongoDB ODM
- `redis` - Redis client
- `jsonwebtoken` - JWT handling
- `bcrypt` - Password hashing
- `cookie-parser` - Cookie parsing
- `cors` - CORS middleware
- `dotenv` - Environment variables
- `zod` - Validation

### Development
- `typescript` - TypeScript compiler
- `jest` - Testing framework
- `ts-jest` - TypeScript Jest support
- `mongodb-memory-server` - In-memory MongoDB for testing
- `redis-mock` - Mock Redis for testing
- `supertest` - HTTP testing


