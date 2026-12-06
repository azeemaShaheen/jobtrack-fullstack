<div align="center">

![JobTrack](https://capsule-render.vercel.app/api?type=waving&color=0:881337,50:db2777,100:f9a8d4&height=200&section=header&text=JobTrack&fontSize=55&fontColor=ffffff&fontAlignY=35&desc=Job%20Application%20Management%20Platform&descAlignY=57&descSize=17)

### Organize your applications. Track your progress. Manage your career.

[![Live Demo](https://img.shields.io/badge/Live_Demo-DB2777?style=for-the-badge&logo=vercel&logoColor=white)](https://jobtrack-frontend-delta.vercel.app/)
![MERN Stack](https://img.shields.io/badge/MERN_Stack-881337?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Deployed-BE185D?style=for-the-badge)

</div>

---

## 🌷 Overview

**JobTrack** is a full-stack web application designed to help job seekers organize and manage their job applications through a centralized dashboard.

Instead of manually tracking applications across spreadsheets and notes, users can manage application records, monitor their progress, schedule interviews and maintain relevant information in one place.

The application is built using the MERN stack with JWT-based authentication and user-specific application management.

---

## ✨ Key Features

- User registration and login
- JWT-based authentication
- Password hashing using bcrypt
- Personalized dashboard
- Create, read, update and delete job applications
- Application status management
- Search and filtering
- Interview scheduling fields
- Application notes
- User-specific application records
- Responsive user interface
- Persistent database storage

---

## 💻 Technology Stack

### Frontend

![React](https://img.shields.io/badge/React-881337?style=flat-square&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-881337?style=flat-square&logo=javascript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-881337?style=flat-square&logo=vite&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-881337?style=flat-square&logo=css3&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-BE185D?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-BE185D?style=flat-square&logo=express&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-BE185D?style=flat-square)

### Database

![MongoDB](https://img.shields.io/badge/MongoDB-DB2777?style=flat-square&logo=mongodb&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-DB2777?style=flat-square&logo=mongodb&logoColor=white)

### Authentication & Deployment

![JWT](https://img.shields.io/badge/JWT-9D174D?style=flat-square&logo=jsonwebtokens&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcrypt-9D174D?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-9D174D?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-9D174D?style=flat-square&logo=git&logoColor=white)

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[User] --> B[React Frontend]
    B <-->|REST API / HTTPS| C[Node.js and Express.js]
    C <-->|Database Operations| D[(MongoDB)]
    C --> E[JWT Authentication]
    E --> C

    style A fill:#fce7f3,stroke:#db2777,color:#881337
    style B fill:#fce7f3,stroke:#db2777,color:#881337
    style C fill:#fce7f3,stroke:#db2777,color:#881337
    style D fill:#fce7f3,stroke:#db2777,color:#881337
    style E fill:#fce7f3,stroke:#db2777,color:#881337
```

The React frontend communicates with the Express backend through REST APIs. The backend handles authentication, application logic and database operations.

MongoDB stores user accounts and application records, while JWT is used to authenticate protected requests.

---

## 📁 Project Structure

```text
jobtrack-fullstack/
│
├── client/           # React frontend
├── server/           # Node.js and Express backend
├── .gitignore        # Ignored files and configurations
└── README.md         # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Before running the application locally, make sure you have:

- Node.js 20 or later
- npm
- Git
- MongoDB Community Server or MongoDB Atlas

### 1. Clone the Repository

```bash
git clone https://github.com/azeemaShaheen/jobtrack-fullstack.git
cd jobtrack-fullstack
```

### 2. Configure the Backend

Open a terminal using Windows PowerShell:

```powershell
cd server
npm install
Copy-Item .env.example .env
```

Generate a secure JWT secret:

```powershell
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Copy the generated value into the `JWT_SECRET` variable inside `server/.env`.

Configure your MongoDB connection string and start the backend:

```powershell
npm run dev
```

### 3. Configure the Frontend

Open another terminal from the project root:

```powershell
cd client
npm install
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

---

## 🔐 Environment Variables

Configure the following variables in the backend `.env` file.

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB database connection string |
| `JWT_SECRET` | Secret used for JWT authentication |
| `CLIENT_ORIGIN` | Allowed frontend origin |

For frontend deployment:

| Variable | Purpose |
|----------|---------|
| `VITE_API_URL` | Backend API URL ending in `/api` |

Never commit actual environment variables, database credentials or authentication secrets to GitHub.

---

## 🧪 Testing the Application

After starting the application:

1. Register a new account.
2. Sign in using your credentials.
3. Create a job application record.
4. Update its application status.
5. Test search and filtering.
6. Add interview information and notes.
7. Delete an application.
8. Sign out and sign in again to verify persistence.
9. Register a second account to verify user-specific data isolation.

Session tokens are stored in memory. Refreshing the page requires signing in again.

---

## 🌐 Deployment

The application is designed for separate frontend and backend deployment.

### Frontend

- Hosting: Vercel
- Framework: Vite
- Root directory: `client`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL`

### Backend

Deploy the server to a compatible Node.js hosting environment and configure:

- `MONGODB_URI`
- `JWT_SECRET`
- `CLIENT_ORIGIN`

### Database

MongoDB Atlas can be used for cloud-based database storage.

**Live Application:**  
https://jobtrack-frontend-delta.vercel.app/

---

## 🔒 Security & Current Limitations

- Passwords are hashed using bcrypt.
- JWT is used for authentication.
- Application records are separated by user.
- Session tokens are stored in memory.
- Environment variables must remain private.

This application is a portfolio project and is not a fully hardened production service.

---

## 📌 Future Improvements

- Password recovery
- Email verification
- Persistent authentication sessions
- Interview reminders
- Rate limiting
- Application analytics
- Automated testing
- Operational monitoring
- Additional security testing

---

## 👩‍💻 Developer

**Azeema Shaheen**

Full-Stack Developer | Computer Science Graduate

[![GitHub](https://img.shields.io/badge/GitHub-881337?style=for-the-badge&logo=github&logoColor=white)](https://github.com/azeemaShaheen)
[![Portfolio](https://img.shields.io/badge/Portfolio-BE185D?style=for-the-badge&logo=vercel&logoColor=white)](https://azeema-portfolio.vercel.app/)
[![Email](https://img.shields.io/badge/Email-DB2777?style=for-the-badge&logo=gmail&logoColor=white)](mailto:azeemashaheen.work@gmail.com)

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:f9a8d4,50:db2777,100:881337&height=100&section=footer)

</div>
