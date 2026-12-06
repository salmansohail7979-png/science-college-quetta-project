# 🎓 Science College Quetta

A full-stack college website with Student and Teacher portals, built with **Node.js, Express and MongoDB** and deployed on **Vercel**.

🌐 **Live Demo:** https://science-college-quetta-nine.vercel.app/

---

## 📋 Submission Details

| | |
|---|---|
| **Student Name** | Salman Sohail |
| **Roll No** | 2652 |
| **Department** | BSCS |
| **Semester** | 6th |
| **Course** | Web Engineering |
| **Submitted to** | Sir Vikash Kumar |

---

## 🔑 Demo Accounts

The empty database fills itself with demo data on the first visit, so you can log in straight away.

| Role | Email | Password |
|---|---|---|
| Student | `salman@scq.edu.pk` | `student123` |
| Teacher | `zain@scq.edu.pk` | `teacher123` |

> The first request after a quiet period may take a few seconds while the serverless function warms up.

---

## ✨ Features

- **Public website:** animated hero, live notice ticker, live stats, departments, faculty, contact form saved to MongoDB, light/dark theme
- **Authentication:** student/teacher login and register, JWT sessions, bcrypt password hashing, teacher access code
- **Student portal:** dashboard with charts, enroll/drop courses, submit assignments, attendance, results with CGPA, announcements, profile
- **Teacher portal:** dashboard with charts, manage courses, grade assignments, mark attendance, enter results, post announcements, read inquiries
- **Backend:** REST API with 40 endpoints, role-based access, 7 MongoDB collections, automatic demo-data seeding

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js 22, Express 4 |
| Database | MongoDB / MongoDB Atlas, Mongoose 8 |
| Auth | JWT, bcryptjs |
| Tools | Postman, MongoDB Compass |
| Hosting | Vercel |

---

## 📁 Project Structure

```
science-college-quetta/
├── api/index.js        # Vercel serverless entry
├── server/             # Express app, config, middleware, models, routes, seed
├── public/             # Website: index, login, student, teacher, 404
├── postman/            # Postman collection + environments
├── local-server.js     # Runs website + API locally
├── vercel.json         # Vercel settings
└── .env.example        # Copy to .env
```

---

## 🚀 Run Locally

**Requirements:** Node.js 18+ and MongoDB (local or Atlas).

```bash
git clone https://github.com/<your-username>/science-college-quetta.git
cd science-college-quetta
npm install
cp .env.example .env     # Windows: copy .env.example .env
npm run seed             # optional demo data
npm run dev
```

Open **http://localhost:5000**

| Command | Purpose |
|---|---|
| `npm start` | Start the server |
| `npm run dev` | Start with auto-reload |
| `npm run seed` | Reset demo data |
| `npm run deploy` | Deploy to Vercel |

### Environment variables

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Long random text for signing tokens |
| `JWT_EXPIRES_IN` | Token lifetime, e.g. `7d` |
| `TEACHER_SIGNUP_CODE` | Code teachers enter to register |
| `PORT` | Local port (default `5000`) |
| `AUTO_SEED` | Fill an empty database with demo data |

> ⚠️ Never commit your `.env` file. It is already in `.gitignore`.

---

## 🔌 API Reference

All routes are under `/api`.

| Method | Route | Access |
|---|---|---|
| GET | `/health` | Public |
| POST | `/auth/register`, `/auth/login` | Public |
| GET / PUT | `/auth/me`, `/auth/profile`, `/auth/password` | Logged in |
| GET | `/courses`, `/courses/mine` | Logged in |
| POST / PUT / DELETE | `/courses`, `/courses/:id` | Teacher |
| GET | `/courses/:id/students` | Teacher |
| POST | `/courses/:id/enroll`, `/courses/:id/unenroll` | Student |
| GET / POST | `/assignments` | Student / Teacher |
| GET / DELETE | `/assignments/:id` | Teacher |
| POST | `/assignments/:id/submit` | Student |
| PUT | `/assignments/:id/grade/:studentId` | Teacher |
| POST | `/attendance` | Teacher |
| GET | `/attendance/course/:id`, `/attendance/me` | Teacher, Student |
| POST | `/results` | Teacher |
| GET | `/results/course/:id`, `/results/me` | Teacher, Student |
| GET | `/announcements/public` | Public |
| GET / POST / DELETE | `/announcements`, `/announcements/:id` | Logged in / Teacher |
| POST | `/contact` | Public |
| GET / PATCH | `/contact`, `/contact/:id/read` | Teacher |
| GET | `/dashboard/public`, `/dashboard/student`, `/dashboard/teacher` | Public, Student, Teacher |

**Grading:** Sessional 20 + Mid 30 + Final 50 = 100 → A (85+), A- (80), B+ (75), B (70), B- (65), C+ (61), C (58), C- (55), D (50), F.

---

## ☁️ Deploy to Vercel

1. Create a free **MongoDB Atlas** cluster, add a database user, and allow access from anywhere (`0.0.0.0/0`) under Network Access.
2. Copy the connection string and add the database name:
   `mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/science_college_quetta?retryWrites=true&w=majority`
3. Deploy:

```bash
npx vercel login
npx vercel
npx vercel env add MONGODB_URI production
npx vercel env add JWT_SECRET production
npx vercel env add TEACHER_SIGNUP_CODE production
npm run deploy
```

4. Check `/api/health` on your Vercel URL. It should return `"success": true`.

---

## 🙌 Credits

Designed and developed by **Salman Sohail** and **Zain**.

Made in Quetta ❤️
