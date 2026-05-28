# Full Stack Blogging Platform

A complete MERN Stack Blogging Platform built using React.js, Node.js, Express.js, and MongoDB.
The application supports JWT authentication, protected routes, CRUD operations for blog posts, nested comments, user profile management, and responsive UI design.

---

# 🚀 Project Features

## Authentication & Authorization

* User Registration
* User Login
* JWT Authentication
* Refresh Token Support
* Protected Routes
* Secure Password Hashing using bcrypt

## Blog Features

* Create Blog Posts
* Edit Blog Posts
* Delete Blog Posts
* View All Posts
* Like Blog Posts
* Search Blog Posts

## Comments System

* Add Comments
* Nested Comments
* Delete Comments

## User Features

* User Profile
* Update Profile
* Upload Profile Image

## Frontend Features

* Responsive UI
* Context API State Management
* Axios Interceptors
* Loading Indicators
* Error Handling

---

# 🛠️ Technology Stack

## Frontend

* React.js
* React Router DOM
* Axios
* Context API
* CSS / Tailwind CSS

## Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcrypt.js

## Deployment

* Vercel / Netlify (Frontend)
* Render / Railway (Backend)
* MongoDB Atlas

---

# 📁 Project Structure

```bash id="m8w1fz"
project-root/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.js
│   │   └── index.js
│   │
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   │
│   └── package.json
│
├── README.md
└── docker-compose.yml
```

---

# ⚙️ Installation Guide

# 1️⃣ Clone Repository

```bash id="y4z1tk"
git clone https://github.com/your-username/blog-platform.git
```

---

# 2️⃣ Navigate to Project Folder

```bash id="f7u5sd"
cd blog-platform
```

---

# 3️⃣ Backend Setup

```bash id="n1q6rw"
cd backend
npm install
```

## Create .env File

```env id="t5v9jb"
PORT=5000

MONGO_URI=mongodb://localhost:27017/blog-platform

JWT_SECRET=your_jwt_secret_key

JWT_REFRESH_SECRET=your_refresh_secret_key

NODE_ENV=development
```

## Start Backend Server

```bash id="v3n8pk"
npm run dev
```

Backend Server Running On:

```bash id="d2f4xw"
http://localhost:5000
```

---

# 4️⃣ Frontend Setup

```bash id="h6k2ly"
cd frontend
npm install
```

## Create .env File

```env id="g5w7pc"
REACT_APP_API_URL=http://localhost:5000/api
```

## Start Frontend Server

```bash id="j3p9qn"
npm start
```

Frontend Running On:

```bash id="s8m1ty"
http://localhost:3000
```

---

# 🔐 Authentication Flow

1. User registers using email and password
2. Password gets encrypted using bcrypt
3. JWT Access Token and Refresh Token are generated
4. Token stored in localStorage
5. Axios attaches token automatically to requests
6. Protected routes verify user authentication
7. Refresh token generates new access token after expiry

---

# 🌐 API Endpoints

## Authentication Routes

| Method | Endpoint           | Description      |
| ------ | ------------------ | ---------------- |
| POST   | /api/auth/register | Register User    |
| POST   | /api/auth/login    | Login User       |
| GET    | /api/auth/me       | Get Current User |

---

## Post Routes

| Method | Endpoint       | Description     |
| ------ | -------------- | --------------- |
| GET    | /api/posts     | Get All Posts   |
| GET    | /api/posts/:id | Get Single Post |
| POST   | /api/posts     | Create Post     |
| PUT    | /api/posts/:id | Update Post     |
| DELETE | /api/posts/:id | Delete Post     |

---

## Comment Routes

| Method | Endpoint                 | Description    |
| ------ | ------------------------ | -------------- |
| POST   | /api/comments/:postId    | Add Comment    |
| DELETE | /api/comments/:commentId | Delete Comment |

---

# 🧠 State Management

The application uses React Context API for:

* Authentication State
* User Data
* Blog Post State
* Error Handling
* Loading State

---

# 🛡️ Security Features

* JWT Authentication
* Password Hashing
* Protected API Routes
* CORS Configuration
* Environment Variables
* Input Validation

---

# 🎨 UI Features

* Responsive Design
* Loading Spinners
* Error Messages
* Search Functionality
* Rich Text Blog Editor

---

# 🧪 Testing

Testing includes:

* API Testing using Postman
* Authentication Validation
* CRUD Operation Testing
* Route Protection Testing
* MongoDB Integration Testing

---

# 🚀 Deployment Strategy

## Frontend Deployment

* Deploy React App using Vercel or Netlify

## Backend Deployment

* Deploy Node.js API using Render or Railway

## Database

* MongoDB Atlas Cloud Database

---

# 📸 Screenshots To Include

* Home Page
* Login Page
* Register Page
* Dashboard
* Create Blog Page
* Edit Blog Page
* Comment Section
* User Profile Page

---

# 👨‍💻 Author

Manjula Kalluri

---

# 📄 License

This project is licensed under the ISC License.
