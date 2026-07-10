# Database Documentation

## Schema Overview

The Student Management System uses a relational database with the following main entities:

### Tables

1. **users** - Core user information
2. **students** - Student-specific details
3. **instructors** - Instructor-specific details
4. **courses** - Course information
5. **enrollments** - Student-course relationships
6. **grades** - Academic grades
7. **course_schedules** - Class schedules
8. **attendance** - Attendance records
9. **notifications** - User notifications
10. **audit_logs** - System audit trail

## Entity Relationship Diagram (ERD)

```
┌─────────────┐
│    Users    │
├─────────────┤
│ id (PK)     │
│ email       │
│ username    │
│ password    │◄─────────┐
│ role        │          │
│ created_at  │          │
└─────────────┘          │
      ▲                   │
      │                   │
      │                   │
      ├──►┌──────────────┐│
      │   │  Students   ││
      │   ├──────────────┤│
      │   │ id           ││
      │   │ user_id (FK)─┘
      │   │ student_id   │
      │   │ gpa          │
      │   └──────────────┘
      │          │
      │          ├─►┌──────────────────┐
      │          │  │  Enrollments     │
      │          │  ├──────────────────┤
      │          │  │ id               │
      │          │  │ student_id (FK)──┘
      │          │  │ course_id (FK)┐
      │          │  │ grade          │
      │          │  │ status         │
      │          │  └──────────────────┘
      │          │          ▲
      │          │          │
      │          └─►┌───────┼──────────┐
      │             │ Grades│          │
      │             ├───────┼──────────┤
      │             │ id    │          │
      │             │ ... (scores)  │
      │             └───────┼──────────┘
      │                     │
      ├──►┌──────────────┐  │
      │   │ Instructors ││  │
      │   ├──────────────┤  │
      │   │ id           ││  │
      │   │ user_id (FK)─┼──┘
      │   │ instructor_id│
      │   └──────────────┘
      │          ▲
      │          │
      │   ┌──────┴──────────┐
      │   │  Courses        │
      │   ├─────────────────┤
      │   │ id              │
      │   │ instructor_id───┘
      │   │ course_code     │
      │   │ course_name     │
      │   │ credits         │
      │   └─────────────────┘
      │          │
      └──►┌──────┴──────────────┐
          │ CourseSchedules     │
          ├─────────────────────┤
          │ id                  │
          │ course_id (FK)──────┘
          │ day_of_week         │
          │ start_time          │
          │ end_time            │
          │ location            │
          └─────────────────────┘
```

## Table Definitions

### Users Table

Stores core user information for all users (students, instructors, admins).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | User ID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email |
| username | VARCHAR(100) | UNIQUE, NOT NULL | Username |
| password_hash | VARCHAR(255) | NOT NULL | Hashed password |
| first_name | VARCHAR(100) | NOT NULL | First name |
| last_name | VARCHAR(100) | NOT NULL | Last name |
| role | ENUM | DEFAULT 'student' | User role (admin, instructor, student) |
| is_active | BOOLEAN | DEFAULT TRUE | Account status |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | Soft delete timestamp |

### Students Table

Extends users table with student-specific information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | Student ID |
| user_id | INT | FK, UNIQUE | Reference to users table |
| student_id_number | VARCHAR(50) | UNIQUE, NOT NULL | Student ID number |
| date_of_birth | DATE | NULL | Date of birth |
| gender | ENUM | NULL | Gender (male, female, other) |
| phone | VARCHAR(20) | NULL | Phone number |
| address | TEXT | NULL | Address |
| gpa | DECIMAL(3,2) | DEFAULT 0.00 | Current GPA |
| status | ENUM | DEFAULT 'active' | Status (active, inactive, graduated, suspended) |
| enrollment_date | DATE | NOT NULL | Enrollment date |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | Soft delete timestamp |

### Courses Table

Stores course information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | Course ID |
| course_code | VARCHAR(20) | UNIQUE, NOT NULL | Course code (e.g., CS101) |
| course_name | VARCHAR(255) | NOT NULL | Course name |
| description | TEXT | NULL | Course description |
| credits | INT | DEFAULT 3 | Credit hours |
| semester | VARCHAR(20) | NULL | Semester (e.g., Fall 2024) |
| instructor_id | INT | FK | Reference to instructors table |
| max_capacity | INT | DEFAULT 50 | Maximum students |
| current_enrollment | INT | DEFAULT 0 | Current enrollment count |
| prerequisites | VARCHAR(255) | NULL | Prerequisites |
| start_date | DATE | NULL | Course start date |
| end_date | DATE | NULL | Course end date |
| status | ENUM | DEFAULT 'active' | Status (active, inactive, archived) |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |
| deleted_at | TIMESTAMP | NULL | Soft delete timestamp |

### Enrollments Table

Represents student-course relationships.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | Enrollment ID |
| student_id | INT | FK | Reference to students table |
| course_id | INT | FK | Reference to courses table |
| enrollment_date | TIMESTAMP | DEFAULT NOW() | Enrollment date |
| status | ENUM | DEFAULT 'enrolled' | Status (enrolled, completed, dropped, failed) |
| grade | VARCHAR(2) | NULL | Final letter grade |
| final_score | DECIMAL(5,2) | NULL | Final numeric score |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |

### Grades Table

Stores detailed grade information for each enrollment.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | Grade ID |
| enrollment_id | INT | FK | Reference to enrollments table |
| student_id | INT | FK | Reference to students table |
| course_id | INT | FK | Reference to courses table |
| assignment_1 | DECIMAL(5,2) | NULL | Assignment 1 score |
| assignment_2 | DECIMAL(5,2) | NULL | Assignment 2 score |
| assignment_3 | DECIMAL(5,2) | NULL | Assignment 3 score |
| midterm | DECIMAL(5,2) | NULL | Midterm exam score |
| final_exam | DECIMAL(5,2) | NULL | Final exam score |
| project | DECIMAL(5,2) | NULL | Project score |
| participation | DECIMAL(5,2) | NULL | Participation score |
| weighted_score | DECIMAL(5,2) | NULL | Calculated weighted score |
| letter_grade | VARCHAR(2) | NULL | Letter grade (A, B, C, etc.) |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |

## Indexes

Indexes are created for performance optimization:

```sql
-- User Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- Student Indexes
CREATE INDEX idx_students_user_id ON students(user_id);
CREATE INDEX idx_students_student_id ON students(student_id_number);

-- Course Indexes
CREATE INDEX idx_courses_instructor_id ON courses(instructor_id);

-- Enrollment Indexes
CREATE INDEX idx_enrollments_student_id ON enrollments(student_id);
CREATE INDEX idx_enrollments_course_id ON enrollments(course_id);
CREATE INDEX idx_enrollments_status ON enrollments(status);

-- Grade Indexes
CREATE INDEX idx_grades_student_id ON grades(student_id);
CREATE INDEX idx_grades_course_id ON grades(course_id);

-- Attendance Indexes
CREATE INDEX idx_attendance_student_id ON attendance(student_id);
CREATE INDEX idx_attendance_date ON attendance(attendance_date);
```

## Relationships

### One-to-Many

- **User to Student**: One user can be linked to one student record
- **User to Instructor**: One user can be linked to one instructor record
- **Instructor to Courses**: One instructor can teach many courses
- **Course to Enrollments**: One course can have many enrollments
- **Student to Enrollments**: One student can have many enrollments
- **Enrollment to Grades**: One enrollment has one grades record

### Many-to-Many

- **Students to Courses**: Represented through Enrollments table

## Data Integrity

### Constraints

1. **Primary Keys**: Unique identification of each record
2. **Foreign Keys**: Referential integrity between tables
3. **Unique Constraints**: Email, username, student ID number uniqueness
4. **Not Null Constraints**: Required fields validation
5. **Check Constraints**: Value range validation (ENUM types)

### Cascade Rules

- `ON DELETE CASCADE`: Automatically delete related records
- `ON DELETE SET NULL`: Set foreign key to NULL

## Query Examples

### Get Student with All Information

```sql
SELECT 
    s.id,
    u.first_name,
    u.last_name,
    u.email,
    s.student_id_number,
    s.gpa
FROM students s
JOIN users u ON s.user_id = u.id
WHERE s.id = 1;
```

### Get Course with Enrollment Count

```sql
SELECT 
    c.id,
    c.course_code,
    c.course_name,
    c.max_capacity,
    COUNT(e.id) AS current_enrollment
FROM courses c
LEFT JOIN enrollments e ON c.id = e.course_id AND e.status = 'enrolled'
WHERE c.id = 1
GROUP BY c.id;
```

### Get Student's Grades for a Semester

```sql
SELECT 
    c.course_code,
    c.course_name,
    g.weighted_score,
    g.letter_grade,
    c.credits
FROM grades g
JOIN enrollments e ON g.enrollment_id = e.id
JOIN courses c ON e.course_id = c.id
WHERE e.student_id = 1
  AND c.semester = 'Fall 2024'
ORDER BY c.course_code;
```

### Calculate Student GPA

```sql
SELECT 
    s.id,
    AVG(
        CASE
            WHEN g.letter_grade = 'A' THEN 4.0
            WHEN g.letter_grade = 'B' THEN 3.0
            WHEN g.letter_grade = 'C' THEN 2.0
            WHEN g.letter_grade = 'D' THEN 1.0
            ELSE 0.0
        END
    ) AS gpa
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN grades g ON e.id = g.enrollment_id
GROUP BY s.id;
```

## Backup and Recovery

### PostgreSQL

```bash
# Backup
pg_dump -U username -d database_name > backup.sql

# Restore
psql -U username -d database_name < backup.sql
```

### MySQL

```bash
# Backup
mysqldump -u username -p database_name > backup.sql

# Restore
mysql -u username -p database_name < backup.sql
```

## Performance Optimization

1. **Indexing**: Create indexes on frequently queried columns
2. **Query Optimization**: Use EXPLAIN to analyze queries
3. **Denormalization**: Consider for read-heavy operations
4. **Partitioning**: Partition large tables by date or range
5. **Archiving**: Archive old data to separate tables

## Migration Strategy

Use a migration tool (e.g., Sequelize, Alembic, Knex) to manage schema changes:

```javascript
// Example: Create students table migration
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('students', {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true
      },
      // ... other columns
    });
  },
  down: async (queryInterface) => {
    await queryInterface.dropTable('students');
  }
};
```
