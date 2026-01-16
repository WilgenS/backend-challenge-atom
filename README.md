# Backend Challenge

Server-side application built with **Firebase Cloud Functions** and **TypeScript**, designed to provide an API for task and user management. The project follows **Clean Architecture** principles to ensure modularity, scalability, and maintainability.

## 🚀 Technologies

-   **Runtime**: Node.js (v20)
-   **Framework**: Express.js (on Firebase Functions)
-   **Platform**: Firebase (Cloud Functions, Firestore, Hosting)
-   **Language**: TypeScript
-   **Architecture**: Clean Architecture (Domain, Application, Infrastructure)
-   **Testing**: Jest
-   **Linting**: ESLint

## 📂 Project Structure

The core logic resides in `functions/src` and implements Clean Architecture layers:

-   **Domain**: Enterprise business rules (Entities like `User`, `Task`, and Repository interfaces).
-   **Application**: Application business rules (Use Cases).
-   **Infrastructure**: Frameworks and drivers (HTTP routes, Database implementation, External services).

## 🛠️ Installation

1.  **Prerequisites**:
    -   Node.js v20+
    -   Firebase CLI (`npm install -g firebase-tools`)

2.  **Install Dependencies**:
    Navigate to the `functions` directory and install the packages.
    ```bash
    cd functions
    npm install
    ```

## ⚡ Running Locally

To run the API locally using the Firebase Emulator Suite:

1.  Build the project and start the emulators:
    ```bash
    cd functions
    npm run serve
    ```
    This runs `npm run build` and then `firebase emulators:start --only functions`.

2.  The API will be available at the local URL provided by the emulator (usually `http://127.0.0.1:5001/<project-id>/<region>/api`).

## 🧪 Testing

Run unit tests with Jest:

```bash
cd functions
npm test
```

To run tests with coverage:

```bash
cd functions
npm run test:coverage
```

## 📡 API Endpoints

### Health Check
-   `GET /health` - Check API status.

### Users (Public)
Base URL: `/v1/users/public`

-   `GET /check/:email` - Check if a user email exists (used for validation).

### Users (Protected)
Base URL: `/v1/users`
*Requires Authentication Token*

-   `GET /profile` - Get current user profile.
-   `POST /` - Create a new user.
-   `GET /` - Get all users.
-   `GET /assignable` - Get users that can be assigned to tasks.
-   `GET /search/:term` - Search users by term.

### Tasks (Protected)
Base URL: `/v1/tasks`
*Requires Authentication Token*

-   `GET /` - Retrieve all tasks.
-   `POST /` - Create a new task.
-   `PUT /:id` - Update an existing task.
-   `DELETE /:id` - Delete a task.

## 🔐 Security

-   **Authentication**: Protected routes require a valid Firebase ID Token in the Authorization header.
-   **CORS**: Configured to allow requests from specific origins (configurable in `cors.config.ts`).
-   **Rate Limiting**: Implemented to prevent abuse (default: 200 requests per minute).
-   **Helmet**: Secures HTTP headers.
