# TODA-Go Backend

Backend service for **TODA-Go**, a digital tricycle transportation platform.

The backend provides the API and server-side services required by the TODA-Go mobile application, including authentication, data management, media processing, real-time communication, notifications, and security-related functionality.

## Overview

The TODA-Go backend is built with Node.js and Express and uses MongoDB as its primary database through Mongoose.

It serves as the central service layer between the mobile application and the system's data and external services.

The backend also integrates with services and libraries for file uploads, cloud media storage, email delivery, QR code generation, OCR processing, two-factor authentication, and real-time communication.

## Technology Stack

### Backend

* Node.js
* Express.js
* JavaScript
* Mongoose

### Database

* MongoDB

### Authentication & Security

* JSON Web Tokens (JWT)
* bcryptjs
* Speakeasy
* Express Rate Limit
* CORS

### Real-Time Communication

* Socket.IO

### File & Media Processing

* Multer
* Cloudinary
* Sharp
* Streamifier

### OCR & Document Processing

* Tesseract.js

### Communication & Utilities

* SendGrid
* QRCode
* Axios
* dotenv

## Core Capabilities

* REST API services
* User authentication and authorization
* Password hashing
* JWT-based authentication
* Two-factor authentication support
* Rate limiting
* Real-time communication through Socket.IO
* File uploads
* Cloud-based media storage
* Image processing
* OCR-based text extraction
* QR code generation
* Email delivery
* Database management
* Cross-origin resource sharing

## Getting Started

### Requirements

Make sure the following are installed:

* Node.js
* npm
* MongoDB or MongoDB Atlas
* Git

### Installation

Clone the repository:

```bash id="f5c2e1"
git clone <repository-url>
```

Navigate to the backend directory:

```bash id="j7m2pk"
cd toda-go-backend
```

Install dependencies:

```bash id="k8w4qa"
npm install
```

## Environment Configuration

The backend uses environment variables for configuration and sensitive credentials.

Create a `.env` file in the project root and provide the required values.

Example:

```env id="4f3n0x"
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

SENDGRID_API_KEY=your_sendgrid_api_key
```

Additional environment variables may be required depending on the enabled services and current application configuration.

Sensitive configuration must not be committed to version control.

## Running the Backend

### Development

Start the development server with Nodemon:

```bash id="7k1q8c"
npm run dev
```

### Production

Start the server directly with Node.js:

```bash id="5z2m7x"
npm start
```

The backend uses `server.js` as its application entry point.

## Superadmin Setup

The project includes a script for creating the initial superadmin account.

Run:

```bash id="8r3m2a"
npm run create:superadmin
```

This should be used according to the application's deployment and account initialization requirements.

## API Architecture

The backend exposes REST API endpoints consumed by the TODA-Go mobile application.

The server is responsible for:

1. Receiving and validating client requests.
2. Authenticating users when required.
3. Authorizing access to protected resources.
4. Processing application logic.
5. Reading and modifying database records.
6. Handling uploaded files and media.
7. Communicating with external services.
8. Returning structured responses to the client.

Real-time functionality is handled separately through Socket.IO connections where required.

## Authentication & Security

Authentication uses JSON Web Tokens to maintain authenticated sessions between the client and backend.

Passwords are hashed using `bcryptjs` before being stored.

The backend also includes additional security mechanisms and services, including:

* JWT authentication
* Password hashing
* Two-factor authentication support
* Request rate limiting
* CORS configuration
* Environment-based secret management

Authentication and authorization should be applied to protected endpoints according to the user's role and required permissions.

## File & Image Processing

The backend supports file handling through Multer and integrates with Cloudinary for cloud-based media storage.

Sharp is used for server-side image processing, while Streamifier supports stream-based file handling.

These services allow the backend to process and manage uploaded images and other supported files without storing all media directly on the application server.

## OCR Processing

Tesseract.js is included for optical character recognition (OCR).

OCR functionality can be used to extract text from supported images and documents as part of the application's document-processing workflows.

## Real-Time Communication

Socket.IO provides real-time communication between the backend and connected clients.

This allows the system to support functionality that requires server-to-client updates without relying exclusively on repeated HTTP requests.

## Email & Notifications

The backend integrates with SendGrid for email delivery.

Email services can be used for application-related communications such as account, authentication, or system notifications depending on the configured workflows.

## QR Code

The `qrcode` package is used to generate QR codes within backend workflows where required.

## Development

The backend is maintained as part of the TODA-Go system and is primarily intended for development, portfolio presentation, and project demonstration.

When contributing to or modifying the backend, maintain separation between API handling, application logic, database operations, and external service integrations.

Keep credentials, API keys, authentication secrets, and production configuration outside the source code.

## Related Application

The backend primarily supports the **TODA-Go mobile application** and provides the services required for its client-side functionality.

## License

### Proprietary — All Rights Reserved

Copyright © 2026 TODA-Go Project. All Rights Reserved.

This repository is publicly available for **portfolio, educational, demonstration, and evaluation purposes**.

No permission is granted to copy, modify, reproduce, distribute, sublicense, publish, or use the source code or substantial portions of it for another project without prior written permission from the copyright holder.

Viewing and evaluating the source code through this repository does not grant ownership or any additional rights to the software.

Third-party libraries, frameworks, services, assets, and dependencies used by this project remain subject to their respective licenses and terms. This proprietary notice applies only to the original source code and materials owned by the copyright holder.

For permission to use any portion of this project beyond viewing and evaluation, contact the copyright holder.

## Author

**IBell**
