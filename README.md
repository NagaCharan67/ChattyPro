# ChatAppPro

The ChatApp Pro is a full-stack web application built with React and Vite for the frontend and Node.js for the backend, designed to provide a seamless, real-time chat experience. This project demonstrates a modern web application architecture using the latest technologies.

## Live Demo

Check out the live version of the application here:
**[https://chatapppro.onrender.com](https://chatapppro.onrender.com)**

## Features
- Real-time one-on-one messaging with **Socket.IO**
- Secure user authentication and authorization using **JWT & bcryptjs**
- Online user presence tracking
- Image sharing in messages via **Cloudinary**
- Full-stack application using the **MERN** stack (MongoDB, Express.js, React, Node.js)
- Fast development with **Vite's** Hot Module Replacement (HMR)
- Responsive design for various devices



## Installation
After cloning or forking the repository, install the dependencies for both the frontend and backend:

### Frontend
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install the frontend dependencies:
   ```bash
   npm install
   ```

### Backend
1. Navigate to the `backend` directory from the project root:
   ```bash
   cd backend
   ```
2. Install the backend dependencies:
   ```bash
   npm install
   ```

## Running the Project
To run the application in development mode, you first need to set up your environment variables.

### Environment Variables
1.  In the root directory of the project (`ChatAppPro`), create a `.env` file.
2.  Add the following variables, replacing the placeholder values with your actual credentials.

    ```env
    # MongoDB Connection String
    MONGODB_URI=your_mongodb_connection_string

    # Server Port
    PORT=5001

    # JWT Secret for signing tokens
    JWT_SECRET=your_super_secret_jwt_key

    # Cloudinary Credentials for image storage
    CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
    CLOUDINARY_API_KEY=your_cloudinary_api_key
    CLOUDINARY_API_SECRET=your_cloudinary_api_secret

    # Node Environment
    NODE_ENV=development
    ```

### Running the Application
Follow these steps to run the application:

#### Backend
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Start the backend application (this will use `nodemon` to watch for changes):
   ```bash
   npm run dev
   ```
3. The backend will be running on the port specified in your `.env` file (e.g., 5001).

#### Frontend
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Start the frontend application:
   ```bash
   npm run dev
   ```
3. Open your browser and navigate to `http://localhost:5173` to see the frontend application in action.
