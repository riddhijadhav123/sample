# Pawmise

**Pawmise** is a full-stack pet-care and animal-welfare web application designed to connect people with services and activities that support pets and rescue animals.

The application provides a React-based frontend and a Node.js/Express backend with MongoDB for persistent data. It includes user authentication, pet adoption, pet boarding, a community board, and a shop experience that supports animal welfare initiatives.

---

## Features

### User Authentication

* User registration
* User login
* JWT-based authentication infrastructure
* Secure password hashing using `bcrypt`
* MongoDB-backed user data

### Pet Adoption

The adoption section allows users to explore pets and interact with the adoption workflow.

### Pet Boarding

Users can submit pet-boarding requests through the application.

The backend provides endpoints for:

* Creating boarding requests
* Retrieving boarding requests

### Community / Care Board

The application includes a board for community-related pet-care activities.

Users can interact with the board through the available backend API.

### Shop

The frontend includes:

* Shop page
* Product pages
* Product routing
* Shopping-related UI

The project is designed around the idea of supporting animal welfare through purchases.

### Responsive Frontend

The frontend is built with React and React Router and includes separate pages/components for:

* Login
* Home
* Adoption
* Boarding
* Shop
* Product details
* Navigation
* Community board

---

## Tech Stack

### Frontend

* **React 19**
* **React Router DOM 6**
* **Create React App / `react-scripts`**
* HTML5
* CSS3
* JavaScript

### Backend

* **Node.js**
* **Express 5**
* **MongoDB**
* **Mongoose**
* **JWT**
* **bcrypt**
* **CORS**
* **dotenv**
* **Razorpay SDK**

### Database

The backend uses MongoDB through Mongoose.

The application connects to a MongoDB database named:

```text
pawmise
```

---

## Project Structure

```text
sample/
│
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── boardController.js
│   │   └── visitController.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Board.js
│   │   └── Visit.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── board.js
│   │   └── visit.js
│   │
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   │   └── static assets
│   │
│   ├── src/
│   │   ├── Adopt.js
│   │   ├── Board.js
│   │   ├── Form.js
│   │   ├── Login.js
│   │   ├── Navbar.js
│   │   ├── Pet.js
│   │   ├── ProductPage.js
│   │   ├── Shop.js
│   │   ├── App.js
│   │   └── stylesheets
│   │
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
├── .gitattributes
├── vercel.json
├── package-lock.json
└── README.md
```

---

# Getting Started

## Prerequisites

Make sure the following are installed:

* Node.js
* npm
* MongoDB

You can verify Node.js and npm with:

```bash
node --version
npm --version
```

---

# 1. Clone the Repository

```bash
git clone https://github.com/riddhijadhav123/sample.git
```

Move into the project:

```bash
cd sample
```

---

# 2. Set Up the Backend

Move into the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

---

## Backend Environment Variables

Create a file named:

```text
backend/.env
```

Add the following:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_private_jwt_secret
PORT=5000
```

### Example

```env
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>/<database>
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
```

**Do not commit `.env` to Git.**

The backend currently checks for both `MONGO_URI` and `JWT_SECRET` when the server starts.

---

# 3. Start the Backend

From the `backend` directory:

```bash
npm start
```

The backend uses port `5000` by default:

```text
http://localhost:5000
```

The port can also be changed through the `PORT` environment variable.

---

# 4. Set Up the Frontend

Open a second terminal.

From the project root:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

The frontend uses Create React App and starts with `react-scripts start`.

The development application is normally available at:

```text
http://localhost:3000
```

---

# Application Routes

The React application currently defines the following routes:

| Route          | Purpose         |
| -------------- | --------------- |
| `/`            | Login           |
| `/login`       | Login           |
| `/home`        | Home page       |
| `/shop`        | Shop            |
| `/product/:id` | Product details |
| `/adopt`       | Pet adoption    |
| `/board`       | Pet boarding    |

These routes are defined in `frontend/src/App.js`.

---

# Backend API

The Express server currently exposes the following API groups.

## Authentication

### Register

```http
POST /api/register
```

### Login

```http
POST /api/login
```

The authentication routes are defined in `backend/routes/auth.js`.

---

## Boarding

### Create Boarding Request

```http
POST /api/board
```

### Get Boarding Requests

```http
GET /api/board
```

These routes are implemented in `backend/routes/board.js`.

---

## Visits

### Create Visit

```http
POST /api/visits
```

### Get Visits

```http
GET /api/visits
```

These routes are implemented in `backend/routes/visit.js`.

---

# Database

The backend uses **MongoDB** through **Mongoose**.

The database name configured by the server is:

```text
pawmise
```

Your MongoDB connection string is supplied through:

```env
MONGO_URI=...
```

The application should have access to a MongoDB instance before the backend is started.

---

# Running Frontend and Backend Together

Because the repository contains two separate applications, both need to be running during local development.

### Terminal 1 — Backend

```bash
cd backend
npm install
npm start
```

### Terminal 2 — Frontend

```bash
cd frontend
npm install
npm start
```

Architecture:

```text
                 Pawmise
                    │
          ┌─────────┴─────────┐
          │                   │
     React Frontend       Express Backend
       Port 3000             Port 5000
          │                   │
          └─────────┬─────────┘
                    │
                 MongoDB
```

---

# Deployment

The repository contains a `vercel.json` configuration intended to deploy the frontend and backend through Vercel.

The configuration maps:

```text
/api/*
```

to:

```text
/backend/server.js
```

and the remaining routes to the frontend build.

Before deploying, make sure the required backend environment variables are configured in the deployment platform:

```env
MONGO_URI=...
JWT_SECRET=...
```

Never commit production secrets to the repository.

---

# CodeSandbox

The repository is a **full-stack project with separate frontend and backend directories**.

If you are importing the project into CodeSandbox, the frontend should be treated as the React application:

```text
frontend/
```

The frontend's package configuration contains its own `package.json` and uses:

```bash
npm start
```

The backend is a separate Node.js application under:

```text
backend/
```

and requires the backend environment variables before it can start.

For a frontend-only preview, you can run:

```bash
cd frontend
npm install
npm start
```

For full-stack functionality, the backend and MongoDB connection must also be configured.

---

# Important Configuration Notes

## Environment Variables

Never commit the following values to Git:

```env
MONGO_URI
JWT_SECRET
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
```

Use environment variables instead.

---

## Payment Integration

The backend includes the Razorpay dependency and a payment-order endpoint.

However, the current Razorpay initialization in `backend/server.js` is commented out:

```js
// const Razorpay = require('razorpay');
```

and the Razorpay instance initialization is also commented out.

Therefore, the payment endpoint is **not currently ready for production use** and needs to be configured before `/api/payment/orders` can successfully create Razorpay orders.

---

# Development Commands

## Frontend

Install dependencies:

```bash
cd frontend
npm install
```

Start development server:

```bash
npm start
```

Create production build:

```bash
npm run build
```

Run tests:

```bash
npm test
```

These commands are defined in the frontend `package.json`.

---

## Backend

Install dependencies:

```bash
cd backend
npm install
```

Start server:

```bash
npm start
```

The backend currently uses:

```json
{
  "start": "node server.js"
}
```

---

# Security

Before deploying Pawmise to production:

* Use a strong, randomly generated `JWT_SECRET`.
* Keep MongoDB credentials private.
* Keep Razorpay credentials private.
* Configure appropriate CORS restrictions.
* Validate and sanitize user input on the backend.
* Add authentication/authorization middleware to protected API endpoints.
* Do not expose secrets through frontend environment variables.
* Do not commit `.env` files.
* Use HTTPS in production.
* Add proper error handling and request validation.

---

# Current Project Status

Pawmise currently contains:

* React frontend
* Express backend
* MongoDB/Mongoose integration
* User registration and login routes
* Pet adoption interface
* Pet boarding functionality
* Community board functionality
* Shop and product pages
* Vercel deployment configuration
* Razorpay dependency and payment endpoint scaffolding

Some production-readiness work is still required, particularly around payment configuration, API security, environment configuration, and deployment validation.

---

# Contributing

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Test both frontend and backend.
5. Commit your changes:

```bash
git add .
git commit -m "Add your feature"
```

6. Push the branch:

```bash
git push origin feature/your-feature
```

7. Open a Pull Request.

---

# License

No license is currently specified in this repository.

If this project is intended to be publicly distributed or open sourced, add an appropriate `LICENSE` file before publishing it as an open-source project.

---

## Repository

**GitHub:**
https://github.com/riddhijadhav123/sample

**Project:** Pawmise

**Type:** Full-stack web application
