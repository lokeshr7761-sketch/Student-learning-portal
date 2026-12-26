# Student Learning & Skill Development Portal

A complete, beginner-friendly, working educational prototype built with **HTML5, CSS3, Vanilla JavaScript and browser LocalStorage**. No frameworks, no paid APIs, no API keys.

Students can register, login, browse/search/filter courses, enroll (duplicates prevented), open/download study materials, take timed MCQ examinations, see instant scores with correct/incorrect answer review, view results and track progress. Teachers manage courses, materials and MCQ questions and view enrollments. Admins view platform statistics, manage users/courses, view results/activity and reset demo data (with double confirmation).

## Demo login accounts (demonstration only)

| Role | Email | Password |
|---|---|---|
| Student | student@demo.com | student123 |
| Teacher | teacher@demo.com | teacher123 |
| Admin | admin@demo.com | admin123 |

Extra seeded accounts: teacher2@demo.com / teacher123, priya@demo.com / student123.

Sample data: 6 courses (HTML and CSS, JavaScript, Python Programming, Java Programming, Computer Networks, Database Management Systems), 3 study materials per course (18 total), 5 MCQ questions per course quiz (30 total), sample enrollments and results.

## How to run locally

### Option A — simplest
Double-click `index.html`. Everything works from the file system because data is in LocalStorage.

### Option B — VS Code (recommended for development)
1. Install VS Code: https://code.visualstudio.com/
2. Open VS Code → File → Open Folder → select `student-learning-portal`.
3. Install the **Live Server** extension (optional but helpful).
4. Right-click `index.html` → **Open with Live Server**. The site opens at `http://127.0.0.1:5500`.
5. Edit any file and save; Live Server reloads the page.

Note: LocalStorage is separate per origin. Data saved via `file://` is different from data saved via Live Server — that is normal browser behaviour.

## Project structure

```
student-learning-portal/
├── index.html            Home page + demo accounts
├── login.html            Login (with demo fill buttons)
├── register.html         Student registration with validation
├── dashboard.html        Student dashboard + statistics
├── courses.html          Course list, search, filter, enroll
├── course-details.html   One course: materials, enroll, exam link
├── materials.html        Study materials: open / download
├── examination.html      Timed MCQ exam, palette, scoring, review
├── results.html          Examination results
├── progress.html         Learning progress tracking
├── teacher.html          Teacher dashboard + CRUD
├── admin.html            Admin dashboard + management + reset
├── profile.html          View/edit profile, change password
├── css/style.css         Blue/white/grey responsive theme
├── js/storage.js         LocalStorage layer + seed demo data
├── js/app.js             Shared helpers, sidebar, auth guard, toast
├── js/auth.js            Register / login logic
├── js/courses.js         Course list, enroll, details
├── js/materials.js       Materials open/download
├── js/examination.js     Exam timer, navigation, scoring
├── js/progress.js        Dashboard, results, progress, profile
├── js/teacher.js         Teacher CRUD + enrollments view
└── js/admin.js           Admin management + reset demo data
```

## How it works (beginner explanation)

- `storage.js` creates demo data on first visit and saves the whole database as JSON in LocalStorage under `slp_db_v1`. The login session is saved under `slp_session_v1`, so refresh keeps you logged in.
- Every page loads `storage.js` + `app.js` + one page script. `app.js` draws the sidebar and checks the user's role before showing protected pages.
- Forms validate in JavaScript and show clear error messages. Every create/edit/delete updates the saved JSON immediately, so data survives refresh.
- The exam gives 1 minute per question, auto-submits at zero, calculates marks, saves the result and shows a correct/incorrect review.
- Study materials open in a modal and download as a real `.txt` file generated in the browser (works offline). Teachers can instead add a real PDF/resource link.

## ⚠ Security limitation — read this

LocalStorage authentication is **not production-grade security**. Passwords are stored in plain text in the browser and anyone with access to the browser can read or edit the data. This is acceptable only as a college/hackathon prototype on one computer. A real multi-user deployment requires a secure backend and database (see below).

## Testing checklist

1. Register a new student → lands on dashboard.
2. Logout → login with the new account → refresh page → still logged in.
3. Browse courses → search "python" → filter by category.
4. Enroll in a course → enroll again → duplicate is prevented.
5. Open a study material → Download → a .txt file downloads.
6. Start examination → answer questions → use Previous/Next and question numbers → Submit → verify score and review.
7. Check Results and Progress pages update.
8. Logout → login as teacher → add a course → edit it → add material + MCQ → check enrollments table.
9. Logout → login as admin → check totals, users, courses, results, activity.
10. Admin → Reset Demo Data → confirm twice → demo data restored.
11. Resize browser to mobile width → sidebar becomes top navigation, cards stack.

## Common errors and solutions

- **Old data / changes not visible:** you may be on a different origin (`file://` vs Live Server). Use one consistently, or reset demo data as admin.
- **Login fails:** use the demo fill buttons on the login page, or register a new student. Passwords are case-sensitive.
- **Blank page:** open browser DevTools (F12) → Console. Usually a file was renamed; keep the folder structure unchanged.
- **Material link does not open:** teacher-entered links must start with `https://`.
- **Data disappeared:** clearing browser site data deletes LocalStorage. Export/backup is a future backend feature.

## Future backend & database integration

1. **Backend:** Node.js + Express (beginner-friendly, same language) or Python Flask/FastAPI.
2. **Database:** SQLite for a small deployment, then PostgreSQL/MySQL for many users. Tables: `users`, `courses`, `materials`, `questions`, `enrollments`, `results`.
3. **Auth:** hash passwords with bcrypt, use server sessions or JWT, validate every request on the server, enforce roles server-side.
4. **API:** replace `getDB()/saveDB()` calls with `fetch()` calls to REST endpoints such as `GET /api/courses`, `POST /api/enrollments`, `POST /api/exams/submit` (score calculated on the server).
5. **Files:** store PDFs in object storage (e.g. S3) and save only URLs in the database.
6. **Deployment:** frontend on any static host; backend + database on a small cloud server, always over HTTPS.

Because the UI already separates data access into `storage.js`, migrating to API calls mainly means rewriting that one file plus the auth flow.
