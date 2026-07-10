# API Documentation - Student Management System

## Base URL

```
http://localhost:5000/api
```

## Authentication

All endpoints (except `/auth/login` and `/auth/register`) require authentication.

### Headers

```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

## Authentication Endpoints

### POST /auth/login

User login

**Request**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200)**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "student"
  }
}
```

### POST /auth/register

Register new user (Admin/Instructor only)

**Request**
```json
{
  "email": "newuser@example.com",
  "password": "password123",
  "firstName": "Jane",
  "lastName": "Smith",
  "role": "instructor"
}
```

**Response (201)**
```json
{
  "id": 2,
  "email": "newuser@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "role": "instructor"
}
```

## Student Endpoints

### GET /students

Get all students (paginated)

**Query Parameters**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
- `status`: Filter by status (active, inactive, graduated)
- `search`: Search by name or student ID

**Response (200)**
```json
{
  "students": [
    {
      "id": 1,
      "studentId": "STU001",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "status": "active",
      "gpa": 3.75,
      "enrollmentDate": "2023-09-01"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100
  }
}
```

### GET /students/:id

Get student details

**Response (200)**
```json
{
  "id": 1,
  "studentId": "STU001",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "dateOfBirth": "2000-01-01",
  "gender": "male",
  "address": "123 Main St",
  "city": "New York",
  "state": "NY",
  "postalCode": "10001",
  "emergencyContactName": "Jane Doe",
  "emergencyContactPhone": "+1987654321",
  "enrollmentDate": "2023-09-01",
  "status": "active",
  "gpa": 3.75
}
```

### POST /students

Create new student (Admin only)

**Request**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "+1234567890",
  "dateOfBirth": "2000-01-01",
  "gender": "male",
  "address": "123 Main St",
  "city": "New York",
  "state": "NY",
  "postalCode": "10001",
  "emergencyContactName": "Jane Doe",
  "emergencyContactPhone": "+1987654321"
}
```

**Response (201)**
```json
{
  "id": 1,
  "studentId": "STU001",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com"
}
```

### PUT /students/:id

Update student (Admin or self)

**Request**
```json
{
  "phone": "+1234567890",
  "address": "123 Main St"
}
```

**Response (200)**
```json
{
  "id": 1,
  "message": "Student updated successfully"
}
```

### DELETE /students/:id

Deactivate student (Admin only)

**Response (200)**
```json
{
  "message": "Student deactivated successfully"
}
```

### GET /students/:id/courses

Get student's enrolled courses

**Response (200)**
```json
{
  "courses": [
    {
      "id": 1,
      "courseCode": "CS101",
      "courseName": "Introduction to Computer Science",
      "credits": 3,
      "grade": "A",
      "status": "completed"
    }
  ]
}
```

### GET /students/:id/grades

Get student's transcript

**Response (200)**
```json
{
  "gpa": 3.75,
  "grades": [
    {
      "courseCode": "CS101",
      "courseName": "Introduction to Computer Science",
      "credits": 3,
      "grade": "A",
      "score": 92.5
    }
  ]
}
```

## Course Endpoints

### GET /courses

Get all courses

**Query Parameters**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
- `semester`: Filter by semester
- `status`: Filter by status

**Response (200)**
```json
{
  "courses": [
    {
      "id": 1,
      "courseCode": "CS101",
      "courseName": "Introduction to Computer Science",
      "credits": 3,
      "semester": "Fall 2024",
      "instructor": "Dr. Smith",
      "maxCapacity": 50,
      "currentEnrollment": 35,
      "status": "active"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 50
  }
}
```

### GET /courses/:id

Get course details

**Response (200)**
```json
{
  "id": 1,
  "courseCode": "CS101",
  "courseName": "Introduction to Computer Science",
  "description": "Course description...",
  "credits": 3,
  "semester": "Fall 2024",
  "instructor": {
    "id": 1,
    "name": "Dr. Smith",
    "email": "smith@example.com"
  },
  "maxCapacity": 50,
  "currentEnrollment": 35,
  "prerequisites": "None",
  "startDate": "2024-09-01",
  "endDate": "2024-12-15",
  "status": "active"
}
```

### POST /courses

Create new course (Admin only)

**Request**
```json
{
  "courseCode": "CS102",
  "courseName": "Data Structures",
  "description": "Course description...",
  "credits": 3,
  "semester": "Fall 2024",
  "instructorId": 1,
  "maxCapacity": 50,
  "prerequisites": "CS101",
  "startDate": "2024-09-01",
  "endDate": "2024-12-15"
}
```

**Response (201)**
```json
{
  "id": 2,
  "courseCode": "CS102",
  "courseName": "Data Structures"
}
```

## Enrollment Endpoints

### GET /enrollments

Get all enrollments (Admin/Instructor)

**Query Parameters**
- `studentId`: Filter by student
- `courseId`: Filter by course
- `status`: Filter by status

**Response (200)**
```json
{
  "enrollments": [
    {
      "id": 1,
      "studentId": 1,
      "studentName": "John Doe",
      "courseId": 1,
      "courseName": "CS101",
      "enrollmentDate": "2024-09-01",
      "status": "enrolled",
      "grade": "A"
    }
  ]
}
```

### POST /enrollments

Enroll student in course

**Request**
```json
{
  "studentId": 1,
  "courseId": 1
}
```

**Response (201)**
```json
{
  "id": 1,
  "studentId": 1,
  "courseId": 1,
  "enrollmentDate": "2024-09-01",
  "status": "enrolled"
}
```

### DELETE /enrollments/:id

Drop course (Student/Admin)

**Response (200)**
```json
{
  "message": "Enrollment dropped successfully"
}
```

## Grade Endpoints

### GET /grades/student/:studentId

Get student's grades

**Response (200)**
```json
{
  "grades": [
    {
      "id": 1,
      "course": "CS101",
      "assignment1": 85,
      "assignment2": 90,
      "midterm": 88,
      "finalExam": 92,
      "weightedScore": 89.5,
      "letterGrade": "A"
    }
  ]
}
```

### POST /grades

Record/Update grade (Instructor/Admin)

**Request**
```json
{
  "enrollmentId": 1,
  "assignment1": 85,
  "assignment2": 90,
  "midterm": 88,
  "finalExam": 92
}
```

**Response (201)**
```json
{
  "id": 1,
  "enrollmentId": 1,
  "weightedScore": 89.5,
  "letterGrade": "A"
}
```

## Error Responses

### 400 Bad Request
```json
{
  "error": "Validation failed",
  "details": {
    "email": "Invalid email format"
  }
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Invalid token or missing authentication"
}
```

### 403 Forbidden
```json
{
  "error": "Forbidden",
  "message": "You don't have permission to access this resource"
}
```

### 404 Not Found
```json
{
  "error": "Not found",
  "message": "Resource not found"
}
```

### 500 Server Error
```json
{
  "error": "Internal server error",
  "message": "An unexpected error occurred"
}
```

## Rate Limiting

- **Limit**: 100 requests per 15 minutes per IP
- **Headers**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

## Response Pagination

List endpoints return paginated responses:

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "pages": 10
  }
}
```
