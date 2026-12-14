# 🚀 Resume Insight – AI-Driven Smart Hiring & Career Assistance Platform

Resume Insight is an AI-powered platform designed to transform the hiring and career preparation process. It integrates intelligent automation, resume analysis, and personalized guidance to serve three distinct audiences: **HR professionals**, **placement trainers**, and **job seekers**.

<img width="1915" height="917" alt="Resume Insight Dashboard" src="https://github.com/user-attachments/assets/d0038f2a-8cb2-4029-808e-f0958b7d1cd1" />

<img width="1061" height="1081" alt="Resume Insight Analysis View" src="https://github.com/user-attachments/assets/694f7ecc-0922-4b74-bcb8-e423d685722c" />

---

## 🔖 Project Overview

Recruitment and career development often involve repetitive, error-prone processes: HR teams struggle with large volumes of resumes, trainers find it challenging to evaluate students systematically, and job seekers are unsure how to optimize their resumes for modern hiring systems.

Resume Insight addresses these challenges through data-driven evaluation, automated analysis, and actionable recommendations across three specialized modules.

---

## 📁 Project Structure

```text
RESU_AI/
├── backend1/             # Python backend
│   ├── app/              # Backend application code
│   ├── requirements.txt  # Python dependencies
│   └── run.py            # Backend entry point
├── frontend-react/       # React frontend
├── docker-compose.yml    # Multi-container setup (Frontend, Backend, MongoDB)
├── package.json          # Root Node.js project configuration
└── README.md             # Project documentation
```

---

## ✅ Prerequisites

- **Docker & Docker Compose** (recommended for containerized setup)
- **Node.js** (v14 or later) & **npm** or **yarn** (for local frontend setup)
- **Python** (3.7 or later) & **pip** (for local backend setup)
- **MongoDB** (if running locally without Docker)

---

## 🚀 Getting Started

### Option 1: Run with Docker

From the project root, start all services:

```bash
docker compose up --build
```

This starts:
- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://localhost:8000`
- **MongoDB:** `localhost:27017`

To stop the containers:

```bash
docker compose down
```

To stop the containers and remove the persisted MongoDB data volume:

```bash
docker compose down -v
```

### Option 2: Run Locally (Manual)

#### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend1
   ```
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate  # On Windows
   ```
3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment variables in a `.env` file if required.
5. Start the backend server:
   ```bash
   python run.py
   ```

#### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend-react
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```
3. Start the development server:
   ```bash
   npm start
   # or
   yarn start
   ```

---

## 📜 Available Frontend Scripts

From the `frontend-react/` directory, you can run:

- `npm start` / `yarn start` – Starts the development server
- `npm test` / `yarn test` – Launches the test runner
- `npm run build` / `yarn build` – Builds the app for production

---

## 📦 Dependencies

- **Backend:** Python 3.7+ (see `backend1/requirements.txt`)
- **Frontend:** React (see `frontend-react/package.json`)

---

## ✨ Project Features

### 🔹 Admin Module (HR Professionals)

Designed for recruiters and HR teams to streamline candidate screening with structured, data-driven insights.

**Key Features:**
- **ATS Score Analysis:** Measures how well a resume aligns with applicant tracking systems to identify candidates likely to pass automated screening.
- **Education & Percentage Extraction:** Automatically detects academic qualifications across varying resume formats.
- **Certificate Validation:** Confirms the authenticity and relevance of listed certifications.
- **Competitive Programming & LeetCode Activity:** Evaluates coding skills, problem-solving ability, and technical competency.
- **Skill-to-Role Matching:** Suggests suitable job roles based on candidate skills and experience.
- **Guidance & Recommendations:** Provides personalized recommendations to help candidates improve their profiles.

> **Impact:** Reduces manual HR workload, improves shortlisting accuracy, and accelerates hiring with structured insights.

### 🔹 Trainer Module (Placement Trainers & Coordinators)

A student evaluation and guidance tool for monitoring performance, identifying skill gaps, and preparing students for placements.

**Key Features:**
- **Filtering & Shortlisting:** Quickly identify students suited for specific companies or roles based on resumes and skill profiles.
- **Structured Insights:** Detailed analysis of student strengths, weaknesses, and improvement areas.
- **Resume Improvement Guidance:** Actionable suggestions to help students build professional, ATS-compliant resumes.

> **Impact:** Helps trainers systematically prepare students for campus placements and bridge the gap between academics and industry expectations.

### 🔹 User Module (Job Seekers)

Empowers individuals to build impactful resumes with instant AI-driven feedback.

**Key Features:**
- **Resume Builder:** Create structured, professional resumes quickly and efficiently.
- **Smart Suggestions:** Guidance on improving format, structure, and skills presentation.
- **Instant Resume Evaluation:** Real-time feedback aligned with modern hiring standards and industry best practices.

> **Impact:** Increases candidate confidence, improves recruiter visibility, and boosts employability.

---

## 🌟 Additional Highlights

- **Automation & Intelligence:** Uses AI algorithms to analyze resumes and deliver actionable insights.
- **Comprehensive Evaluation:** Combines academic records, certifications, coding activity, and skill sets into a holistic candidate profile.
- **User-Friendly Design:** Intuitive interface tailored for HR professionals, trainers, and job seekers.
- **Scalable Solution:** Suitable for both corporate hiring teams and educational institutions of any size.

---

## 💡 Why Resume Insight Matters

- **For Recruiters:** Reduces repetitive manual evaluation, improves shortlisting accuracy, and speeds up hiring.
- **For Trainers:** Provides structured evaluation tools, highlights skill gaps, and supports personalized student guidance.
- **For Job Seekers:** Enables creation of ATS-compliant, professional resumes to improve employability and confidence.

Resume Insight acts as a career companion bridging candidates, educators, and recruiters with informed, data-driven decisions.

---

## 🔮 Future Enhancements

- Integration of LinkedIn and GitHub data for automatic profile enrichment.
- Interactive dashboards for HR and trainers to visualize candidate and student performance trends.
- Resume ranking and comparison for large applicant pools.
- Personalized career growth suggestions based on industry trends and AI predictions.

---

## 👤 Author

This project was conceptualized, designed, and developed by **Yuvashri**.
