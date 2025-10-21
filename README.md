# Real-Time Chat Application (MERN + Socket.io)

This project is a **real-time chat application** built using the **MERN Stack** with **Socket.io** for instant messaging between users.  
It supports authentication, user-to-user messaging, and online status updates — similar to a simplified version of WhatsApp or Messenger.

---

## 💬 Features
- Real-time one-to-one chat using **Socket.io**
- Authentication (Login/Signup) using JWT and bcrypt
- Zustand for global state management in frontend
- Online/offline user tracking
- Secure backend API routes (Express + MongoDB)
- Responsive chat UI built using React and TailwindCSS
- Error handling and token-based authorization

---

## ⚙️ Tech Stack
- **Frontend:** React, Zustand, Axios, TailwindCSS  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB (Mongoose)  
- **Authentication:** JWT, bcrypt  
- **Real-time:** Socket.io  

---

## 🧠 Architecture Overview
1. **User Authentication:**  
   - Users register/login → backend verifies credentials → JWT token issued.  
   - Token stored in cookies for secured sessions.

2. **Socket Connection:**  
   - On login, each user connects to the Socket.io server.  
   - The server keeps track of active users.

3. **Messaging:**  
   - When one user sends a message → event is emitted to backend via socket → delivered to recipient instantly.  
   - Messages are also stored in MongoDB for persistence.

4. **Frontend:**  
   - Zustand used for managing auth state and active chat states.  
   - Axios communicates with backend REST APIs.  

---

## 🚀 Deployment
Currently hosted locally.  
Will soon be deployed using:
- **Render** for backend  
- **Vercel** for frontend  

---

## 📅 Project Status
The full source code will be uploaded soon after documentation and testing completion.

---

> 🧩 *Built as part of my MERN stack learning journey — focused on real-time communication using Socket.io.*
