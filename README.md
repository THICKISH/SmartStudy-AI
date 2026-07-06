# Smart Study – AI-Powered Personalized Learning Assistant

Smart Study is a MERN-stack app that helps users master any subject through adaptive lessons, quizzes, progress tracking, and an AI-style chat assistant.

## Features

- **User profiling**: Goals, knowledge level (beginner/intermediate/advanced), learning style (visual, auditory, kinesthetic, reading), subjects, personality
- **Adaptive learning**: Bite-sized lessons with objectives, explanations, examples, and summaries; difficulty aligned to level
- **Interactive quizzes**: Multiple-choice quizzes after each lesson with instant feedback and explanations
- **Progress tracking**: Dashboard with points, streaks, completed lessons, quiz pass rate, and badges
- **Gamification**: Points, streaks, badges (e.g. Quiz Master)
- **Tasks**: Add and complete daily/study/goal/challenge tasks; earn XP on completion
- **Student verification**: Photo upload + voice recording; verification status (approved/pending)
- **More subjects & lessons**: Python, JavaScript, Math, History, Science with topics and quizzes
- **Motivating pictures**: Hero images on Home, Dashboard, Tasks, Verification, Chat, and Quiz results
- **Plan design / sketching**: Study plan designer with sketch notes; **AI suggest plan** based on profile and subjects
- **Yoga / Take a break**: Separate bar (page) with yoga images and stretch/breathing tips when students get tired
- **AI Chat (expanded)**: Good habits, how I learn, assign/create plan, I'm tired, yoga break, motivation, study tips, stressed; quick chips for common questions
- **Session-based flow**: Short sessions (~15 min) with optional session length preference

## Tech Stack

- **Backend**: Node.js, Express, MongoDB (Mongoose)
- **Frontend**: React 18, React Router 6, Vite
- **Data**: Users, profiles, lessons, quizzes, progress, sessions

## Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)

## Setup

### 1. Backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (or set environment variables):

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/smart-study
CLIENT_URL=http://localhost:3000
```

Start the API:

```bash
npm run dev
```

The API runs at `http://localhost:5000`. On first run, Python lessons and quizzes are seeded; then JavaScript, Math, History, and Science are seeded if missing.

### 2. Frontend

```bash
cd client
npm install
npm run dev
```

The app runs at `http://localhost:3000`. Vite proxies `/api` to the backend.

### 3. MongoDB

Ensure MongoDB is running locally, or set `MONGODB_URI` to your Atlas connection string.

## Usage

1. **Home**: Enter name (optional) and email (optional), click **Start Learning**.
2. **Onboarding**: Set goals, knowledge level, learning style, personality, subjects, and session length.
3. **Dashboard**: View points, streak, lessons done, quiz pass rate; open subjects or chat.
4. **Subjects**: Choose a subject (e.g. Python) and pick a lesson.
5. **Lesson**: Read objective, explanation, examples, summary; then **Take quiz**.
6. **Quiz**: Answer multiple-choice questions, submit; see score and explanations; earn points and streak.
7. **Chat**: Type “Teach me Python”, “Dashboard”, or “Help” for guided next steps.

## API Overview

- `POST /api/users` – Get or create user (body: `name`, `email`)
- `GET /api/users/:userId` – Get user
- `PUT /api/users/:userId/profile` – Update profile
- `GET /api/users/:userId/dashboard` – Dashboard data
- `POST /api/users/:userId/streak` – Update streak
- `POST /api/users/:userId/points` – Add points/badge
- `GET /api/subjects` – List subjects
- `GET /api/subjects/:subject/lessons?userId=` – Lessons with progress
- `GET /api/lessons/:lessonId` – Lesson detail
- `GET /api/lessons/:lessonId/quiz` – Quiz (no answers)
- `POST /api/lessons/:lessonId/quiz/submit` – Submit quiz (body: `userId`, `answers`, `timeSpentSeconds`)
- `POST /api/sessions` – Start session
- `PUT /api/sessions/:sessionId` – End session
- `POST /api/users/:userId/tasks` – Create task
- `GET /api/users/:userId/tasks` – List tasks
- `PUT /api/tasks/:taskId` – Update/complete task
- `DELETE /api/tasks/:taskId` – Delete task
- `POST /api/users/:userId/verification` – Submit photo + voice (base64)
- `GET /api/users/:userId/verification` – Get verification status
- `GET /api/users/:userId/plan` – Get study plan
- `PUT /api/users/:userId/plan` – Save plan (title, items, sketchNotes)
- `POST /api/users/:userId/plan/suggest` – AI-suggest plan based on profile

## Data Privacy

- User data is stored in your MongoDB; no data is sent to third parties by default.
- Profile and progress are used only for personalization inside the app.
- For production: add auth (e.g. JWT), HTTPS, and a privacy policy.

## What Would You Like to Do Next?

- **Continue**: Pick the next lesson from the subject page.
- **Revise**: Reopen a lesson and retake the quiz.
- **New topic**: Use Chat (“Teach me Python”) or add more subjects/lessons in the backend.

Enjoy learning with Smart Study.
