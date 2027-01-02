# OTP Authentication Demo

A React and Express demo that walks through requesting and verifying a one-time code with simulated delivery.

![OTP Authentication Demo preview](otp-demo-preview.png)

![React](https://img.shields.io/badge/Frontend-React-blue?logo=react)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green?logo=node.js)
![Auth](https://img.shields.io/badge/Feature-OTP-yellow)
![License](https://img.shields.io/badge/License-MIT-green)



## Project Summary

A React and Express demo of a one-time password login flow with simulated code delivery. Use it to explore the frontend form, backend verification, and success and error states.

---

## 🚀 Features

- One-Time Password (OTP) based login
- Frontend form validation and error handling
- Code generation and verification
- Feedback UI for success & failure states
- Scalable and modular architecture

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React |
| Backend | Node.js (Express) |
| API | REST |
| Security | OTP Code Verification |
| Build / Dev | npm / Vite / Node |

---

## 📁 Project Structure

OTP-Authentication-Demo/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── app.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── otp-demo-preview.png
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── styles.css
│   ├── package.json
│   └── vite.config.js
│
└── README.md
---

## 📌 Installation

### 1️⃣ Backend Setup

cd backend
npm install
Start the backend server:

npm run start
The backend API runs on:

http://localhost:5000
---

### 2️⃣ Frontend Setup

cd frontend
npm install
Start the development environment:

npm run dev
Frontend runs on:

http://localhost:5173
---

## 🛡️ Authentication Flow

1. User enters phone/email
2. Backend generates OTP code
3. OTP code is sent (simulated)
4. User enters received OTP
5. Backend verifies and confirms login

---

## 🔐 Security Considerations

- OTP time expiry
- Secure code storage (in memory / database)
- Server-side validation

---

## 💡 Future Enhancements

- Real SMS / Email OTP delivery (Twilio / SendGrid)
- Token-based session (JWT)
- Rate limiting
- CAPTCHA support
- Database persistence (MongoDB / SQL)

---

## 📄 License

MIT License

---

## 👨‍💻 About the Developer

Jawa Sakher  
Full-stack Engineer with focus on secure authentication, modular architecture, and realtime workflows.

GitHub: https://github.com/jawasakher

---

This project demonstrates practical implementation of an OTP login flow and full-stack integration.
