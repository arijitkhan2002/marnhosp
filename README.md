
## Overview

The Hospital Management System is a web application designed to streamline hospital operations, manage patient records, and enhance the overall efficiency of healthcare services. This application is built using React for the frontend and Node.js with Express for the backend, along with MongoDB for data storage.

## Features

- User authentication for patients, doctors, and admins
- Patient management including records and appointments
- Doctor management with profiles and schedules
- Admin dashboard for overseeing hospital operations
- Responsive design for mobile and desktop users

## Technologies Used

- **Frontend:**
  - React
  - React Router
  - Tailwind CSS
  - Lucide Icons
  - Axios for API calls

- **Backend:**
  - Node.js
  - Express
  - MongoDB
  - Mongoose
  - JWT for authentication
  - dotenv for environment variable management

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)

### 
1 Installation



2. Navigate to the frontend directory and install dependencies:

   ```bash
   cd frontend
   npm install
   ```

3. Navigate to the backend directory and install dependencies:

   ```bash
   cd backend
   npm install
   ```

4. Update a `/backend/server.js` & `/backend/createAdmin.js` file in the backend directory and add your MongoDB connection string:

   `
5. To create first admin, add your details to `/backend/createAdmin.js` file in backend directory:

    ```js
    const admin = new Admin({
      firstName: "abc",
      lastName: "xyz",
      email: "abc@gmail.com",
      password: "xyz123", 
      role: "admin"
    });
    ```

    T

### Running the Application

1. Start the backend server:

   ```bash
   cd backend
   node server.js
   ```

2. Start the frontend application:

   ```bash
   cd frontend
   npm start
   ```

3. Open your browser and navigate to `http://localhost:3000` to view the application.

## Available Scripts

In the frontend directory, you can run:

- `npm start`: Runs the app in development mode.
- `npm test`: Launches the test runner.
- `npm run build`: Builds the app for production.
- `npm run eject`: Ejects the configuratio

