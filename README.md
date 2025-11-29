# Portfolio Website - Backend API

A RESTful API built with Node.js, Express, and MongoDB for managing a personal portfolio website with blog functionality.

## Live API

- **API URL:** https://portfolio-api-pink-nu.vercel.app
- **Frontend Website:** https://portfolio-pink-green.vercel.app

## Source Code

- **Backend Repository:** https://github.com/Gui97306/portfolio-backend
- **Frontend Repository:** https://github.com/Gui97306/portfolio-frontend

## Features

- User authentication with JWT
- Password hashing with bcrypt
- CRUD operations for Projects
- CRUD operations for Blog Posts
- Comment system for blog posts
- Contact form message handling
- Protected routes with authorization
- Error handling middleware
- CORS enabled for cross-origin requests

## Tech Stack

- **Node.js** - Runtime Environment
- **Express.js** - Web Framework
- **MongoDB** - Database (with Mongoose ODM)
- **JSON Web Tokens (JWT)** - Authentication
- **bcrypt.js** - Password Hashing
- **Helmet** - Security Headers
- **CORS** - Cross-Origin Resource Sharing

---

## API Endpoints

### Base URL
```
https://portfolio-api-pink-nu.vercel.app
```

### Health Check

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | API health check |
| GET | `/api` | API information and available endpoints |

---

### Authentication Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/users/register` | Register a new user | Public |
| POST | `/api/users/login` | Login and get JWT token | Public |
| GET | `/api/users/profile` | Get current user profile | Protected |

#### Register User
**POST** `/api/users/register`

Request Body:
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "_id": "user_id",
  "username": "johndoe",
  "email": "john@example.com",
  "token": "jwt_token_here"
}
```

#### Login User
**POST** `/api/users/login`

Request Body:
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "_id": "user_id",
  "username": "johndoe",
  "email": "john@example.com",
  "token": "jwt_token_here"
}
```

---

### Projects Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/projects` | Get all projects | Public |
| GET | `/api/projects/:id` | Get single project by ID | Public |
| POST | `/api/projects` | Create new project | Protected |
| PUT | `/api/projects/:id` | Update project | Protected |
| DELETE | `/api/projects/:id` | Delete project | Protected |

#### Create Project
**POST** `/api/projects`

Request Body:
```json
{
  "title": "My Project",
  "description": "A description of my project",
  "imageUrl": "https://example.com/image.jpg",
  "repoUrl": "https://github.com/username/repo",
  "liveUrl": "https://myproject.com",
  "technologies": ["React", "Node.js", "MongoDB"]
}
```

---

### Blog Posts Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/blog` | Get all blog posts | Public |
| GET | `/api/blog/:id` | Get single post by ID | Public |
| POST | `/api/blog` | Create new blog post | Protected |
| PUT | `/api/blog/:id` | Update blog post (author only) | Protected |
| DELETE | `/api/blog/:id` | Delete blog post (author only) | Protected |

#### Create Blog Post
**POST** `/api/blog`

Request Body:
```json
{
  "title": "My Blog Post Title",
  "content": "This is the full content of my blog post...",
  "excerpt": "A short summary of the post",
  "coverImage": "https://example.com/cover.jpg",
  "tags": ["react", "javascript", "tutorial"],
  "published": true
}
```

---

### Comments Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/blog/:postId/comments` | Get comments for a post | Public |
| POST | `/api/blog/:postId/comments` | Add comment to post | Protected |
| DELETE | `/api/blog/:postId/comments/:commentId` | Delete comment (author only) | Protected |

#### Create Comment
**POST** `/api/blog/:postId/comments`

Request Body:
```json
{
  "body": "Great post! Thanks for sharing."
}
```

---

### Contact Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/contact` | Send contact message | Public |
| GET | `/api/contact` | Get all messages | Protected |
| DELETE | `/api/contact/:id` | Delete message | Protected |

#### Send Contact Message
**POST** `/api/contact`

Request Body:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "subject": "Project Inquiry",
  "message": "Hello, I'd like to discuss a project..."
}
```

---

## Authentication

Protected routes require a JWT token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

The token is returned when you register or login. Include it in all requests to protected endpoints.

---

## Installation & Local Development

### Prerequisites

- Node.js (v18 or higher)
- MongoDB database (local or MongoDB Atlas)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Gui97306/portfolio-backend.git
cd portfolio-backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```env
PORT=5001
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

4. Start the development server:
```bash
npm run dev
```

5. The API will be available at `http://localhost:5001`

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | `5001` |
| `MONGODB_URI` | MongoDB connection string | `mongodb+srv://...` |
| `JWT_SECRET` | Secret key for JWT signing | `your_secret_key` |
| `NODE_ENV` | Environment mode | `development` or `production` |

---

## Project Structure

```
portfolio-backend/
├── api/
│   └── index.js          # Vercel serverless entry
├── config/
│   └── db.js             # Database connection
├── controllers/
│   ├── userController.js
│   ├── projectController.js
│   ├── blogController.js
│   ├── commentController.js
│   └── contactController.js
├── middleware/
│   ├── authMiddleware.js
│   └── errorMiddleware.js
├── models/
│   ├── User.js
│   ├── Project.js
│   ├── BlogPost.js
│   ├── Comment.js
│   └── Message.js
├── routes/
│   ├── userRoutes.js
│   ├── projectRoutes.js
│   ├── blogRoutes.js
│   └── contactRoutes.js
├── server.js             # Local development entry
├── vercel.json           # Vercel configuration
├── package.json
└── .env.example
```

---

## Deployment

This API is deployed on **Vercel** as a serverless function.

To deploy your own:
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Set environment variables in Vercel dashboard:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `NODE_ENV=production`
4. Deploy!

---

## License

This project is open source and available under the MIT License.
