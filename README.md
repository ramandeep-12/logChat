# 💬 LogChat — Real-Time MERN Chat Application

LogChat is a full-stack real-time chat application built using the **MERN stack** and **Socket.IO**.  
It enables users to securely authenticate, exchange messages instantly, and manage conversations with a modern, responsive UI.

This project focuses on real-time communication, clean backend architecture, and scalable full-stack design.

---

## 🚀 Key Features

- 🔐 Secure user authentication (Signup / Login / Logout)
- 💬 Real-time messaging using Socket.IO
- 🍪 JWT-based authentication with HTTP-only cookies
- 🧑 User profile management with profile picture upload
- ⚡ Fast frontend built with Vite + React
- 🎨 Modern UI using Tailwind CSS
- 📦 Modular backend architecture
- 🌐 CORS-enabled API communication

---

## 🏗️ High-Level Architecture

- **Frontend** handles UI, routing, and API calls
- **Backend** manages authentication, messages, and sockets
- **MongoDB Atlas** stores users and messages
- **Socket.IO** enables real-time bidirectional communication
- **JWT Cookies** secure user sessions

---

## ⚙️ Technology Stack

### 🔹 Frontend
- React
- Vite
- Tailwind CSS
- Axios
- Zustand
- Socket.IO Client

### 🔹 Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- Socket.IO
- JWT Authentication
- bcrypt (Password Hashing)
- Cloudinary (Image Uploads)

---

## 🔐 Environment Variables

Create a `.env` file inside the **backend** directory:

```env
PORT=2000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/logchat
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```
## ⚠️ Important

- Replace `<username>` and `<password>` with your **MongoDB Atlas credentials**
- Make sure the `.env` file is added to `.gitignore`
- Never commit sensitive credentials to GitHub

---

## ▶️ How to Start the Project (Step-by-Step)

### ✅ Prerequisites

Make sure you have the following installed:

- **Node.js** (v18 or later recommended)
- **npm**
- **MongoDB Atlas account**

---
