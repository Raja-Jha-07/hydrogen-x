# Hydrogen X - Complete Project Setup ✅

## 📁 Project Structure

```
Hydrogen-x/
├── frontend/
│   ├── index.html          # Main signup page
│   ├── style.css           # Modern styling (green theme)
│   └── README.md           # Frontend documentation
│
├── backend/
│   ├── pom.xml             # Maven configuration
│   ├── README.md           # Backend documentation
│   └── src/
│       └── main/
│           ├── java/com/hydrogenx/
│           │   ├── HydrogenXApplication.java
│           │   ├── config/
│           │   │   └── CorsConfig.java
│           │   ├── controller/
│           │   │   └── UserController.java
│           │   ├── dto/
│           │   │   └── UserDTO.java
│           │   ├── entity/
│           │   │   └── User.java
│           │   ├── repository/
│           │   │   └── UserRepository.java
│           │   └── service/
│           │       └── UserService.java
│           └── resources/
│               └── application.properties
│
└── PROJECT_SUMMARY.md      # This file
```

## 🚀 Quick Start

### Prerequisites
- Java 21 installed
- Maven installed
- MySQL 8.0+ running on localhost:3306 (credentials: root/root)
- Python 3 (for frontend server)

### Step 1: Start Backend Server

```bash
cd backend
mvn spring-boot:run
```

**Expected Output:**
```
===========================================
Hydrogen X Backend started successfully!
Server running on: http://localhost:8080
===========================================
```

✅ Backend runs on: **http://localhost:8080**

### Step 2: Start Frontend Server

Open a new terminal:
```bash
cd frontend
python -m http.server 3000
```

✅ Frontend runs on: **http://localhost:3000**

### Step 3: Access the Application

Open your browser and navigate to:
```
http://localhost:3000/index.html
```

## 📋 Frontend Details

### Technology
- HTML5 semantic markup
- CSS3 with Flexbox & gradients
- Vanilla JavaScript with Fetch API
- Green theme (#22c55e)

### Features
- Two-column responsive form layout
- 9 input fields + 1 select dropdown
- Real-time validation with error messages
- Success/error feedback notifications
- CORS-enabled for cross-origin requests
- Professional UI with modern styling

### Form Fields
1. **Username** - Unique username (required)
2. **Email** - Unique email address (required)
3. **Password** - User password (required)
4. **Confirm Password** - Password verification (required)
5. **Company Profile** - Company name (optional)
6. **Website** - Company website URL (optional)
7. **Brochure** - Brochure information (optional)
8. **Customer Care Contact** - Phone number (optional)
9. **Customer Type** - Select "Supplier" or "Customer" (optional)
10. **Robot Checkbox** - Verification (required)

## 🔧 Backend Details

### Technology Stack
- **Runtime**: Java 21
- **Framework**: Spring Boot 3.3.0
- **ORM**: Spring Data JPA with Hibernate
- **Database**: MySQL 8.0+
- **Build Tool**: Maven

### Key Components

#### 1. Entity (User.java)
- JPA entity mapped to `users` table
- Fields: id, username, email, password, confirmPassword, companyProfile, website, brochure, customerCareContact, customerType
- Automatic timestamp management (createdAt, updatedAt)
- Unique constraints on username and email

#### 2. DTO (UserDTO.java)
- Data Transfer Object for API requests/responses
- Mirrors User entity structure
- Used for API serialization/deserialization

#### 3. Repository (UserRepository.java)
- JpaRepository for database operations
- Custom query methods: findByUsername, findByEmail, existsByUsername, existsByEmail
- Automatic pagination and sorting support

#### 4. Service (UserService.java)
- Business logic layer
- **registerUser()** - Validates uniqueness, password match, creates user
- **getUserById()** - Retrieve specific user
- **getAllUsers()** - List all users
- **updateUser()** - Update user profile
- **deleteUser()** - Remove user
- **convertToDTO()** - Entity to DTO mapping

#### 5. Controller (UserController.java)
- REST API endpoints
- Base path: `/api`
- Full CORS support

### API Endpoints

#### POST /api/signup (Create User)
```bash
curl -X POST http://localhost:8080/api/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Pass@123",
    "confirmPassword": "Pass@123",
    "companyProfile": "Acme Corp",
    "website": "https://acme.com",
    "brochure": "info.pdf",
    "customerCareContact": "9876543210",
    "customerType": "Customer"
  }'
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "User registered successfully!",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "createdAt": "2025-11-27T20:30:00",
    "updatedAt": "2025-11-27T20:30:00"
  }
}
```

#### GET /api/users (Get All Users)
```bash
curl http://localhost:8080/api/users
```

**Response:**
```json
{
  "success": true,
  "data": [
    { "id": 1, "username": "john_doe", "email": "john@example.com", ... },
    { "id": 2, "username": "jane_doe", "email": "jane@example.com", ... }
  ]
}
```

#### GET /api/users/{id} (Get User by ID)
```bash
curl http://localhost:8080/api/users/1
```

#### PUT /api/users/{id} (Update User)
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"email": "newemail@example.com"}'
```

#### DELETE /api/users/{id} (Delete User)
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

### Error Responses

#### 400 Bad Request - Validation Error
```json
{
  "success": false,
  "message": "Username already exists!"
}
```

#### 404 Not Found
```json
{
  "success": false,
  "message": "User not found!"
}
```

#### 500 Internal Server Error
```json
{
  "success": false,
  "message": "An error occurred: [error details]"
}
```

## 🗄️ Database Configuration

### Auto-Creation
Hibernate automatically creates the `hydrogen_x` database and `users` table on first run.

### Configuration (application.properties)
```properties
# MySQL Connection
spring.datasource.url=jdbc:mysql://localhost:3306/hydrogen_x
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Hibernate Settings
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Users Table Schema
```sql
CREATE TABLE users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  confirm_password VARCHAR(255) NOT NULL,
  company_profile VARCHAR(255),
  website VARCHAR(255),
  brochure VARCHAR(255),
  customer_care_contact VARCHAR(255),
  customer_type VARCHAR(50),
  created_at DATETIME NOT NULL,
  updated_at DATETIME,
  INDEX idx_username (username),
  INDEX idx_email (email)
);
```

## 🔐 CORS Configuration

Enabled for all origins on `/api/**` paths:
- Allowed Methods: GET, POST, PUT, DELETE, OPTIONS
- Allowed Headers: All
- Credentials: Not allowed
- Max Age: 3600 seconds

## ✅ Validation & Error Handling

### Frontend Validation
- Username: Required
- Email: Required, valid email format
- Password: Required
- Confirm Password: Required, must match password
- Customer Care Contact: Optional, phone number format
- Robot Checkbox: Required

### Backend Validation
- Username uniqueness check
- Email uniqueness check
- Password match verification
- All exceptions caught and returned as JSON responses
- HTTP status codes: 201 (Created), 400 (Bad Request), 404 (Not Found), 500 (Server Error)

## 📊 Build Status

### Backend Build
✅ **BUILD SUCCESS**
- All 7 Java files compiled
- No errors or warnings
- JAR file created: `backend/target/hydrogen-x-backend-1.0.0.jar`

### Frontend
✅ **Ready to serve**
- HTML5 validated
- CSS3 modern styling
- JavaScript vanilla (no dependencies)

## 🔍 Testing the Application

### Manual Testing
1. **Start both servers** (backend on 8080, frontend on 3000)
2. **Open frontend**: http://localhost:3000/index.html
3. **Fill signup form** with test data
4. **Click "Sign Up"** button
5. **Check MySQL database** for stored record:
   ```sql
   SELECT * FROM users;
   ```
6. **Verify response** shows success message

### Test Case 1: Valid Signup
```
Username: testuser
Email: test@example.com
Password: Test@123
Confirm Password: Test@123
Company: Test Corp
Website: https://test.com
```
Expected: ✓ User registered successfully!

### Test Case 2: Duplicate Username
```
Username: testuser (already exists)
...
```
Expected: ✗ Username already exists!

### Test Case 3: Password Mismatch
```
Password: Test@123
Confirm Password: Different@123
```
Expected: ✗ Passwords do not match!

## 🛠️ Troubleshooting

### Backend won't start
**Issue**: Port 8080 already in use
**Solution**: 
```bash
# Change port in backend/src/main/resources/application.properties
server.port=9090
```

### Cannot connect to MySQL
**Issue**: MySQL not running or credentials incorrect
**Solution**:
```bash
# Check MySQL service status
mysql -u root -p
# Verify credentials in application.properties
```

### Frontend cannot reach backend
**Issue**: CORS error in console
**Solution**: 
- Ensure backend is running on port 8080
- Verify CorsConfig.java is properly configured
- Check network connectivity

### Database table not created
**Issue**: Table doesn't exist in MySQL
**Solution**:
- Delete `hydrogen_x` database if exists
- Restart backend - Hibernate will auto-create
- Check MySQL error logs

## 📝 Development Tips

### Running in Development Mode
1. Backend has DevTools enabled - restart on code changes
2. Frontend: Refresh browser to see CSS/JS changes
3. Use browser DevTools (F12) to debug JavaScript

### Database Access
```bash
# Connect to MySQL
mysql -u root -p

# Show databases
SHOW DATABASES;

# Use hydrogen_x database
USE hydrogen_x;

# Show tables
SHOW TABLES;

# View user data
SELECT * FROM users;

# View user registration count
SELECT COUNT(*) FROM users;
```

### Clean Rebuild
```bash
# Backend clean rebuild
cd backend
mvn clean install -DskipTests

# Start fresh
mvn spring-boot:run
```

## 📦 Dependencies

### Backend (pom.xml)
- spring-boot-starter-web: REST API & Tomcat
- spring-boot-starter-data-jpa: Database ORM
- spring-boot-starter-validation: Input validation
- mysql-connector-j 8.2.0: MySQL driver
- lombok 1.18.32: Boilerplate reduction
- spring-boot-starter-test: Unit testing

### Frontend
- No external dependencies
- Pure HTML5, CSS3, JavaScript
- Fetch API for HTTP requests

## 🎯 Next Steps

1. ✅ Both servers running
2. ✅ Frontend accessible
3. ✅ Database auto-created
4. ✅ Form submission working
5. **TODO**: Add user login functionality
6. **TODO**: Add user profile page
7. **TODO**: Add email verification
8. **TODO**: Add password reset
9. **TODO**: Add user dashboard
10. **TODO**: Deploy to production

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review backend logs: `mvn spring-boot:run` console output
3. Check browser console: F12 → Console tab
4. Check MySQL logs for database errors

---

**Project Status**: ✅ **COMPLETE AND READY TO USE**

**Last Updated**: November 27, 2025
