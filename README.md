<div align="center">

# Hi, I'm Farhan 👋

**Full Stack Web Developer** · Next.js · Laravel · TypeScript

I enjoy building web applications that are actually used — from clean REST APIs to responsive UIs.
Available for full-time positions and freelance projects.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://farhans.my.id/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohd-farhan-s)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohdfarhansyafaat@gmail.com)

📍 Pekanbaru, Indonesia &nbsp;·&nbsp; 💼 Open to work & freelance

</div>

---

## 🛠️ Tech Stack

**Backend**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Laravel Sanctum](https://img.shields.io/badge/Sanctum-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth.js-000000?style=flat-square&logo=auth0&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

**Infra, Testing & Services**

![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Upstash Redis](https://img.shields.io/badge/Upstash_Redis-00E9A3?style=flat-square&logo=redis&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

---

## 🚀 Featured Projects

### 📰 NewsPortal — Editorial CMS & News Platform
> A production Indonesian-language news portal with a full draft-review-publish editorial workflow

- **Stack:** Next.js 15 (App Router, Turbopack) · TypeScript · PostgreSQL + Prisma 7 · NextAuth v5 · TanStack Query v5 · Tailwind CSS v4 + Shadcn/ui · deployed on Vercel
- Four-role editorial workflow (User · Journalist · Editor · Admin) with `DRAFT → REVIEW → SCHEDULED/PUBLISHED/REJECTED` states and race-condition protection
- 256 automated E2E tests (Playwright) covering auth, RBAC, accessibility (WCAG 2.1 AA), and security — all passing
- Lighthouse SEO 100/100 with JSON-LD structured data, dynamic sitemap, and `llms.txt`
- Rate limiting via Upstash Redis, two-layer HTML sanitization, Cloudinary image uploads, and session re-validation on every request

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/MohdFarhanS/newsportal)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=flat-square&logo=vercel)](https://newsportal.my.id)
[![E2E Test Report](https://img.shields.io/badge/E2E_Test_Report-2EAD33?style=flat-square&logo=playwright&logoColor=white)](https://mohdfarhans.github.io/newsportal/)

---

### 🔎 CareerFlow — Job Application Tracker
> A full-stack web app for tracking job applications from applied to offered

- **Backend:** Laravel 12 · Sanctum · REST API · PHPUnit · deployed on Railway
- **Frontend:** React 19 · React Hook Form · Zod · Recharts · Tailwind CSS v4 · deployed on Vercel
- Features: stats dashboard, application status pie chart, monthly bar chart, interview & document management
- Architecture: Controller → Service → Model, cookie-based SPA auth, rate limiting, security headers

[![Backend Repo](https://img.shields.io/badge/Backend_Repo-181717?style=flat-square&logo=github)](https://github.com/MohdFarhanS/careerflow-backend)
[![Frontend Repo](https://img.shields.io/badge/Frontend_Repo-181717?style=flat-square&logo=github)](https://github.com/MohdFarhanS/careerflow-frontend)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=flat-square&logo=vercel)](https://www.careerflow.web.id)

---

### 📊 Dashboard SPPG — Nutrition & Production Cost Monitoring
> A web-based monitoring system for Indonesia's Free Nutritious Meal (MBG) program

- **Stack:** Laravel 12 · Blade · Bootstrap 5 · Chart.js · MySQL · DomPDF · FastExcel
- Features: real-time menu nutrition simulation (12 target groups), cost vs budget monitoring, budget alerts, Excel & PDF export
- Role-based access: Superadmin · Head of SPPG · Nutritionist · Accountant
- Database: 845+ Indonesian Food Composition Table (TKPI) entries, time-based pricing, finalization snapshots

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/MohdFarhanS/dashboard_sppg)

---

## 📈 GitHub Stats

<div align="center">

[![GitHub Stats](https://github-stats-extended.vercel.app/api?username=MohdFarhanS&show_icons=true&hide_border=true&include_all_commits=true&disable_animations=true&bg_color=110F17&title_color=FF7A5C&icon_color=FF7A5C&text_color=C9D1D9&ring_color=FF7A5C)](https://github.com/stats-organization/github-stats-extended)
&nbsp;
[![Top Languages](https://github-stats-extended.vercel.app/api/top-langs/?username=MohdFarhanS&layout=compact&hide_border=true&langs_count=8&bg_color=110F17&title_color=FF7A5C&text_color=C9D1D9)](https://github.com/stats-organization/github-stats-extended)

</div>

---

## 💬 Let's Connect

Looking for a developer for your web project, or have an open position? Reach out:

- 🌐 Portfolio: [farhans.my.id](https://farhans.my.id/)
- 💼 LinkedIn: [linkedin.com/in/mohd-farhan-s](https://www.linkedin.com/in/mohd-farhan-s)
- 📧 Email: `mohdfarhansyafaat@gmail.com`

---

<div align="center">
<sub>Open to full-time · Part-time · Freelance · Remote</sub>
</div>