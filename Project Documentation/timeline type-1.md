যেহেতু ৬ জনই **Full-Stack Developer**, তাই কাজের ডিপেন্ডেন্সি কমানোর জন্য ১৭টি ফিচারকে **৬টি সম্পূর্ণ Vertical Feature Slice**-এ ভাগ করা হয়েছে। এখানে প্রতিটি মেম্বার নিজের ফিচারের **Database/Prisma + Express API (Backend)** এবং **Next.js Pages/UI (Frontend)**—দুটোই এন্ড-টু-এন্ড শেষ করবে।

---

## ১. ৬ জন মেম্বারের Full-Stack ফিচার বণ্টন (Vertical Slices)

### Member 1: Auth, User Profiles, Admin & DevOps Setup

* **Shared Day-1 Foundation (Backend + Frontend):** Monorepo setup, NeonDB + Prisma schema push, GitHub Actions CI/CD, এবং TailwindCSS **"Academic Teal"** Light/Dark theme tokens সেটআপ।
* **Authentication & RBAC:**
* *Backend:* BetterAuth email/password sign-up, login, session management (Redis), password reset, এবং `STUDENT` / `INSTRUCTOR` / `ADMIN` middleware।
* *Frontend:* Login, Register, Forgot Password পেজ এবং Role-based protected route layout।


* **Admin Moderation & Platform Oversight:**
* *Backend:* Users list, role update, course approval/rejection (`PENDING_REVIEW` $\rightarrow$ `PUBLISHED`), এবং platform-wide health/GMV API।
* *Frontend:* Admin Dashboard, User Management table, এবং Course Moderation queue।



---

### Member 2: Course Builder, Curriculum, Attendance & Instructor Dashboard

* **Course Creation & Curriculum Structuring:**
* *Backend:* Courses, Modules, এবং Lessons CRUD API, drag-and-drop reorder endpoint, এবং signed Cloudinary upload API (video/PDF/image)।
* *Frontend:* Instructor Course Creation wizard এবং Drag-and-Drop Curriculum Builder (`Course` $\rightarrow$ `Module` $\rightarrow$ `Lesson`)।


* **Attendance Management:**
* *Backend:* `AttendanceSession` ও bulk `AttendanceRecord` API + Socket.io live attendance update।
* *Frontend:* Instructor Session Roll-Call matrix (`PRESENT`, `ABSENT`, `LATE`, `EXCUSED`) এবং Student Attendance history view।


* **Instructor Dashboard:**
* *Backend:* Instructor summary aggregation API (enrollments, revenue, pending grading count)।
* *Frontend:* Comprehensive Instructor Overview Dashboard (Recharts)।



---

### Member 3: Enrollment, Interactive Lesson Player & AI Lesson Summarizer

* **Student Enrollment Management:**
* *Backend:* Public course catalog filter/search API (Redis cached), course details API, এবং free enrollment endpoint।
* *Frontend:* Public Course Catalog, Course Landing Page, এবং Student "My Courses" dashboard।


* **Interactive Lesson Delivery & Progress Tracking:**
* *Backend:* Enrolled course curriculum tree API এবং `LessonProgress` bookmarking (`watchedSeconds`, `isCompleted`) API।
* *Frontend:* Video/Article/Resource Lesson Player, resumable progress bar, এবং sidebar navigation।


* **Automated Lesson Summarization (AI):**
* *Backend:* Multi-LLM Orchestrator base setup + Gemini 2.5 Flash lesson summary & key takeaways generator (24h Redis cache সহ)।
* *Frontend:* Lesson Player-এর নিচে "AI Summary & Key Takeaways" tab/drawer।



---

### Member 4: Quizzes, AI Quiz Generator & AI Answer Evaluation

* **Quizzes & Assessments:**
* *Backend:* Quiz & Question CRUD API (`MCQ`, `TRUE_FALSE`, `SHORT_ANSWER`), timed `QuizAttempt` API, এবং objective auto-grader।
* *Frontend:* Instructor Quiz Creator এবং Student Timed Quiz Runner + Instant Result breakdown UI।


* **AI Quiz Generation:**
* *Backend:* Lesson content থেকে structured JSON quiz generation API (Zod validated) + instructor approval (`isPublished`) gate।
* *Frontend:* "Generate Quiz with AI" modal (difficulty & question count selector) + Draft review/edit UI।


* **AI-Assisted Answer Evaluation:**
* *Backend:* Subjective/short-answer submission-কে rubric অনুযায়ী AI দিয়ে score ও feedback draft করার API।
* *Frontend:* Grading view-তে "AI Auto-Evaluate" বাটন ও AI suggested score preview।



---

### Member 5: Assignments, Grading Queue & Verifiable Certificates

* **Assignments Submission Workflow:**
* *Backend:* Assignment CRUD API (deadline, rubric, resubmission rules) এবং Student file/text submission API (Socket.io `submission:new` notification সহ)।
* *Frontend:* Instructor Assignment setup form এবং Student File/Text submission UI।


* **Automated & Manual Grading Workflow:**
* *Backend:* Instructor grading queue API এবং Final Grade approve/override API (Socket.io `grade:published` event সহ)।
* *Frontend:* Instructor Rubric Grading Queue UI এবং Student "My Grades & Feedback" view।


* **Verifiable Completion Certificates:**
* *Backend:* 100% completion check + HMAC-SHA256 signature generator + Public `/certificates/verify/:code` endpoint।
* *Frontend:* Downloadable Certificate template view এবং Public Employer Verification পেজ।



---

### Member 6: Payments, AI Tutor, Learning Gap Detection & Student Analytics

* **End-to-End Payment System:**
* *Backend:* Gateway abstraction (`IPaymentGateway` — Stripe / SSLCommerz sandbox), `Order` checkout API, এবং idempotent webhook handler (auto-enrollment unlock)।
* *Frontend:* Checkout modal/page, Payment status pages, এবং Student Order History & Receipts।


* **Conversational AI Learning Assistant:**
* *Backend:* Course-grounded context retrieval + Socket.io real-time streaming AI tutor (`ai:chat:chunk` / `ai:chat:done`)।
* *Frontend:* Lesson-এর পাশে Floating Streaming AI Tutor Chat widget।


* **Learning Gap Detection, Recommendations & Student Analytics:**
* *Backend:* Wrong quiz/assignment topic mapping (`LearningGap`), next-lesson `Recommendation` engine, এবং Recharts analytics aggregation API।
* *Frontend:* Student Progress Analytics dashboard (Recharts), Weak Topic alerts, এবং Recommended Next Steps cards।



---

## ২. ১০ দিনের Jira Sprint Plan (Full-Stack Timeline: Dec 15 – Dec 24, 2026)

প্রতিটি স্প্রিন্টে সবাই নিজের ফিচারের **Backend (API)** আগে শেষ করে সাথে সাথে **Frontend (UI)** ইন্টিগ্রেট করবে:

| Sprint | Timeline | Focus & Deliverables (Backend + Frontend Parallel) |
| --- | --- | --- |
| **Sprint 1** | **Days 1–3**<br>

<br>(Dec 15 – Dec 17) | **Foundation & Core LMS (BE + FE)**<br>

<br>• **M1:** Repo, Prisma 21-table DB, BetterAuth + RBAC UI/API<br>

<br>• **M2:** Course/Module/Lesson CRUD + Drag-and-Drop Builder<br>

<br>• **M3:** Public Catalog, Free Enrollment & Lesson Player<br>

<br>• **M4:** Basic Quiz CRUD & Student Quiz Runner<br>

<br>• **M5:** Assignment CRUD & Student Submission UI<br>

<br>• **M6:** Payment Gateway Interface + Sandbox Checkout UI |
| **Sprint 2** | **Days 4–6**<br>

<br>(Dec 18 – Dec 20) | **Assessments, Grading & AI Engine Part 1 (BE + FE)**<br>

<br>• **M1:** Admin User Management & Course Moderation Panel<br>

<br>• **M2:** Cloudinary Media Upload + Attendance Session API & Roll-Call UI<br>

<br>• **M3:** Lesson Progress Tracking + AI Lesson Summarizer (Redis + UI)<br>

<br>• **M4:** AI Quiz Generator API + Draft Review/Publish UI<br>

<br>• **M5:** Instructor Rubric Grading Queue + Live Grade Notifications<br>

<br>• **M6:** Payment Idempotent Webhooks + Digital Receipts UI |
| **Sprint 3** | **Days 7–9**<br>

<br>(Dec 21 – Dec 23) | **AI Tutor, Gap Analytics, Certificates & Dashboards (BE + FE)**<br>

<br>• **M1:** Redis Rate Limiting, Helmet Security & Staging Deploy<br>

<br>• **M2:** Comprehensive Instructor Dashboard (Recharts)<br>

<br>• **M3:** Full Course Player Polish & Enrolled Dashboard<br>

<br>• **M4:** AI Rubric Answer Evaluator + Instructor Override UI<br>

<br>• **M5:** HMAC Verifiable Certificates + Public `/verify/:code` Page<br>

<br>• **M6:** Streaming AI Tutor (Socket.io), Learning Gap Detector & Student Recharts Dashboard |
| **Sprint 4** | **Day 10**<br>

<br>(Dec 24) | **E2E QA, WCAG Audit & Production Launch (All 6 Members)**<br>

<br>• **All (M1–M6):** Cross-feature E2E testing (`Enroll` $\rightarrow$ `Learn` $\rightarrow$ `AI Quiz` $\rightarrow$ `Pay` $\rightarrow$ `Certificate`), WCAG 2.1 AA contrast & dark-mode check, bug fixing, এবং Vercel + Render/Railway production launch

 |

---

## ৩. Jira-তে যেভাবে এন্ট্রি দেবেন (Naming Convention)

Jira Backlog-এ প্রতিটি ফিচারের জন্য ২টি করে সাব-টাস্ক বা স্টোরি রাখলে ট্র্যাক করা সহজ হবে:

* `[BE] M4: Build AI Quiz Generation API with Zod validation`
* `[FE] M4: Build Generate Quiz with AI modal & draft review UI`
