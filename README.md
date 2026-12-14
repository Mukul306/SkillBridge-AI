📋 Table of Contents

The Problem & Solution

Key Technical Achievements

Platform Modules

Core Features & Business Impact

Comprehensive Tech Stack

Project Structure

Local Development Setup

Core API Architecture

Platform Deployment

Let's Connect

💡 The Problem & Solution

Traditional recruitment involves manually reading hundreds of resumes to find qualified candidates, leading to reviewer fatigue, inconsistency, and prolonged hiring cycles.

AI Resume Analyzer streamlines this by automating the initial screening phase. By combining a responsive user interface with Natural Language Processing (via Google Gemini AI), the platform reads resumes, compares them contextually against job descriptions, and outputs a compatibility score alongside actionable insights.

🚀 Key Technical Achievements

Seamless AI Integration: Engineered a backend service that integrates @google/generative-ai to perform contextual analysis of unstructured PDF parsing data, mapping raw text to structured JSON assessments.

High-Performance UI/UX: Built with React 19, Vite, and TailwindCSS 4, delivering responsive feedback through optimistic UI updates, Framer Motion animations, and custom skeleton loaders.

Actionable Data Visualization: Implemented dynamic recruitment dashboards using Recharts to present complex datasets (skills distribution, application volume trends) in an easily digestible format.

Robust Full-Stack Architecture: Designed a scalable MERN stack application utilizing a clear separation of concerns (Controllers, Routes, Services) and RESTful endpoints.

🧭 Platform Modules

1. Dashboard & Analytics

Executive view of real-time KPIs, monthly application trends, and AI-detected top skills designed for quick, data-driven decision-making.

2. Intelligent Resume Analyzer

The core AI engine. Upload a PDF resume and supply a job description. The system evaluates ATS compatibility, identifies skill gaps, and extracts core competencies dynamically.

3. Smart Job Finder

AI-powered talent sourcing mapped from extracted candidate skills, featuring fluid hover animations, dynamic match score badges, and graceful empty-state handling.

4. Job Requisitions & Talent Pool

Create active job postings and manage the centralized candidate database. View detailed AI analysis for any applicant in a single click.

✨ Core Features & Business Impact

Feature

Business Value

🤖 Automated Screening

Saves hours of manual PDF review by rapidly evaluating candidate profiles.

📊 Precision Match Scoring

Delivers structured, percentage-based compatibility scores to rank applicants quickly.

🔍 Skill Gap Analysis

Highlights exact technical and soft skill matches to support consistent evaluation.

📈 Interactive Analytics

Visualizes application trends and candidate quality through a real-time dashboard.

💼 Smart Job Sourcing

Recommends relevant job openings based directly on a candidate's extracted profile.

🎨 Modern UX/UI

Built with an accessible, responsive interface featuring native Dark Mode support.

🏗️ Comprehensive Tech Stack

Frontend Architecture

Framework: React 19 + Vite 7 (Fast HMR and optimized build times)

Styling: TailwindCSS 4 (Utility-first, customized design system)

Animations: Framer Motion (Orchestrating staggered page transitions)

Data Visualization: Recharts (Interactive Area, Bar, and Doughnut charts)

State & Data Fetching: SWR (Stale-while-revalidate for performant caching, syncing, and refetching)

Routing: React Router DOM v7 (Client-side routing with optimized layouts)

Backend Architecture

Runtime & Framework: Node.js with Express 5

Database Layer: MongoDB with Mongoose ODM (Includes mongodb-memory-server for zero-config local prototyping)

AI Services: Google Generative AI SDK (@google/generative-ai)

File Processing: Multer handling multipart/form-data & pdf-parse for text extraction

📁 Project Structure

ai-resume-analyzer/
├── client/                  # React 19 + Vite Frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components, charts & skeletons
│   │   ├── pages/           # Dashboard, Resume Analyzer, Job Finder, Jobs, Candidates
│   │   ├── services/        # API client & SWR fetchers
│   │   └── App.jsx          # Routing & layout configuration
│   └── package.json
├── server/                  # Node.js + Express 5 Backend
│   ├── controllers/         # Request handlers for resumes, jobs & analytics
│   ├── models/              # Mongoose schemas
│   ├── routes/              # RESTful API route definitions
│   ├── services/            # Gemini AI prompt & PDF parsing logic
│   └── server.js            # Entry point & MongoDB connection
└── README.md


🚀 Local Development Setup

The project runs locally out of the box using an automatic in-memory MongoDB instance—no external database setup required.

Prerequisites

Node.js (v18 or higher)

npm (v9 or higher)

Google Gemini API Key

1. Clone the Repository

git clone https://github.com/1tsadityaraj/ai-resume-analyzer.git
cd ai-resume-analyzer


2. Backend Setup & Run

cd server

# Install backend dependencies
npm install


Create a .env file inside the server/ directory:

macOS / Linux:

printf "PORT=5001\nGEMINI_API_KEY=your_google_gemini_api_key_here\n" > .env


Windows (PowerShell):

Set-Content -Path .env -Value "PORT=5001`nGEMINI_API_KEY=your_google_gemini_api_key_here"


(Optional) Add MONGO_URI=your_mongodb_connection_string to .env if you want to connect to MongoDB Atlas instead of the automatic in-memory database.

Start the backend server:

npm run dev


The API server will run at http://localhost:5001.

3. Frontend Setup & Run

Open a new terminal window and navigate to the client folder:

cd ../client

# Install frontend dependencies
npm install


(Optional) Create a .env file inside client/ if your backend runs on a custom port or URL:

VITE_API_URL=http://localhost:5001


Start the React development server:

npm run dev


Open http://localhost:5173 in your browser to explore the platform.

🔌 Core API Architecture

Production Base URL: https://ai-resume-analyzer-22f8.onrender.com

Local Base URL: http://localhost:5001

Method

Endpoint

Description

Request Body / Query

POST

/api/resume/analyze

Core AI Route: Uploads PDF, parses text, and queries Gemini for ATS matching.

multipart/form-data (resume, jobDescription)

GET

/api/candidates

Retrieves the paginated talent pool database.

?page, ?limit

GET

/api/job-finder

Triggers the AI recommendation engine based on saved skills.

?candidateId / skills

GET

/api/analytics

Aggregates and serves metrics for dashboard data visualization.

—

GET / POST

/api/jobs

CRUD operations for managing job requisitions.

JSON (title, department, requirements)

🌍 Platform Deployment

This full-stack application is deployed and accessible online:

Backend Pipeline (Render)

Live API URL: https://ai-resume-analyzer-22f8.onrender.com/

Deployed as a managed Node web service with environment variables configured through Render's dashboard. (Note: On Render's free tier, the first request after inactivity typically takes ~30 seconds due to cold start.)

Frontend Pipeline (Vercel)

Live Demo URL: https://client-blue-xi.vercel.app

Deployed on Vercel's Edge Network for low-latency global access, integrated via GitHub for continuous deployment (CI/CD).

🤝 Let's Connect!

I built this platform to showcase end-to-end architecture, API design, and responsive frontend engineering in a full-stack AI application. Feel free to explore the live demo, test the API endpoints, or reach out to collaborate!