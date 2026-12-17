# 🗳️ Digital Voting System

A full-stack web voting application built with the **MERN stack**. Voters register with their phone number, sign in, and cast **one vote** for a candidate. Results update instantly on the dashboard.

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

---

## ✨ Features

- **Registration and login:** voters sign up with name, photo URL, phone number and password.
- **Secure passwords:** hashed with `bcryptjs` before they are stored.
- **JWT authentication:** tokens expire after 12 hours and protect every voting endpoint.
- **One vote per voter:** the server records which candidate each user voted for and rejects a second vote.
- **Live results:** the candidate list and vote counts refresh after every vote.
- **Protected routes:** the dashboard and profile pages require a signed-in user.
- **Profile page:** shows the signed-in voter's details.
- **Vote reset endpoint:** clears all votes and voting records to start a new election.
- **Central error handling:** Express middleware returns consistent JSON errors and handles 404s.

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Redux Toolkit, React Router v6, React Hook Form, Axios, React Toastify, React Icons |
| Backend | Node.js, Express.js (ES modules), express-async-handler |
| Database | MongoDB with Mongoose |
| Auth | JSON Web Tokens, bcryptjs |
| Tooling | Nodemon, Concurrently, Create React App |

## 🏗️ Architecture

```
┌──────────────────────────────┐
│  React 18 + Redux Toolkit    │  screens: Home, Login, Register,
│  React Router (protected)    │  Dashboard, Profile
└──────────────┬───────────────┘
               │ REST (Axios, JWT in Authorization header)
┌──────────────▼───────────────┐
│  Node.js + Express           │  /api/user, /api/candidate
│  JWT auth middleware         │  error + 404 middleware
└──────────────┬───────────────┘
               │ Mongoose
┌──────────────▼───────────────┐
│  MongoDB                     │  users, candidates
└──────────────────────────────┘
```

## 📁 Project Structure

```
digital-voting-system/
├── backend/
│   ├── config/db.js              # MongoDB connection
│   ├── controllers/              # user + candidate logic
│   ├── middleware/               # JWT auth guard, error handlers
│   ├── models/                   # User and Candidate schemas
│   ├── routes/                   # /api/user, /api/candidate
│   ├── utils/generateToken.js    # JWT signing
│   └── server.js                 # Express entry point
├── frontend/
│   └── src/
│       ├── app/                  # Redux store, sample candidate data
│       ├── features/             # user + candidate slices and async actions
│       ├── routing/              # ProtectedRoute
│       ├── screens/              # Home, Login, Register, Dashboard, Profile
│       └── components/           # Header, Candidate card, Error
└── package.json                  # backend deps + dev scripts
```

## 🔌 API Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/user/register` | — | Register a new voter |
| POST | `/api/user/login` | — | Log in with phone and password; returns a JWT |
| GET | `/api/user/profile` | ✅ | Get the signed-in voter's profile |
| GET | `/api/candidate` | ✅ | List all candidates with vote counts |
| PUT | `/api/candidate/vote` | ✅ | Vote for a candidate (`{ "id": "<candidateId>" }`) |
| PUT | `/api/candidate/reset` | ✅ | Reset all votes |

Send the token as `Authorization: Bearer <token>`.

## 🚀 Getting Started

### Prerequisites
- Node.js 16–24. On Node 25 or later the backend crashes at startup, because `jsonwebtoken` depends on `buffer-equal-constant-time`, which uses the removed `SlowBuffer` API.
- A MongoDB database (local or MongoDB Atlas)

### Setup

```bash
git clone https://github.com/SUKALYANROY1/digital-voting-system.git
cd digital-voting-system

# install backend and frontend dependencies
npm install
npm install --prefix frontend

# create your environment file
cp .env.example .env    # then fill in your own values
```

`.env` (in the project root):

```env
NODE_ENV=development
PORT=5000
MONGO_URI=<your MongoDB connection string>
JWT_SECRET=<a long random secret>
```

### Run

```bash
npm run dev       # starts the API on :5000 and React on :3000
```

The React dev server proxies API calls to `http://localhost:5000`.

Load candidates into the `candidates` collection before voting. You can use the sample data in [`frontend/src/app/candidateData.js`](frontend/src/app/candidateData.js).

### Available scripts

| Command | Description |
|---|---|
| `npm start` | Start the backend server |
| `npm run server` | Start the backend with Nodemon (auto-restart) |
| `npm run client` | Start the React frontend |
| `npm run dev` | Run backend and frontend together with Concurrently |

## 🔐 Security Notes

- Passwords are hashed with bcrypt (10 salt rounds) by a Mongoose `pre('save')` hook and never returned by the API.
- Protected routes check a `Bearer` JWT signed with `JWT_SECRET` and load the user without the password field.
- Secrets live in `.env`, which is git-ignored. `.env.example` lists the required keys.

> This is an educational portfolio project and has not been security-audited. Don't use it for real elections.

## 🛣️ Roadmap

- [ ] Finish the admin panel UI (currently a placeholder)
- [ ] Restrict the vote reset endpoint to admin users
- [ ] Add candidate management (create, edit, delete) for admins
- [ ] Add a results chart and deploy a live demo

## 👨‍💻 Author

**Sukalyan Roy**: [Portfolio](https://sukalyan.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/sukalyan1/) · [GitHub](https://github.com/SUKALYANROY1)

## 📄 License

ISC (as declared in `package.json`).
