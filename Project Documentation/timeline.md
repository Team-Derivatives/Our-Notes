Here is the complete **10-Day Jira Sprint Plan & Timeline** tailored for your **`Team_Derivatives_Scholarly`** Jira workspace (`TASK` project), structured for **6 team members** from **Dec 15, 2026 to Dec 24, 2026**.

---

## 1. Team Role Allocation (6 Members)

Assign each of your 6 team members a clear ownership lane so frontend, backend, AI, and QA run in parallel without merge conflicts:

| Member ID | Primary Role | Core Ownership Areas |
| --- | --- | --- |
| **Member 1 (Tech Lead / Backend)** | Backend & DevOps Lead | Monorepo setup, NeonDB + Prisma schema, BetterAuth + RBAC, GitHub Actions CI/CD, Vercel/Render deploy |
| **Member 2 (Backend & Commerce)** | Backend & Real-Time Engineer | Courses/Modules/Lessons CRUD, Enrollments, Payment Gateway (Stripe/SSLCommerz), Socket.io & BullMQ |
| **Member 3 (AI & Assessments)** | AI & Assessment Engineer | Multi-LLM Orchestrator (Gemini 2.5 Flash + OpenRouter), AI Quiz Gen, AI Rubric Grading, Gap Detector, AI Tutor |
| **Member 4 (Frontend Lead / UI)** | Frontend Architect & Student UX | Next.js setup, "Academic Teal" Tailwind/ShadCN tokens, Course Catalog, Lesson Player, Student Dashboard |
| **Member 5 (Frontend / Instructor)** | Instructor & Assessment UI | Course/Curriculum Builder (Drag & Drop), Quiz/Assignment UI, Grading Queue UI, Attendance Matrix |
| **Member 6 (Full-Stack & QA)** | Analytics, Certs & QA Lead | Recharts Dashboards, Verifiable Certificates + Public Verify page, Admin Panel, E2E Smoke & WCAG Audit |

---

## 2. Jira Epics Setup (For Your `Timeline` View)

First, create these **6 Epics** in your **Timeline** tab (`+ Create` on the left panel) with the exact start and due dates below so your roadmap bar chart populates cleanly:

| Epic Key / Name | Start Date | Due Date | Owner | Scope |
| --- | --- | --- | --- | --- |
| **EPIC-1: Foundation, Auth & DB** | Dec 15, 2026 | Dec 17, 2026 | Member 1 | Repo, CI/CD, Prisma schema, BetterAuth, Academic Teal UI shell |
| **EPIC-2: Core LMS & Curriculum** | Dec 15, 2026 | Dec 18, 2026 | Member 2 & 4 | Course builder, Cloudinary uploads, Enrollment, Video/Article player |
| **EPIC-3: Assessments & Grading** | Dec 17, 2026 | Dec 20, 2026 | Member 3 & 5 | Timed quizzes, file assignments, auto-grading & manual rubric queue |
| **EPIC-4: Multi-LLM AI Engine** | Dec 18, 2026 | Dec 21, 2026 | Member 3 & 4 | AI quiz gen, lesson summaries, gap detection, streaming AI tutor |
| **EPIC-5: Commerce, Live & Certs** | Dec 20, 2026 | Dec 23, 2026 | Member 2 & 6 | Sandbox payments, attendance, Socket.io alerts, HMAC certificates, Recharts |
| **EPIC-6: QA, Security & Launch** | Dec 23, 2026 | Dec 24, 2026 | Member 1 & 6 | E2E tests, WCAG 2.1 AA contrast check, rate-limiting, production release |

---

## 3. 10-Day Sprint Breakdown (`Backlog` View)

In Jira **Backlog**, rename your existing **`TASK Sprint 1`** and click **Create sprint** three more times to organize the 10 days into **4 high-velocity sprints** (2–3 days each):

### `TASK Sprint 1` — MVP Foundation & Curriculum (Days 1–3: Dec 15 – Dec 17, 2026)

**Sprint Goal:** Complete database schema, authentication, UI theme tokens, and basic Course/Lesson creation & enrollment.

| Issue Type | Summary | Epic | Assignee | Story Points |
| --- | --- | --- | --- | --- |
| Task | Initialize Next.js + Express TypeScript monorepo, ESLint & GitHub Actions CI | EPIC-1 | Member 1 | 3 |
| Task | Configure NeonDB PostgreSQL, Redis & full 21-table Prisma schema migration | EPIC-1 | Member 1 | 5 |
| Story | Implement BetterAuth email/password login, HTTP-only cookies & RBAC middleware | EPIC-1 | Member 1 | 5 |
| Task | Setup TailwindCSS + ShadCN UI with "Academic Teal" Light/Dark mode tokens | EPIC-1 | Member 4 | 3 |
| Story | Build Courses, Modules & Lessons CRUD API + drag-and-drop reorder endpoint | EPIC-2 | Member 2 | 5 |
| Task | Implement signed Cloudinary upload API & frontend uploader component | EPIC-2 | Member 2 | 3 |
| Story | Build Instructor Course & Curriculum Builder UI (Course $\rightarrow$ Module $\rightarrow$ Lesson) | EPIC-2 | Member 5 | 5 |
| Story | Build Public Course Catalog, Course Details page & Free Enrollment flow | EPIC-2 | Member 4 | 5 |
| Story | Build Interactive Lesson Player (Video/Article) with progress bookmarking | EPIC-2 | Member 4 | 5 |

---

### `TASK Sprint 2` — Assessments, Grading & AI Core (Days 4–6: Dec 18 – Dec 20, 2026)

**Sprint Goal:** Ship quizzes, assignments, manual grading, and the Multi-LLM AI orchestrator with quiz generation and summaries.

| Issue Type | Summary | Epic | Assignee | Story Points |
| --- | --- | --- | --- | --- |
| Story | Build Quiz & Question CRUD API + timed Quiz Attempt & objective auto-grader | EPIC-3 | Member 3 | 5 |
| Story | Build Assignment CRUD, Student Submission API & Instructor Grading Queue API | EPIC-3 | Member 2 | 5 |
| Story | Build Student Timed Quiz Runner & Assignment Submission UI | EPIC-3 | Member 4 | 5 |
| Story | Build Instructor Quiz Builder & Rubric Grading Queue UI | EPIC-3 | Member 5 | 5 |
| Task | Build Multi-LLM Orchestrator (Gemini 2.5 Flash + Grok + Gemma + OpenRouter fallback) | EPIC-4 | Member 3 | 5 |
| Story | Implement AI Quiz Generation API from lesson content with human approval draft gate | EPIC-4 | Member 3 | 5 |
| Story | Implement Automated Lesson Summarization API with 24h Redis caching | EPIC-4 | Member 1 | 3 |
| Story | Integrate "Generate Quiz with AI" modal & Lesson Summary drawer in UI | EPIC-4 | Member 5 | 5 |

---

### `TASK Sprint 3` — AI Tutor, Payments, Attendance & Certificates (Days 7–9: Dec 21 – Dec 23, 2026)

**Sprint Goal:** Complete streaming AI tutor, gap detection, sandbox checkout, attendance tracking, Socket.io alerts, and certificates.

| Issue Type | Summary | Epic | Assignee | Story Points |
| --- | --- | --- | --- | --- |
| Story | Implement AI-Assisted Subjective Answer Evaluator API with rubric scoring | EPIC-4 | Member 3 | 5 |
| Story | Implement Learning Gap Detection & Personalized Recommendations engine | EPIC-4 | Member 3 | 5 |
| Story | Build Socket.io Real-Time Server (Redis adapter) + Course-Grounded Streaming AI Tutor | EPIC-4 | Member 2 | 8 |
| Story | Build Floating AI Tutor Chat Widget & Learning Gap alerts in Student UI | EPIC-4 | Member 4 | 5 |
| Story | Implement Payment Gateway Abstraction (Stripe / SSLCommerz sandbox) & idempotent webhooks | EPIC-5 | Member 2 | 5 |
| Story | Build Attendance Session & Bulk Roll-Call API + Instructor/Student Attendance UI | EPIC-5 | Member 5 | 5 |
| Story | Implement HMAC-Signed Verifiable Certificates API + Public `/verify/:code` page | EPIC-5 | Member 6 | 5 |
| Story | Build Student, Instructor & Admin Analytics APIs + Recharts Dashboard views | EPIC-5 | Member 6 | 8 |

---

### `TASK Sprint 4` — Testing, Accessibility, Security & Launch (Day 10: Dec 24, 2026)

**Sprint Goal:** Execute full E2E smoke tests, WCAG 2.1 AA audit, security hardening, and deploy to production.

| Issue Type | Summary | Epic | Assignee | Story Points |
| --- | --- | --- | --- | --- |
| Task | Add Redis sliding-window rate limiting on Auth & AI endpoints + Helmet CORS audit | EPIC-6 | Member 1 | 3 |
| Task | Run WCAG 2.1 AA color contrast, keyboard navigation & dark-mode audit across pages | EPIC-6 | Member 4 | 3 |
| Bug/Test | Execute E2E smoke tests (Enroll $\rightarrow$ Learn $\rightarrow$ AI Quiz $\rightarrow$ Pay $\rightarrow$ Certificate) | EPIC-6 | Member 6 | 5 |
| Task | Seed production demo courses/users & verify Vercel + Render/Railway deployment | EPIC-6 | Member 1 | 3 |
| Task | Final bug bash & demo walkthrough verification across all 3 roles (Student/Instructor/Admin) | EPIC-6 | All (1–6) | 3 |

---

## 4. Quick Jira Setup Checklist (For Your Current Screen)

1. In `Timeline` Tab: Click **`+ Create`** to add `EPIC-1` through `EPIC-6`, then drag their bars (or set Start Date / Due Date in the right drawer) between **Dec 15** and **Dec 24**.


2. In `Backlog` Tab:


* Click **`Add dates`** next to `TASK Sprint 1` $\rightarrow$ Set **Dec 15, 2026 – Dec 17, 2026**.


* Click **`Create sprint`** at the bottom right three times to create `TASK Sprint 2` (Dec 18–20), `TASK Sprint 3` (Dec 21–23), and `TASK Sprint 4` (Dec 24).




3. **Add Work Items:** Use the inline **`+ Create`** bar inside each sprint, select the issue type (`Story` / `Task`), link the **Epic**, set **Story Points**, and assign each team member.


4. **Start Sprint 1:** Once `TASK Sprint 1` items are added, click **`Start sprint`** to activate your **Board** view.



Would you like a **CSV file** formatted for Jira's **Bulk Import** tool so you can upload all 30+ issues, story points, and epics in one click instead of typing them manually?
