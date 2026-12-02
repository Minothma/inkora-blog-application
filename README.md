
# Inkora — Modern Blogging Platform

**Where Creativity Meets Voice**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Application-2563EB?style=for-the-badge)](https://inkora-app.infinityfreeapp.com/)

## Project Overview

Inkora is a full-stack blogging platform designed to provide writers, readers, and content creators with an intuitive environment for creating, publishing, discovering, and engaging with digital content.

The platform combines a modern, responsive user interface with PHP-based backend functionality, relational database management, authentication, content moderation, and interactive user engagement features.

This project was developed individually as part of the Web Programming module at the University of Moratuwa.

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Inkora |
| Project Type | Individual Academic Project |
| Domain | Full-Stack Web Development |
| University | University of Moratuwa |
| Module | IN2120 — Web Programming |
| Developer Role | Full-Stack Developer |
| Hosting | InfinityFree |
| Deployment | GitHub Actions and FTP |

## Live Application

Explore the deployed application:

**[Visit Inkora](https://inkora-app.infinityfreeapp.com/)**

## Key Features

### User Experience

- Modern Nordic Slate and Deep Indigo visual theme.
- Responsive layouts using Bootstrap 5.
- Rich-text content editing with TinyMCE.
- Reading progress indicators.
- Blog discovery and search functionality.
- Social media sharing.
- Interactive comments and reactions.

### Content Management

- Create, read, update, and delete blog posts.
- Save and manage unpublished drafts.
- Automatic draft recovery using LocalStorage.
- Featured image uploads.
- SEO-friendly slug generation.
- Automatic and custom post excerpts.
- Post view and engagement tracking.

### Authentication & User Management

- User registration and login.
- Password hashing using bcrypt.
- Session-based authentication.
- User and administrator roles.
- Customizable user profiles.
- Profile avatars and biographies.
- Password recovery workflows.

### User Engagement

- Interactive reaction system.
- Comment creation and moderation.
- Blog post search.
- Post view tracking.
- Social sharing.

### Administration

- Administrative dashboard.
- User management.
- Blog post management and moderation.
- Comment moderation.
- Role management.
- Platform statistics and activity monitoring.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 5.3 |
| Backend | PHP |
| Database | MySQL |
| Database Access | PHP Data Objects (PDO) |
| Rich Text Editor | TinyMCE |
| Icons | Bootstrap Icons |
| Client-Side Storage | LocalStorage |
| Asynchronous Communication | AJAX |
| Version Control | Git, GitHub |
| Deployment | GitHub Actions, FTP |
| Hosting | InfinityFree |

## Application Architecture

Inkora follows a modular application structure that separates presentation, server-side processing, authentication, database access, and administrative functionality.

```mermaid
flowchart TD
    A[User Browser] --> B[Presentation Layer]
    B --> C[PHP Application Logic]
    B --> D[AJAX Endpoints]
    D --> C
    C --> E[Authentication and Authorization]
    C --> F[Content Management]
    C --> G[Administration]
    E --> H[PDO Database Access]
    F --> H
    G --> H
    H --> I[(MySQL Database)]
    F --> J[Media Storage]
```

## Database Design

The application uses a relational database to manage user accounts, published content, and user interactions.

Core entities include:

| Entity | Purpose |
|---|---|
| users | User accounts, profiles, and roles |
| blog_posts | Blog content and publishing information |
| comments | User discussions and post comments |
| reactions | User reactions to blog posts |
| password_reset_tokens | Password recovery token management |

## Security Considerations

The application documentation covers the following security mechanisms:

- Password hashing using bcrypt.
- PDO prepared statements for database queries.
- CSRF token-based form protection.
- Input validation and output escaping.
- Role-based access control.
- Session management.
- File type and size validation.
- Password strength requirements.
- Environment-based configuration.

Production deployments should use HTTPS, strong credentials, restricted file permissions, and appropriate server-side access controls.

## Project Structure

```text
inkora-blog-application/
├── .github/
│   └── workflows/
├── admin/
├── api/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── auth/
├── config/
├── database/
├── includes/
├── posts/
├── profile/
├── .env.example
├── .gitignore
├── index.php
└── README.md
```

| Directory | Purpose |
|---|---|
| admin | Administrative functionality |
| api | Asynchronous application endpoints |
| assets | Stylesheets, scripts, and images |
| auth | Authentication and password recovery |
| config | Application and database configuration |
| database | Database schema and SQL resources |
| includes | Shared templates and helper functions |
| posts | Blog post management |
| profile | User profile management |
| .github/workflows | Deployment automation |

## Getting Started

### Prerequisites

- PHP 7.4 or higher as specified in the original project requirements; a supported PHP release is recommended.
- MySQL 5.7 or higher (8.0+ recommended).
- Apache or Nginx web server.
- Git.
- Required PHP extensions: PDO, PDO_MySQL, mbstring, fileinfo, session, and openssl.

A local development environment such as XAMPP can be used.

### 1. Clone the Repository

```bash
git clone https://github.com/Minothma/inkora-blog-application.git
cd inkora-blog-application
```

### 2. Configure Environment Variables

Create a local `.env` file using `.env.example` as a template.

```bash
cp .env.example .env
```

For Windows Command Prompt:

```cmd
copy .env.example .env
```

Configure the application URL and database connection according to your local environment.

```env
APP_NAME="Inkora"
APP_ENV=development
APP_URL=http://localhost/inkora-blog-application
APP_TIMEZONE=Asia/Colombo

DB_HOST=localhost
DB_NAME=blog_app_db
DB_USER=your_database_user
DB_PASS=your_database_password
DB_CHARSET=utf8mb4
```

Never commit actual credentials or private environment files to version control.

### 3. Configure the Database

- Create a MySQL database named `blog_app_db`.
- Import the SQL schema provided in the `database/` directory.
- Configure the database connection in the `.env` file.
- Ensure the password reset token table exists if password recovery is required.

### 4. Configure the Web Server

- Place the project in the web server's document root.
- Configure the application base URL.
- Ensure upload directories exist and have appropriate write permissions.
- Configure TinyMCE and email services if required.
- Restrict public access to sensitive configuration files.

### 5. Run the Application

Start Apache and MySQL, then open:

```text
http://localhost/inkora-blog-application/
```

The URL may vary depending on your local server configuration.

## Deployment

Inkora is hosted on InfinityFree.

The repository includes GitHub Actions workflow configuration for FTP-based deployment.

Deployment considerations include:

- Production environment configuration.
- Secure management of deployment credentials.
- Database connectivity.
- Application base URL configuration.
- File upload permissions.
- Error logging and monitoring.

## Engineering Focus

- Full-stack web application development.
- Modular PHP application architecture.
- Relational database design.
- Authentication and authorization.
- CRUD operations.
- Asynchronous client-server communication.
- Responsive interface development.
- Secure coding practices.
- Deployment automation.

## Learning Outcomes

Through the development of Inkora, I gained practical experience in:

- Designing and developing an end-to-end web application independently.
- Implementing frontend and backend functionality.
- Designing relational database structures.
- Integrating PHP applications with MySQL using PDO.
- Developing authentication and content management workflows.
- Building interactive interfaces using JavaScript and AJAX.
- Debugging application and deployment issues.
- Managing source code using Git and GitHub.
- Deploying a web application to a live hosting environment.

## Future Enhancements

- Blog categories and tags.
- Advanced search and filtering.
- Bookmarking functionality.
- User following system.
- Email notifications.
- Social authentication.
- Dark mode support.
- Scheduled publishing.
- Enhanced analytics.

## Developer

**Minothma Sithumini**

B.Sc. (Hons) in Information Technology and Management  
University of Moratuwa, Sri Lanka

- [GitHub](https://github.com/Minothma)
- [LinkedIn](https://www.linkedin.com/in/minothma-sithumini)
- [Portfolio](https://minothma-sithumini.vercel.app/)

---

*Inkora — Stories that inspire. Ideas that connect.*
