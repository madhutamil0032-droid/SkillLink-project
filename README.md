# 🌐 SkillLink – Local Services, Connected

<div align="center">

### Connecting People with the Right Local Services

A web-based platform that connects customers with local service providers based on service categories and location.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Developed by Madhumitha Jayabalu**

[📂 View Repository](https://github.com/madhutamil0032-droid/SkillLink-project) • [💼 LinkedIn](https://linkedin.com/in/madhumitha-jayabalu-4baa53334/)

</div>

---

## 📌 About the Project

**SkillLink – Local Services, Connected** is a web application designed to bridge the gap between customers looking for local services and skilled service providers offering those services.

The platform allows customers to search for service providers based on their requirements and location. It also enables service providers to register, create profiles and showcase their professional information.

The main objective is to make local services more accessible while creating opportunities for skilled individuals in their communities.

## 🎯 Problem Statement

Finding reliable local service providers can be difficult, especially when customers do not know whom to contact or where to find suitable professionals.

SkillLink aims to simplify this process by providing a centralized platform where customers can search for service providers based on their service needs and location.

## ✨ Key Features

### 👤 User Management
- Customer registration and login.
- Service provider registration and login.
- Separate customer and provider account types.
- User profile management.
- Session-based authentication.

### 🔎 Service Discovery
- Category-based provider search.
- Location-based provider search.
- Search results displaying provider information.
- Service categories such as plumbing, electrical work, cleaning, painting, carpentry and tutoring.

### 🛠️ Provider Management
- Provider profile creation.
- Service category selection.
- Experience details.
- Service area information.
- Optional provider biography.

### 🔐 Validation and Security
- Form input validation.
- Email format validation.
- Password confirmation.
- Secure password verification.
- Prepared SQL statements for database queries.
- Session handling.

## 🖥️ Application Screenshots

Add your actual SkillLink application screenshots in the `screenshots/` folder.

### 1. Home Page

![SkillLink Home Page](<Screenshot (161) - Copy.png>)

### 2. User Registration

![SkillLink Registration](screenshots/registration.png)

### 3. Login Page

![SkillLink Login](screenshots/login.png)

### 4. Provider Search Results

![SkillLink Provider Search](screenshots/provider-search.png)

### 5. User Profile

![SkillLink User Profile](screenshots/user-profile.png)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend interactions and validation |
| PHP | Server-side processing |
| MySQL | Database management |
| WAMP Server | Local development environment |
| phpMyAdmin | Database administration |

## 🗄️ Database Design

SkillLink uses a MySQL database named:

`skilllink`

The database schema is available in:

`skilllink.sql`

### Database Tables

**1. users**

Stores customer and service provider account information.

| Column | Description |
|---|---|
| id | Unique user ID |
| full_name | User's full name |
| email | Unique email address |
| phone | Mobile number |
| password | Password hash |
| role | Customer, provider or admin |
| created_at | Account creation timestamp |

**2. provider_details**

Stores additional information about service providers.

| Column | Description |
|---|---|
| id | Unique provider record ID |
| user_id | Reference to users table |
| category | Service category |
| experience | Professional experience |
| service_area | Provider's service location |
| bio | Optional provider description |
| created_at | Record creation timestamp |

### Database Relationship

One user account can have one associated provider-details record.

```text
             USERS
       -----------------
       id (Primary Key)
       full_name
       email
       phone
       password
       role
       -----------------
              |
              | 1 : 1
              |
       -----------------
       PROVIDER_DETAILS
       -----------------
       id (Primary Key)
       user_id (Foreign Key)
       category
       experience
       service_area
       bio
       -----------------
```

The provider-details table uses a foreign key referencing the users table.

---

## ⚙️ Installation and Setup

Follow these instructions to run SkillLink on your local computer.

### Prerequisites

Install the following:

- [WAMP Server](https://www.wampserver.com/en/)
- [Visual Studio Code](https://code.visualstudio.com/) (optional)
- A modern web browser

Ensure Apache, PHP and MySQL are available in your WAMP installation.

### Step 1: Clone the Repository

```bash
git clone https://github.com/madhutamil0032-droid/SkillLink-project.git
```

### Step 2: Move the Project

Copy the project folder into the WAMP `www` directory.

Example:

```text
C:\wamp64\www\SkillLink-project
```

### Step 3: Start WAMP Server

1. Open WAMP Server.
2. Start Apache.
3. Start MySQL.
4. Ensure the WAMP server is running.

### Step 4: Create the Database

1. Open phpMyAdmin:

   `http://localhost/phpmyadmin/`

2. Open the Import tab.
3. Select the `skilllink.sql` file from the project folder.
4. Click Import or Go.
5. Verify that the `skilllink` database has been created.

The SQL script creates the database and its required tables.

### Step 5: Configure Database Connection

Create the file:

`config/database.php`

Use the following local development configuration:

```php
<?php

$host = "localhost";
$username = "root";
$password = "";
$database = "skilllink";

$conn = new mysqli(
    $host,
    $username,
    $password,
    $database
);

if ($conn->connect_error) {
    die("Database connection failed: " .
        $conn->connect_error);
}

if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

?>
```

**Important:** Change the database credentials if your local MySQL setup uses a different username or password. Do not upload real database credentials to GitHub.

### Step 6: Run the Application

Open your browser and visit:

```text
http://localhost/SkillLink-project/
```

You can now explore the SkillLink application locally.

---

## 📁 Project Structure

The following is the intended project structure for the PHP include paths and form routes used by the application.

```text
SkillLink-project/
│
├── backend/
│   ├── login.php
│   ├── register.php
│   ├── logout.php
│   ├── get_profile.php
│   └── search_providers.php
│
├── config/
│   └── database.php
│
├── screenshots/
│   ├── home-page.png
│   ├── registration.png
│   ├── login.png
│   ├── provider-search.png
│   └── user-profile.png
│
├── index.html
├── login.html
├── register.html
├── style.css
├── script.js
├── skilllink.sql
├── test_connection.php
├── .gitignore
└── README.md
```

*Note: The PHP files currently appear in the repository root. Move them into the `backend/` folder and create the `config/` and `screenshots/` folders before using this target structure. Keep the database connection file local and out of version control.*

## 🧪 Testing Checklist

The following manual test cases can be used to verify the application.

| Test Scenario | Expected Result |
|---|---|
| Customer registration | Customer account is created |
| Provider registration | Provider account and details are stored |
| Invalid email | Validation error is displayed |
| Invalid phone number | Registration is rejected |
| Password mismatch | Appropriate validation message appears |
| Existing email | Duplicate registration is prevented |
| Valid login | User is authenticated |
| Invalid login | Error message is displayed |
| Search by category | Matching providers are displayed |
| Search by location | Providers from the selected service area are displayed |
| Logout | User session is terminated |

*These are suggested manual test cases, not a completed automated test suite.*

## 🚀 Live Demo and Deployment

**Current status: Not publicly deployed.**

SkillLink uses PHP and MySQL, so it requires a hosting environment that supports server-side PHP execution and a MySQL database.

GitHub Pages alone cannot host the complete application.

To publish a live version:

1. Choose a PHP-compatible hosting provider.
2. Upload the project files.
3. Create a MySQL database.
4. Import `skilllink.sql`.
5. Configure the database connection securely.
6. Test registration, login and provider search.
7. Add the verified public application URL here.

**Live Demo:** Coming soon.

## 🎓 Learning Outcomes

Developing SkillLink helped me gain practical experience in:

- Full-stack web application development.
- Frontend and backend integration.
- PHP form processing.
- MySQL database design.
- SQL queries and table relationships.
- User authentication and session management.
- Form validation.
- Building solutions for real-world problems.

## 🔮 Future Enhancements

- Provider availability calendar.
- Customer reviews and ratings.
- Appointment booking functionality.
- Admin dashboard.
- Password reset functionality.
- Improved mobile responsiveness.
- Automated application testing.
- Secure production deployment.

## 👩‍💻 Developer

**Madhumitha Jayabalu**

B.Sc. Computer Science with Cognitive Systems

Interested in technology, practical problem-solving and building useful digital solutions.

- GitHub: [madhutamil0032-droid](https://github.com/madhutamil0032-droid)
- LinkedIn: [Madhumitha Jayabalu](https://linkedin.com/in/madhumitha-jayabalu-4baa53334/)

---

<div align="center">

### SkillLink – Local Services, Connected 🌐

*Connecting local skills with local needs.*

**Thank you for exploring my project!**

</div>
