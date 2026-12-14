# Scholarly — Full Project & System Design Documentation

**Project Name:** Scholarly (AI-First Learning Management Platform)

**Team:** Team_Derivatives

**Core Language:** TypeScript (End-to-End)

**Document Version:** 1.0 (Complete SRS, Architecture, Database Schema & API Specification)

---

## 1. Executive Summary & Project Scope

### 1.1 Overview

**Scholarly** is a full-stack, AI-first Learning Management System (LMS) designed to unify course delivery, automated and manual assessments, learning analytics, e-commerce payments, attendance tracking, and real-time conversational tutoring into a single platform. Unlike legacy LMS tools that bolt AI onto static workflows, Scholarly embeds multi-LLM intelligence directly into the core learning loop while preserving human-in-the-loop oversight (*"AI assists, humans decide"*).

### 1.2 Target Audience & Value Proposition

| User Role | Core Needs | Scholarly Value Proposition |
| --- | --- | --- |
| **Students & Self-Learners** | Personalized pacing, instant doubt resolution, verifiable credentials | 24/7 course-grounded AI tutor, adaptive gap-based recommendations, and publicly verifiable certificates |
| **Instructors & Educators** | Reduced prep/grading workload, actionable class insights | AI quiz generation from lesson content, AI-assisted rubric grading with manual override, and weak-topic heatmaps |
| **Institutes & Academies** | Unified operations without fragmented third-party tools | Built-in checkout/payment gateways, session attendance tracking, and automated certification |
| **Platform Administrators** | System-wide visibility, moderation, and financial oversight | Role-based access control (RBAC), course approval workflows, and platform revenue/health analytics

 |

---

## 2. System Requirements Specification (SRS)

### 2.1 Functional Requirements (17 Core Features across 4 Modules)

#### Module A: Student Experience

1. **Enrollment Management (`FR-STU-01`):** Students can browse the public course catalog, filter by category/level, enroll in free or paid courses, and track active/completed enrollments.
2. **Interactive Lesson Delivery (`FR-STU-02`):** Sequential and resumable playback of video lessons (Cloudinary CDN), rich-text articles, and downloadable resources with automatic progress bookmarking.
3. **Quizzes & Assessments (`FR-STU-03`):** Support for timed and untimed quizzes (MCQ, True/False, Short Answer) with instant objective scoring and detailed explanations.
4. **Assignment Submission Workflow (`FR-STU-04`):** File uploads (PDF, ZIP, DOCX via signed Cloudinary URLs) and rich-text submissions with deadline enforcement, late-submission flags, and resubmission rules.
5. **Student Progress & Analytics (`FR-STU-05`):** Interactive dashboards visualizing completion percentages, quiz score trends, and topic-level mastery.
6. **Verifiable Completion Certificates (`FR-STU-06`):** Automatic certificate generation upon 100% completion and passing thresholds, assigned a unique cryptographic verification code and public URL.



#### Module B: Instructor Suite

7. **Course & Curriculum Builder (`FR-INS-01`):** Multi-level hierarchy (`Course -> Module -> Lesson`) supporting draft/published states, pricing, thumbnails, and drag-and-drop reordering.
8. **Automated & Manual Grading (`FR-INS-02`):** Instant auto-grading for objective quiz items paired with a rubric-based grading queue for subjective answers and file assignments.
9. **Attendance Management (`FR-INS-03`):** Session-based roll call (`PRESENT`, `ABSENT`, `LATE`, `EXCUSED`) for live/cohort classes with exportable per-student and per-course attendance summaries.
10. **Instructor Dashboard (`FR-INS-04`):** Unified overview of active enrollments, pending grading queues, student engagement metrics, class-wide knowledge gaps, and net earnings.



#### Module C: AI Engine (Multi-LLM Pipeline)

11. **AI Quiz Generation (`FR-AI-01`):** Generates structured MCQ, True/False, and Short-Answer questions directly from lesson transcripts/text with configurable difficulty (`EASY`, `MEDIUM`, `HARD`); saved as drafts requiring instructor approval.
12. **AI-Assisted Answer Evaluation (`FR-AI-02`):** Evaluates subjective student responses against an instructor's reference answer/rubric, proposing a score and constructive feedback that the instructor can accept or edit.
13. **Personalized Learning Recommendations (`FR-AI-03`):** Dynamically recommends next lessons, revision materials, and follow-up courses based on quiz performance and detected gaps.
14. **Automated Learning Gap Detection (`FR-AI-04`):** Maps incorrect quiz/assignment items to specific curriculum topics and alerts both student and instructor when mastery drops below threshold.
15. **Automated Lesson Summarization (`FR-AI-05`):** Generates structured bullet-point summaries and key takeaways for every lesson, cached in Redis for instant retrieval.
16. **Conversational AI Learning Assistant (`FR-AI-06`):** Real-time streaming chat tutor grounded strictly in the enrolled course's lesson context to prevent off-topic hallucination.



#### Module D: Commerce & Administration

17. **End-to-End Payment & Admin System (`FR-COM-01`):** Gateway-agnostic payment abstraction supporting international cards (Stripe) and local gateways (SSLCommerz/bKash), idempotent webhook verification, automated enrollment unlocking, digital receipts, and admin moderation panels.



---

### 2.2 Non-Functional Requirements

* **Performance:** API p95 response time `< 250ms` for cached reads (Redis); streaming first-token latency `< 1.2s` for AI chat via Socket.io.
* **Accessibility:** Strict **WCAG 2.1 AA** compliance (minimum `4.5:1` contrast for normal text, `3:1` for UI components, full keyboard navigation via Radix primitives, and `prefers-reduced-motion` support).
* **Security:** HTTP-only SameSite cookies via BetterAuth, Bcrypt password hashing, Zod payload validation on all routes, Helmet headers, and Redis rate limiting.
* **Scalability:** Stateless Express API instances behind a load balancer, Socket.io Redis pub/sub adapter for multi-node WebSockets, and BullMQ background workers for heavy AI/PDF tasks.



---

## 3. System Architecture & Tech Stack

### 3.1 High-Level Architecture Diagram

```text
+-----------------------------------------------------------------------+
|                         CLIENT TIER (Vercel)                          |
|  Next.js (App Router) + TypeScript + TailwindCSS + ShadCN UI          |
|  State: TanStack Query (Server) | Zustand (UI) | TanStack Form + Zod  |
+-----------------------------------+-----------------------------------+
                                    |
               HTTPS (REST / Ofetch)|         WSS (Socket.io)
                                    v
+-----------------------------------------------------------------------+
|                    APPLICATION TIER (Render / Railway)                |
|  Node.js + Express.js API         |   Socket.io Real-Time Server      |
|  Auth: BetterAuth + RBAC          |   Rooms: Course, User, Chat       |
+------+-------------+--------------+-----------------+-----------------+
       |             |                                |
       v             v                                v
+------------+ +------------+                 +-------------------------+
| PostgreSQL | |   Redis    |                 |   AI Orchestrator       |
|  (NeonDB)  | | Cache/Rate |                 |   Task-Aware Router     |
| via Prisma | | PubSub/Jobs|                 +----+-------+-------+----+
+------------+ +------------+                      |       |       |
       |                                           v       v       v
       v                                        Gemini   Grok    Gemma
+------------+                                 2.5 Flash   |       |
| Cloudinary |                                     +-------+-------+
| Media CDN  |                                             | (Fallback)
+------------+                                             v
                                                      OpenRouter

```



### 3.2 Multi-LLM Routing Strategy

| AI Task | Primary Model | Fallback Chain | Safeguards |
| --- | --- | --- | --- |
| Quiz Generation & Summarization | **Gemini 2.5 Flash** | Grok $\rightarrow$ OpenRouter | Strict JSON mode + Zod schema validation; Redis caching |
| Answer Evaluation & AI Tutor | **Gemini 2.5 Flash / Grok** | OpenRouter | Course-material RAG grounding; instructor approval gate |
| Topic Tagging & Classification | **Gemma** | Gemini 2.5 Flash | Lightweight high-throughput execution; per-user rate limits

 |

### 3.3 Complete Technology Stack

* **Frontend:** Next.js, TypeScript, TailwindCSS, ShadCN UI (Radix), Zustand, TanStack Query, TanStack Form + Zod, Ofetch, Recharts.
* **Backend:** Node.js, Express.js, BetterAuth, Bcrypt, Socket.io, BullMQ.
* **Data & Storage:** PostgreSQL (NeonDB), Prisma ORM, Redis, Cloudinary.
* **DevOps & Hosting:** GitHub Actions (CI/CD), Vercel (Frontend), Render/Railway (Backend).



---

## 4. Database Design (ERD & Complete Prisma Schema)

### 4.1 Entity-Relationship Overview

The relational data model comprises **21 tables** organized across 6 domains:

1. **Identity & Auth:** `User`, `Session`, `Account`, `Verification` (BetterAuth compatible + RBAC roles).
2. **Curriculum:** `Course`, `Module`, `Lesson`, `LessonSummary` (AI cached).
3. **Enrollment & Progress:** `Enrollment`, `LessonProgress`, `AttendanceSession`, `AttendanceRecord`.
4. **Assessments & Grading:** `Quiz`, `Question`, `QuizAttempt`, `Assignment`, `AssignmentSubmission`, `Grade`.
5. **AI Intelligence:** `LearningGap`, `Recommendation`, `ChatSession`, `ChatMessage`.
6. **Commerce & Credentials:** `Order`, `Payment`, `Certificate`.

```text
[User] 1---* [Enrollment] *---1 [Course] 1---* [Module] 1---* [Lesson]
  |                                |                             |
  +---1---* [Order] 1---1 [Payment]|                             +---1---* [Quiz] 1---* [Question]
  |                                |                             +---1---* [Assignment]
  +---1---* [Certificate] ---------+
  +---1---* [LearningGap] ---------+
  +---1---* [ChatSession] 1---* [ChatMessage]

```

### 4.2 Production Prisma Schema (`schema.prisma`)

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ==================== ENUMS ====================

enum Role {
  STUDENT
  INSTRUCTOR
  ADMIN
}

enum CourseStatus {
  DRAFT
  PENDING_REVIEW
  PUBLISHED
  ARCHIVED
}

enum LessonType {
  VIDEO
  ARTICLE
  RESOURCE
}

enum EnrollmentStatus {
  ACTIVE
  COMPLETED
  DROPPED
}

enum QuestionType {
  MCQ
  TRUE_FALSE
  SHORT_ANSWER
}

enum Difficulty {
  EASY
  MEDIUM
  HARD
}

enum SubmissionStatus {
  SUBMITTED
  AI_EVALUATED
  GRADED
  RESUBMIT_REQUESTED
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  LATE
  EXCUSED
}

enum OrderStatus {
  PENDING
  PAID
  FAILED
  REFUNDED
}

enum PaymentProvider {
  STRIPE
  SSLCOMMERZ
  BKASH
}

// ==================== 1. IDENTITY & AUTH ====================

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  emailVerified Boolean   @default(false)
  name          String
  image         String?
  role          Role      @default(STUDENT)
  bio           String?   @db.Text
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // BetterAuth relations
  sessions      Session[]
  accounts      Account[]

  // Domain relations
  coursesCreated      Course[]               @relation("InstructorCourses")
  enrollments         Enrollment[]
  lessonProgress      LessonProgress[]
  quizAttempts        QuizAttempt[]
  submissions         AssignmentSubmission[]
  gradesGiven         Grade[]                @relation("InstructorGrades")
  attendanceRecords   AttendanceRecord[]
  orders              Order[]
  certificates        Certificate[]
  learningGaps        LearningGap[]
  recommendations     Recommendation[]
  chatSessions        ChatSession[]

  @@index([role])
  @@index([email])
}

model Session {
  id        String   @id @default(cuid())
  userId    String
  token     String   @unique
  expiresAt DateTime
  ipAddress String?
  userAgent String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}

model Account {
  id                    String    @id @default(cuid())
  userId                String
  accountId             String
  providerId            String
  accessToken           String?   @db.Text
  refreshToken          String?   @db.Text
  accessTokenExpiresAt  DateTime?
  refreshTokenExpiresAt DateTime?
  password              String?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}

model Verification {
  id         String   @id @default(cuid())
  identifier String
  value      String
  expiresAt  DateTime
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}

// ==================== 2. CURRICULUM ====================

model Course {
  id           String       @id @default(cuid())
  title        String
  slug         String       @unique
  description  String       @db.Text
  thumbnailUrl String?
  category     String
  level        Difficulty   @default(BEGINNER)
  price        Decimal      @default(0.00) @db.Decimal(10, 2)
  currency     String       @default("USD")
  status       CourseStatus @default(DRAFT)
  instructorId String
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt

  instructor         User                @relation("InstructorCourses", fields: [instructorId], references: [id])
  modules            Module[]
  enrollments        Enrollment[]
  attendanceSessions AttendanceSession[]
  orders             Order[]
  certificates       Certificate[]
  learningGaps       LearningGap[]
  chatSessions       ChatSession[]

  @@index([instructorId])
  @@index([status, category])
}

model Module {
  id        String   @id @default(cuid())
  courseId  String
  title     String
  order     Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  course  Course   @relation(fields: [courseId], references: [id], onDelete: Cascade)
  lessons Lesson[]

  @@unique([courseId, order])
  @@index([courseId])
}

model Lesson {
  id           String     @id @default(cuid())
  moduleId     String
  title        String
  type         LessonType @default(VIDEO)
  content      String?    @db.Text
  videoUrl     String?
  resourceUrl  String?
  durationSecs Int?
  order        Int
  isFree       Boolean    @default(false)
  createdAt    DateTime   @default(now())
  updatedAt    DateTime   @updatedAt

  module       Module           @relation(fields: [moduleId], references: [id], onDelete: Cascade)
  summary      LessonSummary?
  progress     LessonProgress[]
  quizzes      Quiz[]
  assignments  Assignment[]
  learningGaps LearningGap[]

  @@unique([moduleId, order])
  @@index([moduleId])
}

model LessonSummary {
  id           String   @id @default(cuid())
  lessonId     String   @unique
  summaryText  String   @db.Text
  keyTakeaways Json     // Array of strings
  modelUsed    String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  lesson Lesson @relation(fields: [lessonId], references: [id], onDelete: Cascade)
}

// ==================== 3. ENROLLMENT & PROGRESS ====================

model Enrollment {
  id              String           @id @default(cuid())
  userId          String
  courseId        String
  status          EnrollmentStatus @default(ACTIVE)
  progressPercent Float            @default(0)
  enrolledAt      DateTime         @default(now())
  completedAt     DateTime?

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  course Course @relation(fields: [courseId], references: [id], onDelete: Cascade)

  @@unique([userId, courseId])
  @@index([userId])
  @@index([courseId])
}

model LessonProgress {
  id              String    @id @default(cuid())
  userId          String
  lessonId        String
  isCompleted     Boolean   @default(false)
  watchedSeconds  Int       @default(0)
  lastAccessedAt  DateTime  @default(now())
  completedAt     DateTime?

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  lesson Lesson @relation(fields: [lessonId], references: [id], onDelete: Cascade)

  @@unique([userId, lessonId])
  @@index([userId])
}

model AttendanceSession {
  id          String   @id @default(cuid())
  courseId    String
  title       String
  sessionDate DateTime
  createdAt   DateTime @default(now())

  course  Course             @relation(fields: [courseId], references: [id], onDelete: Cascade)
  records AttendanceRecord[]

  @@index([courseId, sessionDate])
}

model AttendanceRecord {
  id        String           @id @default(cuid())
  sessionId String
  studentId String
  status    AttendanceStatus @default(PRESENT)
  remarks   String?
  markedAt  DateTime         @default(now())

  session AttendanceSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  student User              @relation(fields: [studentId], references: [id], onDelete: Cascade)

  @@unique([sessionId, studentId])
  @@index([studentId])
}

// ==================== 4. ASSESSMENTS & GRADING ====================

model Quiz {
  id              String     @id @default(cuid())
  lessonId        String
  title           String
  description     String?
  timeLimitMins   Int?       // Null means untimed
  passingScore    Float      @default(70.0)
  difficulty      Difficulty @default(MEDIUM)
  isAiGenerated   Boolean    @default(false)
  isPublished     Boolean    @default(false) // Human-in-the-loop gate
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt

  lesson    Lesson        @relation(fields: [lessonId], references: [id], onDelete: Cascade)
  questions Question[]
  attempts  QuizAttempt[]

  @@index([lessonId])
}

model Question {
  id              String       @id @default(cuid())
  quizId          String
  type            QuestionType
  prompt          String       @db.Text
  options         Json?        // e.g., ["Option A", "Option B", ...] for MCQ
  correctAnswer   String       @db.Text
  rubric          String?      @db.Text // Used for AI short-answer evaluation
  explanation     String?      @db.Text
  points          Float        @default(1.0)
  topicTag        String?      // Maps to LearningGap topic
  order           Int

  quiz Quiz @relation(fields: [quizId], references: [id], onDelete: Cascade)

  @@index([quizId])
}

model QuizAttempt {
  id          String    @id @default(cuid())
  quizId      String
  studentId   String
  answers     Json      // Map of { questionId: studentAnswer }
  score       Float?
  maxScore    Float
  passed      Boolean?
  startedAt   DateTime  @default(now())
  submittedAt DateTime?

  quiz    Quiz   @relation(fields: [quizId], references: [id], onDelete: Cascade)
  student User   @relation(fields: [studentId], references: [id], onDelete: Cascade)
  grade   Grade?

  @@index([quizId, studentId])
}

model Assignment {
  id                 String    @id @default(cuid())
  lessonId           String
  title              String
  instructions       String    @db.Text
  rubric             String?   @db.Text
  maxScore           Float     @default(100.0)
  dueDate            DateTime?
  allowResubmission  Boolean   @default(true)
  createdAt          DateTime  @default(now())
  updatedAt          DateTime  @updatedAt

  lesson      Lesson                 @relation(fields: [lessonId], references: [id], onDelete: Cascade)
  submissions AssignmentSubmission[]

  @@index([lessonId])
}

model AssignmentSubmission {
  id          String           @id @default(cuid())
  assignmentId String
  studentId   String
  textContent String?          @db.Text
  fileUrl     String?
  status      SubmissionStatus @default(SUBMITTED)
  attemptNum  Int              @default(1)
  submittedAt DateTime         @default(now())

  assignment Assignment @relation(fields: [assignmentId], references: [id], onDelete: Cascade)
  student    User       @relation(fields: [studentId], references: [id], onDelete: Cascade)
  grade      Grade?

  @@index([assignmentId, studentId])
}

model Grade {
  id                   String   @id @default(cuid())
  quizAttemptId        String?  @unique
  submissionId         String?  @unique
  graderId             String?  // Instructor who approved/graded
  aiSuggestedScore     Float?
  aiFeedback           String?  @db.Text
  finalScore           Float
  instructorFeedback   String?  @db.Text
  isApprovedByHuman    Boolean  @default(false)
  gradedAt             DateTime @default(now())

  quizAttempt QuizAttempt?          @relation(fields: [quizAttemptId], references: [id], onDelete: Cascade)
  submission  AssignmentSubmission? @relation(fields: [submissionId], references: [id], onDelete: Cascade)
  grader      User?                 @relation("InstructorGrades", fields: [graderId], references: [id])
}

// ==================== 5. AI ENGINE & ANALYTICS ====================

model LearningGap {
  id           String   @id @default(cuid())
  studentId    String
  courseId     String
  lessonId     String?
  topic        String
  severity     Float    // 0.0 to 1.0 weakness score
  evidence     String   @db.Text
  isResolved   Boolean  @default(false)
  detectedAt   DateTime @default(now())
  updatedAt    DateTime @updatedAt

  student User    @relation(fields: [studentId], references: [id], onDelete: Cascade)
  course  Course  @relation(fields: [courseId], references: [id], onDelete: Cascade)
  lesson  Lesson? @relation(fields: [lessonId], references: [id], onDelete: SetNull)

  @@index([studentId, courseId])
}

model Recommendation {
  id             String   @id @default(cuid())
  studentId      String
  targetType     String   // "LESSON" | "COURSE" | "QUIZ"
  targetId       String
  reason         String   @db.Text
  priorityScore  Float    @default(0.5)
  isDismissed    Boolean  @default(false)
  createdAt      DateTime @default(now())

  student User @relation(fields: [studentId], references: [id], onDelete: Cascade)

  @@index([studentId, isDismissed])
}

model ChatSession {
  id        String        @id @default(cuid())
  studentId String
  courseId  String
  title     String        @default("Course Tutor Chat")
  createdAt DateTime      @default(now())
  updatedAt DateTime      @updatedAt

  student  User          @relation(fields: [studentId], references: [id], onDelete: Cascade)
  course   Course        @relation(fields: [courseId], references: [id], onDelete: Cascade)
  messages ChatMessage[]

  @@index([studentId, courseId])
}

model ChatMessage {
  id        String   @id @default(cuid())
  sessionId String
  role      String   // "USER" | "ASSISTANT" | "SYSTEM"
  content   String   @db.Text
  modelUsed String?
  createdAt DateTime @default(now())

  session ChatSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)

  @@index([sessionId, createdAt])
}

// ==================== 6. COMMERCE & CREDENTIALS ====================

model Order {
  id        String      @id @default(cuid())
  userId    String
  courseId  String
  amount    Decimal     @db.Decimal(10, 2)
  currency  String      @default("USD")
  status    OrderStatus @default(PENDING)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  user    User     @relation(fields: [userId], references: [id])
  course  Course   @relation(fields: [courseId], references: [id])
  payment Payment?

  @@index([userId])
  @@index([courseId])
}

model Payment {
  id               String          @id @default(cuid())
  orderId          String          @unique
  provider         PaymentProvider
  transactionId    String          @unique
  idempotencyKey   String          @unique
  rawWebhookPayload Json?
  paidAt           DateTime        @default(now())

  order Order @relation(fields: [orderId], references: [id], onDelete: Cascade)
}

model Certificate {
  id               String   @id @default(cuid())
  verificationCode String   @unique @default(uuid())
  studentId        String
  courseId         String
  signatureHash    String   // Server-side HMAC signature
  issuedAt         DateTime @default(now())

  student User   @relation(fields: [studentId], references: [id], onDelete: Cascade)
  course  Course @relation(fields: [courseId], references: [id], onDelete: Cascade)

  @@unique([studentId, courseId])
  @@index([verificationCode])
}

```

---

## 5. Complete API Chart (REST & WebSocket Specification)

All REST endpoints are prefixed with `/api/v1`, validated via shared **Zod** schemas, and return standardized JSON envelopes:
`{ "success": boolean, "data"?: T, "error"?: { "code": string, "message": string }, "meta"?: PaginationMeta }`.

### 5.1 Authentication & User Management

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/sign-up/email` | Public | Register a new user via BetterAuth (Student/Instructor) |
| `POST` | `/auth/sign-in/email` | Public | Authenticate user and set HTTP-only session cookie |
| `POST` | `/auth/sign-out` | Authenticated | Invalidate active session in Redis & DB |
| `POST` | `/auth/forget-password` | Public | Trigger password reset email flow |
| `GET` | `/users/me` | Authenticated | Fetch current user profile, role, and preferences |
| `PATCH` | `/users/me` | Authenticated | Update name, bio, or Cloudinary avatar URL |

### 5.2 Courses, Modules & Lessons

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `GET` | `/courses` | Public | List published courses with search, category, level, and pagination |
| `GET` | `/courses/:slug` | Public | Get course details, syllabus outline, and instructor info |
| `POST` | `/courses` | `INSTRUCTOR`, `ADMIN` | Create a new course in `DRAFT` status |
| `PATCH` | `/courses/:courseId` | Owner / `ADMIN` | Update course metadata, pricing, or publish status |
| `DELETE` | `/courses/:courseId` | Owner / `ADMIN` | Archive or delete a draft course |
| `POST` | `/courses/:courseId/modules` | Owner | Create a new curriculum module |
| `PATCH` | `/courses/:courseId/modules/reorder` | Owner | Batch update module `order` indices (drag-and-drop) |
| `POST` | `/modules/:moduleId/lessons` | Owner | Add a video, article, or resource lesson to a module |
| `PATCH` | `/lessons/:lessonId` | Owner | Edit lesson content, video URL, or free-preview flag |
| `POST` | `/uploads/sign` | Authenticated | Generate signed Cloudinary upload signature (with MIME/size rules) |

### 5.3 Enrollments & Learning Progress

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `GET` | `/enrollments/my` | `STUDENT` | List all enrolled courses with completion percentages |
| `POST` | `/enrollments/free` | `STUDENT` | Instantly enroll in a `$0` course |
| `GET` | `/courses/:courseId/learn` | Enrolled Student | Fetch full unlocked lesson content and user progress state |
| `PATCH` | `/lessons/:lessonId/progress` | Enrolled Student | Update `watchedSeconds` or mark lesson `isCompleted = true` |

### 5.4 Assessments (Quizzes, Assignments & Grading)

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `POST` | `/lessons/:lessonId/quizzes` | Owner | Create a quiz container and attach questions |
| `PATCH` | `/quizzes/:quizId/publish` | Owner | Approve and publish an AI-generated or manual quiz |
| `POST` | `/quizzes/:quizId/attempts` | Enrolled Student | Start a timed/untimed quiz attempt |
| `POST` | `/attempts/:attemptId/submit` | Enrolled Student | Submit quiz answers; auto-grades objective items immediately |
| `POST` | `/lessons/:lessonId/assignments` | Owner | Create a file/text assignment with rubric and due date |
| `POST` | `/assignments/:assignmentId/submit` | Enrolled Student | Submit text or file URL for an assignment |
| `GET` | `/instructor/grading-queue` | `INSTRUCTOR` | List ungraded quiz short-answers and assignment submissions |
| `POST` | `/grades/:gradeId/approve` | Owner | Instructor approves/overrides AI score & publishes final grade |

### 5.5 Attendance Management

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `POST` | `/courses/:courseId/attendance` | Owner | Create an attendance session and submit bulk student statuses |
| `GET` | `/courses/:courseId/attendance` | Owner | View course-wide attendance matrix and session logs |
| `GET` | `/enrollments/:courseId/attendance/me` | Enrolled Student | View personal attendance percentage and session history |

### 5.6 AI Engine Endpoints

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `POST` | `/ai/lessons/:lessonId/generate-quiz` | Owner | Generate draft MCQ/TF/Short-Answer questions from lesson content |
| `POST` | `/ai/lessons/:lessonId/summarize` | Enrolled / Owner | Generate or retrieve Redis-cached lesson summary & takeaways |
| `POST` | `/ai/submissions/:submissionId/evaluate` | Owner | Trigger AI rubric evaluation draft for a subjective submission |
| `GET` | `/ai/students/me/gaps` | `STUDENT` | Retrieve detected learning gaps mapped to weak topics |
| `GET` | `/ai/students/me/recommendations` | `STUDENT` | Get personalized next-lesson and revision recommendations |
| `POST` | `/ai/chat/sessions` | Enrolled Student | Create or resume a course-grounded AI tutor session |
| `POST` | `/ai/chat/sessions/:sessionId/message` | Enrolled Student | Send prompt to AI tutor (triggers streaming response via Socket.io) |

### 5.7 Commerce, Payments, Certificates & Admin

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `POST` | `/orders/checkout` | `STUDENT` | Create `PENDING` order and initialize Stripe/SSLCommerz session |
| `POST` | `/webhooks/payments/:provider` | Gateway Webhook | Verify gateway signature, ensure idempotency, unlock `Enrollment` |
| `GET` | `/orders/my` | `STUDENT` | View purchase history and downloadable digital receipts |
| `POST` | `/courses/:courseId/certificate` | Enrolled Student | Issue verifiable certificate once completion & score rules are met |
| `GET` | `/certificates/verify/:code` | Public | Public verification endpoint validating HMAC signature and credential |
| `GET` | `/analytics/student` | `STUDENT` | Aggregated data for Recharts (progress rings, score trends, gaps) |
| `GET` | `/analytics/instructor` | `INSTRUCTOR` | Revenue, enrollment growth, pending grades, and class weak topics |
| `GET` | `/admin/overview` | `ADMIN` | Platform-wide users, GMV revenue, system health, and moderation queue |
| `PATCH` | `/admin/courses/:courseId/moderate` | `ADMIN` | Approve or reject courses pending platform publication |

### 5.8 Real-Time WebSocket Events (Socket.io)

| Event Name | Direction | Room / Scope | Payload & Purpose |
| --- | --- | --- | --- |
| `ai:chat:chunk` | Server $\rightarrow$ Client | `user:{userId}` | Streams incremental LLM tokens for the conversational tutor |
| `ai:chat:done` | Server $\rightarrow$ Client | `user:{userId}` | Signals stream completion and persists `ChatMessage` ID |
| `grade:published` | Server $\rightarrow$ Client | `user:{studentId}` | Notifies student in real time when instructor finalizes a grade |
| `submission:new` | Server $\rightarrow$ Client | `user:{instructorId}` | Alerts instructor of a new assignment submission in grading queue |
| `attendance:updated` | Server $\rightarrow$ Client | `course:{courseId}` | Pushes live attendance status updates during active sessions |
| `gap:detected` | Server $\rightarrow$ Client | `user:{studentId}` | Alerts learner when an assessment triggers a new `LearningGap` |

---

## 6. UI/UX Design System ("Academic Teal")

### 6.1 Color Tokens Specification

| Token Name | Light Mode Hex | Dark Mode Hex | Primary UI Usage |
| --- | --- | --- | --- |
| **Primary** | `#0F766E` | `#2DD4BF` | Primary CTA buttons, active navigation, key links |
| **Primary Hover** | `#115E59` | `#5EEAD4` | Button hover and pressed states |
| **Secondary** | `#14B8A6` | `#14B8A6` | Supporting actions, Recharts secondary data series |
| **Accent** | `#99F6E4` | `#134E4A` | Badges, active pills, soft highlight callouts |
| **Background** | `#F8FAFC` | `#0B1220` | Main viewport canvas background |
| **Surface** | `#FFFFFF` | `#111C2C` | Cards, data tables, sidebar containers |
| **Surface Muted / Elevated** | `#F0FDFA` | `#1A2939` | Table zebra striping (Light) / Modals & Popovers (Dark) |
| **Text Primary** | `#134E4A` | `#F1F5F9` | Headings, primary body copy, high-contrast labels |
| **Text Secondary** | `#64748B` | `#94A3B8` | Metadata captions, timestamps, helper text |
| **Border** | `#E2E8F0` | `#263648` | Card borders, input outlines, section dividers |
| **Success** | `#16A34A` | `#4ADE80` | Passed quizzes, paid orders, `PRESENT` attendance |
| **Warning** | `#D97706` | `#FBBF24` | Pending instructor review, approaching deadlines |
| **Error** | `#DC2626` | `#F87171` | Failed validations, `ABSENT` status, destructive actions |
| **Info** | `#0284C7` | `#38BDF8` | AI insights, system tips, neutral status badges

 |

---

## 7. Security, Caching & Deployment Pipeline

### 7.1 Security Controls Matrix

* **Authentication & Session Hygiene:** BetterAuth issues HTTP-only, `Secure`, `SameSite=Lax` cookies backed by Redis session revocation lists. Passwords are salted and hashed with Bcrypt.


* **Role-Based Access Control (RBAC):** Express middleware (`requireAuth`, `requireRole(['INSTRUCTOR', 'ADMIN'])`, `requireEnrollment`) enforces authorization at the route level before database queries execute.


* **Payment Idempotency:** Webhook handlers verify cryptographic signatures from Stripe/SSLCommerz and check `Payment.idempotencyKey` inside a Prisma transaction (`$transaction`) so duplicate webhooks never double-credit or corrupt enrollments.


* **Certificate Integrity:** Each certificate embeds a server-signed HMAC-SHA256 `signatureHash` computed from `verificationCode + studentId + courseId + issuedAt`, verifiable at `/certificates/verify/:code`.


* **AI Prompt Injection Defense:** System prompts strictly delimit user/course text, enforce JSON output schemas via Zod, and prevent AI outputs from altering grades without explicit instructor approval.



### 7.2 Redis Caching & Queue Strategy

* **Cache Keys & TTL:**
* `course:catalog:{queryHash}` $\rightarrow$ TTL `5 mins` (invalidated on course publish/update).
* `lesson:summary:{lessonId}` $\rightarrow$ TTL `24 hours` (invalidated on lesson content edit).
* `ratelimit:ai:{userId}` $\rightarrow$ Sliding window (`30 requests / hour` per student).


* **Background Workers (BullMQ):** Offloads heavy PDF certificate rendering, batch AI gap recalculations, and transactional emails so HTTP endpoints remain non-blocking.



### 7.3 CI/CD & Production Infrastructure

* **CI/CD (GitHub Actions):**
1. *On Pull Request:* `pnpm install` $\rightarrow$ `tsc --noEmit` $\rightarrow$ `eslint` $\rightarrow$ Vitest unit/integration tests $\rightarrow$ Vercel Preview Deployment.


2. *On Merge to `main`:* Run `prisma migrate deploy` on staging NeonDB branch $\rightarrow$ run E2E smoke tests $\rightarrow$ deploy frontend to **Vercel** and Express/Socket.io server to **Render/Railway**.





---

## 8. 14-Day Phased Development Roadmap & Risk Mitigation

### 8.1 Sprint Execution Schedule

| Phase | Timeline | Core Engineering Focus | Exit Milestone & Success Criteria |
| --- | --- | --- | --- |
| **Phase 1: MVP Foundation** | Days 1–4 | Monorepo/CI setup, Tailwind "Academic Teal" tokens, BetterAuth + RBAC, Prisma schema on NeonDB, Course/Lesson CRUD, Enrollment, Basic Quizzes & Assignments | **M1 (Day 4):** Student enrolls, consumes lessons, takes quiz & submits assignment; Instructor creates & grades manually |
| **Phase 2: AI Integration** | Days 5–8 | Multi-LLM Orchestrator (Gemini 2.5 Flash + OpenRouter fallback), AI Quiz Generator, AI Rubric Evaluator, Lesson Summarizer, Learning Gap Detector, Streaming AI Tutor | **M2 (Day 8):** All 6 AI features live with Zod validation, Redis caching, and instructor approval gates |
| **Phase 3: Commerce & Real-Time** | Days 9–12 | Payment gateway abstraction (Stripe/SSLCommerz sandbox), Orders/Receipts, Attendance module, Socket.io live notifications, Verifiable Certificates, Recharts dashboards | **M3 (Day 12):** End-to-end paid enrollment, live attendance, certificates, and real-time updates functional |
| **Phase 4: QA & Launch** | Days 13–14 | E2E Playwright smoke tests, WCAG 2.1 AA contrast & keyboard audit, security/rate-limit hardening, production deployment & demo deck | **M4 (Day 14):** Production live on Vercel + Render/Railway with zero critical bugs

 |

### 8.2 Risk Register & Mitigations

| Identified Risk | Severity | Concrete Mitigation Plan |
| --- | --- | --- |
| **LLM Rate Limits or Timeout** | High | Multi-model fallback chain (`Gemini 2.5 Flash` $\rightarrow$ `Grok` $\rightarrow$ `OpenRouter`), Redis prompt caching, and per-user rate limits |
| **AI Hallucination in Grading/Quizzes** | High | Strict Zod structured output parsing, rubric-anchored system prompts, and mandatory instructor approval before publishing |
| **Payment Gateway Integration Delay** | Medium | Isolate gateway behind a clean `IPaymentGateway` interface; complete full flow in sandbox mode on Day 9 |
| **WebSocket Drops on Cloud Hosting** | Medium | Configure Socket.io Redis pub/sub adapter with automatic HTTP long-polling fallback

 |
