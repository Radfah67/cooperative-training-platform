# Cooperative Training Management Platform
# منصة إدارة التدريب التعاوني

**Graduation project – Najran University, Applied College, Computer Department (Project 45)**

![Cooperative Training Management Platform](docs/cover.png)

📄 [Final report (PDF)](docs/Final-Report.pdf) · 🎤 [Discussion presentation (PDF)](docs/Discussion-Presentation.pdf) · 🎬 [Demo video](docs/Demo-Video.mp4)

A web platform that connects the **student**, the **academic supervisor** and the **training provider** in one place,
managed by an **administrator** — from the first training opportunity to the final grade:
opportunities → applications → nomination → acceptance → placement → attendance, reports, field visits and
evaluation forms → final grade → impact indicators.

<div dir="rtl">

منصة ويب تربط **الطالب** و**المشرف الأكاديمي** و**جهة التدريب** في مكان واحد، ويديرها **مسؤول النظام**،
من نشر فرص التدريب حتى الدرجة النهائية ومؤشرات الأثر.

</div>

## My role — Radfah Al-Saiari

I was the **backend developer and repository maintainer** of this project:

- Designed the PostgreSQL database with Prisma (20 models) and built the REST API with Node.js and Express:
  authentication with JWT, role-based access, file uploads, notifications, audit log and impact indicators.
- Wrote the **223 automated checks** in four test suites and the OpenAPI documentation.
- Merged the team's five React portals into this single repository, keeping the history of each part.

## Main features

| Feature | Portals |
|---|---|
| Sign-up with administrator approval for supervisors and training providers | main, admin |
| Training opportunities with seats and deadlines; a full opportunity closes by itself and a cancelled training frees its seat | provider, student |
| Applications → nomination by the student's own supervisor (by GPA) → acceptance by the provider → training approval by the administrator | all |
| Accepting a student closes the student's other open applications (one placement, no blocked seats) | provider, student |
| Daily check-in / check-out **only within the training site's range on the map (geofencing)**, attendance corrections, absence warnings | student, provider, supervisor |
| Weekly and final reports with files, review and resubmission | student, supervisor, provider |
| Training tasks and activities documented with photos | provider, student, supervisor |
| Field visits booked by the supervisor and answered by the provider | supervisor, provider |
| University forms with signatures, and a training letter from the college to the provider | provider, supervisor, student |
| Final grade (out of 100), post-training employment, and a read-only archive once training is completed | supervisor, student |
| Arabic notifications, messaging with attachments, audit log | all |
| Impact indicators: opportunities, completion rate, provider satisfaction, employment rate | admin, supervisor |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React + Tailwind CSS — five portals (main, student, provider, supervisor, admin) |
| Backend | Node.js + Express.js REST API, JWT authentication, Zod validation, OpenAPI docs |
| Database | PostgreSQL with Prisma ORM |
| Tooling | Docker (database), automated API test suites |

```
cooperative-training-platform/
├── backend/        Node.js + Express + Prisma + PostgreSQL (REST API)
├── portals/
│   ├── main/       Home page, login and sign-up for every role
│   ├── student/    Student portal
│   ├── provider/   Training-provider portal
│   ├── supervisor/ Academic-supervisor portal
│   └── admin/      Administrator portal
└── docs/           Final report, presentation and demo video
```

## Automated tests

**223 automated checks** in four suites cover login and permissions, the full training lifecycle,
the provider portal and impact indicators, and training tasks.

<details>
<summary><b>Run it locally</b> (click to expand)</summary>

**Requirements:** Node.js 20 or newer, and Docker Desktop (or a local PostgreSQL 16).

```bash
# 1) backend
cd backend
npm install
cp .env.example .env          # set JWT_SECRET
docker compose up -d          # starts PostgreSQL
npx prisma migrate dev        # creates the tables
npm run db:seed               # development accounts
npm run dev                   # http://localhost:4000  (API docs: /docs)
npm run db:demo               # optional: demo data for every portal

# 2) each portal, in its own terminal (first time: npm install, and cp .env.example .env)
cd portals/main        && npm install && npm run dev   # http://localhost:5174  ← open this one
cd portals/student     && npm install && npm run dev
cd portals/provider    && npm install && npm run dev
cd portals/supervisor  && npm install && npm run dev
cd portals/admin       && npm install && npm run dev
```

Development accounts created by `npm run db:seed` (local only, password `Coop@1448`):
`admin@coop.test`, `student@coop.test`, `academic@coop.test`, `company@coop.test`.

Run the tests with the backend running:

```bash
cd backend
npm run test:smoke && npm run test:flow && npm run test:provider && npm run test:tasks
```

On Windows use `copy` instead of `cp`. In `backend/.env`, `CORS_ORIGIN` must list the five portal addresses
(ports 5173–5177).

</details>

## Team

Developed by the Project 45 team, supervised by **Dr. Enshirah Alharthi**:
Radfah Hassan Alsaiari, Ghada Mabkhoot Alkurbi, Joud Ahmed Ali Al.Barqi, Nada Mabrouk Al-Saiari,
Sabrh Mabark Albriki, Shahad Mnsi Alkurbi, Shaima Taya Nahaat and Ehsan Salem Almenhali.

The history of each part is kept in this repository (original repositories: backend – Radfah67,
main portal and student-portal design – Ghadah000 / shaima-08, provider portal – Shahad1-445,
supervisor-portal design – ssrrs0283-dev).

## License

© All rights reserved. This work is shared for viewing only — it may not be copied, modified or reused without written permission. See [LICENSE](LICENSE).
