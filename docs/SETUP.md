# Setup Guide - Student Management System

## Prerequisites

- **Node.js**: v16.x or higher
- **npm** or **yarn**: Latest version
- **Database**: PostgreSQL 12+ or MySQL 8+
- **Git**: Latest version
- **Code Editor**: VS Code or similar

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/vishaks00/Student-Management-System.git
cd Student-Management-System
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Update .env with your database credentials
# Edit the following variables:
# - DB_HOST
# - DB_PORT
# - DB_NAME
# - DB_USER
# - DB_PASSWORD

# Create database
npm run db:create

# Run migrations
npm run migrate

# Seed initial data (optional)
npm run seed

# Start development server
npm run dev
```

Backend should now be running at `http://localhost:5000`

### 3. Frontend Setup

```bash
cd ../frontend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Update .env if needed (usually defaults are fine for dev)

# Start development server
npm run dev
```

Frontend should now be running at `http://localhost:5173`

## Database Setup

### PostgreSQL (Recommended)

1. **Install PostgreSQL**
   ```bash
   # On Windows: Download from https://www.postgresql.org/download/windows/
   # On macOS: brew install postgresql
   # On Linux: apt-get install postgresql
   ```

2. **Create Database**
   ```sql
   CREATE DATABASE student_management_system;
   CREATE USER sms_user WITH PASSWORD 'your_password';
   ALTER ROLE sms_user SET client_encoding TO 'utf8';
   ALTER ROLE sms_user SET default_transaction_isolation TO 'read committed';
   ALTER ROLE sms_user SET default_transaction_deferrable TO on;
   GRANT ALL PRIVILEGES ON DATABASE student_management_system TO sms_user;
   ```

3. **Run Schema**
   ```bash
   psql -U sms_user -d student_management_system < database/schema.sql
   ```

### MySQL

1. **Install MySQL**
   ```bash
   # On Windows: Download from https://dev.mysql.com/downloads/mysql/
   # On macOS: brew install mysql
   # On Linux: apt-get install mysql-server
   ```

2. **Create Database**
   ```sql
   CREATE DATABASE student_management_system;
   CREATE USER 'sms_user'@'localhost' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON student_management_system.* TO 'sms_user'@'localhost';
   FLUSH PRIVILEGES;
   ```

3. **Run Schema**
   ```bash
   mysql -u sms_user -p student_management_system < database/schema.sql
   ```

## Docker Setup (Optional)

If you prefer using Docker:

1. **Install Docker and Docker Compose**
   - Download from https://www.docker.com/

2. **Start Services**
   ```bash
   docker-compose up -d
   ```

3. **Run Migrations**
   ```bash
   docker-compose exec backend npm run migrate
   ```

## Verification

### Backend

1. Open `http://localhost:5000` in browser
2. You should see an API running message
3. Check `http://localhost:5000/api/health` for health status

### Frontend

1. Open `http://localhost:5173` in browser
2. You should see the login page
3. Try logging in with default credentials (if seeded):
   - **Admin**: admin@example.com / admin123
   - **Instructor**: instructor@example.com / teacher123
   - **Student**: student@example.com / student123

## Troubleshooting

### Database Connection Error

**Issue**: Cannot connect to database

**Solution**:
- Verify database server is running
- Check .env file has correct credentials
- Ensure database exists
- Check firewall settings

### Port Already in Use

**Issue**: Port 5000 or 5173 already in use

**Solution**:
- Change PORT in .env file
- Or kill the process using that port:
  ```bash
  # On Linux/macOS
  lsof -i :5000
  kill -9 <PID>
  
  # On Windows
  netstat -ano | findstr :5000
  taskkill /PID <PID> /F
  ```

### Dependencies Installation Error

**Issue**: npm install fails

**Solution**:
- Clear npm cache: `npm cache clean --force`
- Delete node_modules: `rm -rf node_modules`
- Try again: `npm install`

### CORS Error

**Issue**: Frontend cannot reach backend

**Solution**:
- Verify backend is running
- Check CORS_ORIGIN in backend .env
- Verify VITE_API_BASE_URL in frontend .env

## Development Tools

### VS Code Extensions (Recommended)

- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint
- Thunder Client or REST Client
- MySQL/PostgreSQL extensions

### Useful Commands

```bash
# Backend
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run linter
npm run migrate      # Run database migrations

# Frontend
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run test         # Run tests
npm run lint         # Run linter
```

## Next Steps

1. Review [API Documentation](./API.md)
2. Read [Architecture Guide](./ARCHITECTURE.md)
3. Check [Contributing Guidelines](../CONTRIBUTING.md)
4. Start with [Phase 1 Issues](https://github.com/vishaks00/Student-Management-System/issues)

## Getting Help

- Check existing [issues](https://github.com/vishaks00/Student-Management-System/issues)
- Create a [new issue](https://github.com/vishaks00/Student-Management-System/issues/new)
- Review [project documentation](./)
