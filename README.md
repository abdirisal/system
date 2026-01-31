# School Management System

A comprehensive full-stack school management system built with React, TypeScript, Node.js, and SQLite.

## Features

- **User Authentication**: Login and registration with role-based access (Admin, Teacher, Student, Parent)
- **Student Management**: View and manage student information
- **Teacher Management**: View and manage teacher profiles
- **Course Management**: Create and manage courses with enrollment
- **Attendance Tracking**: Mark and view student attendance
- **Grade Management**: Record and view student grades

## Tech Stack

### Frontend
- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- React Router for navigation
- Axios for API calls

### Backend
- Node.js with Express
- TypeScript
- SQLite database
- JWT authentication
- bcryptjs for password hashing

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Install all dependencies:**
   ```bash
   npm run install:all
   ```

2. **Set up environment variables:**
   ```bash
   cd server
   cp .env.example .env
   ```
   Edit `server/.env` and set your `JWT_SECRET` (use a strong secret in production).

3. **Start the development servers:**
   ```bash
   npm run dev
   ```

   This will start:
   - Backend server on `http://localhost:5000`
   - Frontend app on `http://localhost:3000`

### Manual Setup (Alternative)

If you prefer to set up separately:

**Backend:**
```bash
cd server
npm install
npm run dev
```

**Frontend:**
```bash
cd client
npm install
npm run dev
```

## Project Structure

```
school-management-system/
├── server/                 # Backend API
│   ├── src/
│   │   ├── database/      # Database setup and queries
│   │   ├── middleware/    # Auth middleware
│   │   ├── routes/        # API routes
│   │   └── index.ts       # Server entry point
│   ├── data/              # SQLite database (created automatically)
│   └── package.json
├── client/                 # Frontend React app
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── contexts/      # React contexts (Auth)
│   │   ├── pages/         # Page components
│   │   └── App.tsx        # Main app component
│   └── package.json
└── package.json           # Root package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Students
- `GET /api/students` - Get all students (protected)
- `GET /api/students/:id` - Get student by ID (protected)
- `POST /api/students` - Create student (admin only)
- `PUT /api/students/:id` - Update student (admin only)
- `DELETE /api/students/:id` - Delete student (admin only)

### Teachers
- `GET /api/teachers` - Get all teachers (protected)
- `GET /api/teachers/:id` - Get teacher by ID (protected)
- `POST /api/teachers` - Create teacher (admin only)
- `PUT /api/teachers/:id` - Update teacher (admin only)
- `DELETE /api/teachers/:id` - Delete teacher (admin only)

### Courses
- `GET /api/courses` - Get all courses (protected)
- `GET /api/courses/:id` - Get course by ID (protected)
- `POST /api/courses` - Create course (admin/teacher)
- `PUT /api/courses/:id` - Update course (admin/teacher)
- `DELETE /api/courses/:id` - Delete course (admin only)
- `POST /api/courses/:id/enroll` - Enroll student in course (protected)

### Attendance
- `GET /api/attendance` - Get attendance records (protected)
- `POST /api/attendance` - Mark attendance (protected)

### Grades
- `GET /api/grades` - Get grades (protected)
- `POST /api/grades` - Add grade (protected)
- `PUT /api/grades/:id` - Update grade (protected)
- `DELETE /api/grades/:id` - Delete grade (protected)

## User Roles

- **Admin**: Full access to all features
- **Teacher**: Can manage courses, attendance, and grades
- **Student**: Can view their own information
- **Parent**: Can view their child's information

## Database Schema

The system uses SQLite with the following main tables:
- `users` - User accounts and authentication
- `students` - Student profiles
- `teachers` - Teacher profiles
- `courses` - Course information
- `enrollments` - Student course enrollments
- `attendance` - Attendance records
- `grades` - Grade records

## Development

### Building for Production

```bash
npm run build
```

This will build both the frontend and backend for production.

## License

MIT

## Future Enhancements

- [ ] Add more detailed student/teacher profiles
- [ ] Implement course scheduling and timetables
- [ ] Add notifications system
- [ ] Implement file uploads for assignments
- [ ] Add reporting and analytics
- [ ] Implement parent portal
- [ ] Add email notifications
- [ ] Implement search and filtering
- [ ] Add pagination for large datasets
- [ ] Implement real-time updates
