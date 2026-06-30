# Social Media Dashboard

A robust, premium Social Media Dashboard built using Node.js, Express, and MongoDB. It handles user authentication securely using JSON Web Tokens (JWT), express-session, and password hashing with `bcryptjs`. It supports full CRUD operations on posts with clean pagination in a responsive UI.

## Features

- **Secure Authentication:** User registration, password hashing (`bcryptjs`), persistent sessions (`express-session`), and JWT verification.
- **CRUD Operations on Posts:** Logged-in users can create, read, update, and delete their own posts.
- **Post Pagination:** The feed automatically paginates posts (3 per page) for an optimized reading experience.
- **Responsive Web UI:** Clean, styled dashboard layout with interactive control buttons.
- **Flexible Environment Deployment:** Supports running directly on the host machine connecting to a local MongoDB instance, or containerized via Docker and Docker Compose.

## Prerequisites

- **Node.js:** v18.0.0 or higher
- **MongoDB:** A running MongoDB instance locally (port 27017) or Docker

## Getting Started

### Option 1: Running Locally (Host Machine)

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Configure/Verify MongoDB:**
   Make sure MongoDB is running locally at `mongodb://127.0.0.1:27017`.

3. **Start the Server:**
   ```bash
   npm start
   ```
   The application will start on port `3000`.

4. **Access the Dashboard:**
   Open [http://localhost:3000](http://localhost:3000) in your web browser.

### Option 2: Running with Docker Compose

1. **Build and Start Containerized Services:**
   ```bash
   docker-compose up --build
   ```

2. **Access the Dashboard:**
   Open [http://localhost:3000](http://localhost:3000) in your web browser.
