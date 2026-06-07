# 📝 Blog Platform with Comments

A full-stack blogging platform built using the MERN Stack (MongoDB, Express.js, React.js, Node.js). The platform allows users to create, publish, edit, and manage blog posts while interacting through comments and discussions.

---

## 🚀 Overview

This project provides a modern blogging experience where users can share ideas, knowledge, and experiences through articles. Readers can engage with content by commenting and interacting with blog posts.

The platform is designed to offer an intuitive user experience with secure authentication, content management, and database integration.

---

## ✨ Features

### User Authentication
- User Registration
- Secure Login & Logout
- JWT Authentication
- Protected Routes

### Blog Management
- Create Blog Posts
- Edit Blog Posts
- Delete Blog Posts
- View Published Articles
- Rich Text Editor Support

### Comments & Interaction
- Add Comments
- View Comments
- User Discussions
- Community Engagement

### Additional Features
- Responsive Design
- User Profiles
- RESTful API Integration
- MongoDB Database Support

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Other Tools
- JWT Authentication
- CKEditor
- Docker Support

---

## 📂 Project Structure

```bash
Blog-Platform-With-Comments/
│
├── front-end/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.js
│
├── back-end/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   └── services/
│   │
│   ├── public/
│   └── server.js
│
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Lekya1511/Blog-Platform-With-Comments.git

cd Blog-Platform-With-Comments
```

---

## Backend Setup

```bash
cd back-end
npm install
```

Create a `.env` file:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

CLIENT_URL=http://localhost:3000
```

Start Backend Server:

```bash
npm start
```

---

## Frontend Setup

```bash
cd front-end

npm install

npm start
```

Application runs on:

```text
Frontend: http://localhost:3000

Backend: http://localhost:5000
```

---

## 📡 API Features

### Authentication

```http
POST /api/users/register

POST /api/users/login
```

### Blogs

```http
GET    /api/blogs

POST   /api/blogs

PUT    /api/blogs/:id

DELETE /api/blogs/:id
```

### Comments

```http
GET    /api/comments

POST   /api/comments

DELETE /api/comments/:id
```

---

## 🗄️ Database Collections

### Users

```javascript
{
  name,
  email,
  password
}
```

### Blogs

```javascript
{
  title,
  content,
  author,
  category,
  createdAt
}
```

### Comments

```javascript
{
  blogId,
  userId,
  comment,
  createdAt
}
```

---

## 📸 Screenshots

Add screenshots of:

- Home Page
- Login Page
- Registration Page
- Blog Editor
- Blog Details Page
- Comments Section
- User Dashboard

---

## 🎯 Future Enhancements

- Blog Categories
- Like & Share Functionality
- Rich Media Uploads
- Dark Mode
- Email Notifications
- Bookmark Articles
- AI Content Suggestions

---

## 🌐 Deployment

### Frontend
Vercel

### Backend
Render

### Database
MongoDB Atlas

---

## 👨‍💻 Author

### Lekya Dosakayala

**B.Tech – Computer Science and Engineering**

GitHub: https://github.com/Lekya1511

LinkedIn: https://www.linkedin.com/in/lekya-dosakayala-b252b0320/

Email: lekyadosakayala@gmail.com

---

## 📄 License

This project is intended for educational, internship, portfolio, and learning purposes.

---

## ⭐ Support

If you found this project useful, consider giving it a star on GitHub.
