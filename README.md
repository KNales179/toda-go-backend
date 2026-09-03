# TODA-Go Backend

Backend API for **TODA-Go**, a digital platform developed to support tricycle transportation and regulatory operations.

The backend provides the application programming interface, authentication, data management, and server-side business logic used by the TODA-Go frontend and other system components.

## Overview

The TODA-Go backend follows a REST API architecture and is responsible for handling requests from client applications, processing business logic, managing persistent data, and enforcing access control.

The system is designed around role-based access, allowing different users to access functionality according to their assigned role and permissions.

## Features

* RESTful API
* User authentication and authorization
* JWT-based authentication
* Role-based access control
* Driver management
* Vehicle management
* Franchise management
* Violation management
* Transaction management
* Regulatory records management
* Request validation
* Centralized error handling
* Database integration
* Environment-based configuration

## Tech Stack

**Runtime & Framework**

* Node.js
* Express.js

**Database**

* MongoDB
* MongoDB Atlas

**Authentication**

* JSON Web Tokens (JWT)
* Password hashing

**Development Tools**

* Git
* GitHub
* npm
* Postman

## Architecture

The backend follows a modular structure that separates API routes, controllers, models, middleware, and supporting services.

```text id="backend-tree"
src/
├── config/          # Database and application configuration
├── controllers/     # Request handling and business logic
├── middleware/      # Authentication, authorization, and request middleware
├── models/          # Database models and schemas
├── routes/          # API route definitions
├── services/        # Supporting application services
├── utils/           # Shared utility functions
├── app.js           # Express application configuration
└── server.js        # Server entry point
```

> The exact directory structure may vary depending on the current implementation.

## API

The backend exposes versioned API endpoints for the system's core resources.

Example endpoint structure:

```text
/api/v1/
├── auth/
├── drivers/
├── vehicles/
├── franchises/
├── violations/
└── transactions/
```

Protected resources require a valid authentication token.

Example request header:

```http
Authorization: Bearer <token>
```

## Authentication

TODA-Go uses token-based authentication for protected API resources.

The authentication flow generally consists of:

1. User submits login credentials.
2. The server validates the credentials.
3. A JWT is generated for the authenticated user.
4. The client includes the token with subsequent protected requests.
5. Authentication middleware validates the token.
6. Authorization rules determine whether the user can access the requested resource.

Passwords are stored using secure one-way hashing rather than plaintext values.

## Database

The application uses **MongoDB** for persistent data storage, with **MongoDB Atlas** used for cloud-hosted database infrastructure.

The database stores records required by the transportation and regulatory workflows, including users, drivers, vehicles, franchises, violations, and transactions.

## Environment Variables

Create a `.env` file in the project root and provide the required configuration values.

Example:

```env id="backend-env"
PORT=5000
MONGODB_URI=mongodb://localhost:27017/toda_go
JWT_SECRET=your_secret_key
```

Use the appropriate MongoDB Atlas connection string and production configuration when deploying the application.

**Never commit `.env` files, database credentials, JWT secrets, or other sensitive configuration to version control.**

## Getting Started

### Prerequisites

* Node.js
* npm
* MongoDB or MongoDB Atlas
* Git

### Installation

Clone the repository:

```bash id="backend-clone"
git clone <repository-url>
```

Navigate to the project directory:

```bash id="backend-cd"
cd <repository-folder>
```

Install dependencies:

```bash id="backend-install"
npm install
```

### Configuration

Create a `.env` file and configure the required environment variables.

### Development

Start the development server:

```bash id="backend-dev"
npm run dev
```

Or start the server directly:

```bash id="backend-start"
npm start
```

The API will run on the configured port.

## Production

Build and deployment requirements depend on the hosting environment.

Before deploying:

* Configure production environment variables.
* Use a production MongoDB Atlas connection.
* Generate a strong JWT secret.
* Restrict database network access appropriately.
* Disable development-only configuration.
* Review CORS configuration.
* Ensure sensitive credentials are excluded from version control.

## Related Projects

TODA-Go consists of multiple components that work together as part of the overall system.

* **TODA-Go Frontend** — User-facing web application
* **TODA-Go Admin** — Administrative and regulatory management interface
* **TODA-Go Backend** — API and server-side services
* **TODA-Go Mobile** — Mobile application for supported transportation workflows

## Development

This repository is primarily intended for development, demonstration, and portfolio purposes.

Contributions and modifications should maintain the existing separation between routes, controllers, models, middleware, and services.

## License

This project is licensed under the **MIT License**. See the [`LICENSE`](LICENSE) file for the full license text.

## Author

**IBell**

GitHub: [@IBell](https://github.com/)
