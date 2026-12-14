# 🤖 AI Resume Analyzer

An AI-powered recruitment platform that analyzes resumes, evaluates candidate skills, and matches candidates with job descriptions using Google Gemini AI.

## 📋 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Platform Modules](#-platform-modules)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [Deployment](#-deployment)
- [Future Improvements](#-future-improvements)

## 💡 Overview

AI Resume Analyzer is a full-stack MERN application designed to simplify the recruitment process.

The platform uses Google Gemini AI to analyze PDF resumes and compare candidate profiles against job descriptions. It generates compatibility scores, identifies matching skills, highlights skill gaps, and provides actionable recruitment insights.

The application helps recruiters make faster and more informed hiring decisions through AI-powered resume screening and interactive analytics.

## 🎯 Problem Statement

Traditional recruitment involves manually reviewing hundreds of resumes to identify suitable candidates.

This process is:
- Time-consuming and repetitive.
- Difficult to manage at scale.
- Prone to inconsistent candidate evaluation.
- Challenging when comparing technical skills with job requirements.

### Our Solution

AI Resume Analyzer automates the initial resume screening process.

Users can upload a resume and provide a job description. The AI engine analyzes the candidate's information and generates structured results, including:

- Resume compatibility score.
- Matching technical and soft skills.
- Missing or required skills.
- Candidate strengths.
- Improvement suggestions.

## 🚀 Key Features

- **AI Resume Analysis:** Analyzes PDF resumes using Google Gemini AI.
- **ATS Compatibility Score:** Generates a percentage-based job compatibility score.
- **Skill Gap Analysis:** Identifies matching and missing skills.
- **Smart Job Finder:** Recommends relevant job opportunities based on candidate skills.
- **Recruitment Dashboard:** Displays application statistics and hiring insights.
- **Candidate Management:** Maintains a centralized talent pool.
- **Job Management:** Create and manage job requisitions.
- **Interactive Charts:** Visualizes recruitment data using Recharts.
- **Responsive UI:** Supports different screen sizes.
- **Dark Mode:** Provides a modern user experience.

## 🧭 Platform Modules

### 1. Dashboard & Analytics

Provides an overview of recruitment activities.

- Total applications.
- Monthly application trends.
- Top candidate skills.
- Recruitment analytics.
- Interactive charts.

### 2. Intelligent Resume Analyzer

The main AI-powered module.

- Upload PDF resumes.
- Enter job descriptions.
- Extract resume text.
- Analyze candidate qualifications.
- Generate compatibility scores.
- Identify skill gaps.

### 3. Smart Job Finder

Helps candidates discover relevant job opportunities.

- Skill-based job recommendations.
- Candidate-job matching.
- Dynamic match score badges.
- Interactive job listings.

### 4. Job Requisitions

Allows recruiters to manage job openings.

- Create job postings.
- Manage job requirements.
- View available positions.
- Organize recruitment requirements.

### 5. Talent Pool

Provides centralized candidate management.

- View candidate profiles.
- Access candidate information.
- Review AI-generated analysis.
- Manage applicant records.

## ✨ Core Features & Business Impact

| Feature | Business Value |
|---|---|
| Automated Screening | Reduces manual resume review |
| AI Match Scoring | Helps compare candidates with job requirements |
| Skill Gap Analysis | Identifies missing and matching skills |
| Interactive Analytics | Supports data-driven recruitment |
| Smart Job Finder | Helps discover relevant opportunities |
| Candidate Management | Organizes applicant information |
| Responsive UI | Improves accessibility and usability |

## 🏗️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | User interface development |
| Vite 7 | Frontend build tool |
| Tailwind CSS 4 | Styling and responsive design |
| Framer Motion | UI animations |
| Recharts | Data visualization |
| SWR | Data fetching and caching |
| React Router DOM 7 | Client-side routing |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express 5 | Backend framework |
| MongoDB | Database |
| Mongoose | Database object modeling |
| Google Gemini AI | AI-powered resume analysis |
| Multer | File uploads |
| pdf-parse | PDF text extraction |

### Development Tools

- Git & GitHub
- VS Code
- Postman
- npm

## 📁 Project Structure

```text
ai-resume-analyzer/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── server.js
│   └── package.json
│
├── screenshots/
├── README.md
└── .gitignore
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js (v18 or higher)
- npm (v9 or higher)
- Git
- Google Gemini API Key

### Step 1: Clone the Repository

```bash
git clone https://github.com/1tsadityaraj/ai-resume-analyzer.git

cd ai-resume-analyzer
```

### Step 2: Setup Backend

Navigate to the server directory:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the `server` directory.

**Windows PowerShell:**

```powershell
Set-Content -Path .env -Value "PORT=5001`nGEMINI_API_KEY=your_google_gemini_api_key_here"
```

Add your actual Gemini API key to the file.

Get your API key here:

[Google AI Studio – Gemini API Key](https://aistudio.google.com/apikey)

### Step 4: Start Backend Server

```bash
npm run dev
```

Backend URL:

```text
http://localhost:5001
```

The project uses an in-memory MongoDB setup for local development. You can optionally configure MongoDB Atlas using a connection string if supported by the backend configuration.

### Step 5: Setup Frontend

Open a new terminal and navigate to the client directory:

```bash
cd client
```

Install frontend dependencies:

```bash
npm install
```

Optionally create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5001
```

### Step 6: Start Frontend

```bash
npm run dev
```

Open your browser:

```text
http://localhost:5173
```

Your AI Resume Analyzer application should now be running locally.

## 🔐 Environment Variables

### Backend (`server/.env`)

```env
PORT=5001
GEMINI_API_KEY=your_google_gemini_api_key
MONGO_URI=your_mongodb_connection_string
```

`MONGO_URI` is optional when using the automatic in-memory database.

### Frontend (`client/.env`)

```env
VITE_API_URL=http://localhost:5001
```

**Security Note:** Never expose your Gemini API key in frontend code or upload `.env` files to GitHub.

## 🔌 API Documentation

### Base URLs

**Local Backend:**

```text
http://localhost:5001
```

**Production Backend:**

```text
https://ai-resume-analyzer-22f8.onrender.com
```

### Available API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/resume/analyze` | Upload and analyze a resume |
| GET | `/api/candidates` | Retrieve candidate records |
| GET | `/api/job-finder` | Get job recommendations |
| GET | `/api/analytics` | Retrieve dashboard analytics |
| GET | `/api/jobs` | Retrieve job listings |
| POST | `/api/jobs` | Create a job posting |

### Resume Analysis API

**Endpoint:**

```text
POST /api/resume/analyze
```

**Request Type:** `multipart/form-data`

**Parameters:**

- `resume` – Candidate resume in PDF format.
- `jobDescription` – Job description text.

**Purpose:**

Uploads the resume, extracts its text, sends the relevant information to Gemini AI, and returns a structured resume analysis.

## 🌍 Platform Deployment

The application is deployed using Render and Vercel.

### Backend Deployment – Render

- Hosting: Render
- Service Type: Web Service
- Runtime: Node.js
- Production API:

https://ai-resume-analyzer-22f8.onrender.com/

### Frontend Deployment – Vercel

- Hosting: Vercel
- Framework: React + Vite
- Deployment: GitHub integration
- Live Application:

https://client-blue-xi.vercel.app

**Note:** The Render free tier may experience cold starts after inactivity.

## 🔮 Future Improvements

Some possible improvements for future versions include:

- User authentication and role-based access.
- More detailed ATS scoring and evaluation.
- Support for additional resume formats.
- Advanced candidate filtering.
- Email notifications for recruitment updates.
- Recruitment workflow automation.
- More detailed analytics and reporting.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 📄 License

Please refer to the repository's license information for usage and distribution terms.

## 🤝 Let's Connect

AI Resume Analyzer demonstrates the integration of modern frontend technologies, REST APIs, backend architecture, PDF processing, and Google Gemini AI.

Explore the live application:

**Live Demo:** https://client-blue-xi.vercel.app

**GitHub Repository:** https://github.com/1tsadityaraj/ai-resume-analyzer

If you find this project useful, consider giving it a ⭐ on GitHub!
