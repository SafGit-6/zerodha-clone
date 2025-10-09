💹 Zerodha Clone

A frontend-focused clone of Zerodha
 — India’s leading stock trading platform.
This project replicates Zerodha’s dashboard interface and trading experience, powered by React for the frontend and a lightweight Node.js/Express backend for handling basic API operations.
✨ Features

🧠 React-based Dashboard — Interactive and responsive UI inspired by Zerodha

🔐 Basic Authentication — Login and signup flow with mock backend support

📊 Portfolio Overview — Simulated portfolio, stocks, and analytics

🔄 API Integration — Backend endpoints for authentication and data exchange

⚙️ Modular Codebase — Clean separation of frontend and backend logic

📱 Responsive Design — Optimized for both desktop and mobile devices

🧠 Architecture Overview

This project follows a frontend-first architecture with a minimal backend layer:

Frontend (React) → Handles UI rendering, routing, and state management

Backend (Node.js + Express) → Manages API routes for authentication and mock data

📁 Project Structure
zerodha-clone/
├── .gitignore
├── backend/
│   ├── controllers/       # API logic
│   ├── routes/            # Backend routes
│   ├── util/              # Utility/helper functions
│   ├── index.js           # Backend entry point
│   ├── package.json
│   └── package-lock.json
├── dashboard/
│   ├── public/            # Static assets
│   ├── src/               # React components and logic
│   │   ├── components/    # UI components
│   │   ├── pages/         # Page-level views
│   │   ├── services/      # API calls (Axios)
│   │   ├── hooks/         # Custom React hooks
│   │   └── App.js         # Root component
│   ├── package.json
│   └── package-lock.json
└── README.md

⚙️ Getting Started

✅ Prerequisites

Node.js (v16 or later)

npm (v8 or later)

(Optional) Docker for deployment

🧩 Installation

Clone the repository

git clone https://github.com/SafGit-6/zerodha-clone.git
cd zerodha-clone


Install backend dependencies

cd backend
npm install


Install frontend dependencies

cd ../dashboard
npm install

▶️ Running the Application

Start the Backend
cd backend
npm start

Start the Frontend
cd dashboard
npm start


By default:

Frontend: runs on http://localhost:3000

Backend: runs on http://localhost:5000

💻 Frontend (React Dashboard)

The React dashboard mimics Zerodha’s trading interface and focuses on usability and design.

Key Highlights

Built with React and React Router

Uses Axios for API requests

Styled using Tailwind CSS / CSS Modules

Follows a component-based architecture for scalability

Core Features

Dynamic dashboard UI

Stock overview and simulated market data

Light/dark mode toggle (optional enhancement)

🧩 Backend (API Server)

The backend is a lightweight Node.js + Express setup designed to support the frontend.
It primarily handles mock authentication and sample API responses.

Key Directories

routes/ – Defines endpoints for authentication and portfolio data

controllers/ – Logic for each route

util/ – Helper utilities

🧰 Technologies Used

Frontend

React.js

React Router DOM

Axios

Tailwind CSS

Backend

Node.js

Express.js

CORS / dotenv

(Optional) JSON files or MongoDB for mock data
