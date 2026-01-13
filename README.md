# GigFlow

GigFlow is a freelance marketplace platform that connects gig workers with opportunities. It features real-time bidding, job posting, and direct communication between clients and freelancers.

## Live Links
- **Frontend:** [https://gigflow-frontend-eight.vercel.app/](https://gigflow-frontend-eight.vercel.app/)
- **Backend:** [https://gigflow-backend-jil9.onrender.com](https://gigflow-backend-jil9.onrender.com)

## Tech Stack

### Frontend
- **Framework:** React (Vite)
- **State Management:** Redux Toolkit
- **Styling:** Tailwind CSS
- **Routing:** React Router DOM
- **HTTP Client:** Axios
- **Real-time:** Socket.io Client

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT, BCryptJS
- **Real-time:** Socket.io
- **Security:** CORS, Cookie Parser

## Project Structure

```
gigflow/
├── frontend/         # React + Vite frontend application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   └── utils/
│   └── ...
└── backend/          # Express + Node.js backend API
    ├── config/
    ├── controllers/
    ├── models/
    ├── routes/
    └── server.js
```

## Setup Instructions

### Prerequisites
- Node.js (v14+ recommended)
- MongoDB Connection String
- Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd gigflow
   ```

2. **Install Backend Dependencies:**
   ```bash
   cd backend
   npm install
   ```

3. **Install Frontend Dependencies:**
   ```bash
   cd ../frontend
   npm install
   ```

### Environment Variables

#### Backend
Create a `.env` file in the `backend` directory. You can use `.env.example` as a reference:

```bash
cd backend
cp .env.example .env
```
Update the values in `.env` with your own credentials (MongoDB URI, JWT Secret, etc.).

#### Frontend
Create a `.env` file in the `frontend` directory. You can use `.env.example` as a reference:

```bash
cd frontend
cp .env.example .env
```
Ensure `VITE_API_URL` points to your backend server (default: `http://localhost:3000`).

### Running Locally

1. **Start the Backend:**
   ```bash
   cd backend
   npm run dev
   ```
   Server runs on `http://localhost:3000`

2. **Start the Frontend:**
   Open a new terminal window:
   ```bash
   cd frontend
   npm run dev
   ```
   Application runs on `http://localhost:5173`

## Features
- User Authentication (Login/Register)
- Post Gigs/Jobs
- Bid on Gigs
- Real-time Notifications
- Dashboard Management
