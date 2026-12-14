# Scholarly — Full REST API & CRUD Design Specification

**Base URL:** `[https://api.scholarly.edu/api/v1](https://api.scholarly.edu/api/v1)`

**Content-Type:** `application/json`

**Authentication:** HTTP-only Session Cookie (`better-auth.session_token`) or `Authorization: Bearer <token>`

**Validation:** Shared TypeScript + Zod schemas across Next.js client and Express.js API

---

## 1. Global API Conventions

### 1.1 Standard Response Envelope

All endpoints return a consistent JSON structure:

```json
{
  "success": true,
  "message": "Resource retrieved successfully",
  "data": {},
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 48,
    "totalPages": 5
  }
}

```

### 1.2 Standard Error Envelope

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request payload",
    "details": [
      { "field": "price", "issue": "Price must be a non-negative number" }
    ]
  }
}

```

### 1.3 HTTP Status Codes & Query Conventions

* **Status Codes:** `200 OK` (Read/Update/Delete), `201 Created` (Create), `204 No Content` (Hard Delete), `400 Bad Request` (Zod validation), `401 Unauthorized` (Unauthenticated), `403 Forbidden` (RBAC/Ownership violation), `404 Not Found`, `409 Conflict` (Duplicate enrollment/idempotency), `429 Too Many Requests` (Redis rate limit).
* **Pagination, Sorting & Filtering:** `?page=1&limit=12&sortBy=createdAt&sortOrder=desc&search=typescript`

---

## 2. Module-by-Module CRUD API Reference

### 2.1 Authentication & Users (`/auth` & `/users`)

Powered by BetterAuth + Bcrypt with Role-Based Access Control (`STUDENT`, `INSTRUCTOR`, `ADMIN`).

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/auth/sign-up/email` | Public | `{ name, email, password, role }` | Creates user + hashed password; sets session cookie (`201`) |
| **Create** | `POST` | `/auth/sign-in/email` | Public | `{ email, password }` | Validates credentials; returns user & session (`200`) |
| **Delete** | `POST` | `/auth/sign-out` | Auth | — | Revokes session in Redis & DB; clears cookie (`200`) |
| **Read** | `GET` | `/users/me` | Auth | — | Returns current authenticated user profile (`200`) |
| **Update** | `PATCH` | `/users/me` | Auth | `{ name?, bio?, image? }` | Updates own profile metadata (`200`) |
| **Read** | `GET` | `/users` | `ADMIN` | `?role=&search=&page=&limit=` | Paginated list of all platform users (`200`) |
| **Read** | `GET` | `/users/:userId` | `ADMIN` | — | Detailed user record, enrollments & stats (`200`) |
| **Update** | `PATCH` | `/users/:userId/role` | `ADMIN` | `{ role: "STUDENT" | "INSTRUCTOR" | "ADMIN" }` | Updates user RBAC role (`200`) |
| **Delete** | `DELETE` | `/users/:userId` | `ADMIN` | — | Soft-deletes or bans user account (`200`) |

---

### 2.2 Courses (`/courses`)

*Full lifecycle management for courses in `DRAFT`, `PENDING_REVIEW`, `PUBLISHED`, and `ARCHIVED` states.*

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/courses` | `INSTRUCTOR`, `ADMIN` | `{ title, description, category, level, price, currency, thumbnailUrl? }` | Auto-generates unique `slug`; creates course in `DRAFT` (`201`) |
| **Read** | `GET` | `/courses` | Public | `?category=&level=&minPrice=&maxPrice=&search=&page=&limit=` | Lists `PUBLISHED` courses (Redis cached 5m) (`200`) |
| **Read** | `GET` | `/courses/instructor/my` | `INSTRUCTOR` | `?status=&page=&limit=` | Lists all courses owned by current instructor (`200`) |
| **Read** | `GET` | `/courses/:slugOrId` | Public | — | Returns course metadata, instructor bio & module/lesson outline (`200`) |
| **Update** | `PATCH` | `/courses/:courseId` | Owner / `ADMIN` | `{ title?, description?, category?, level?, price?, thumbnailUrl? }` | Updates course details; invalidates catalog cache (`200`) |
| **Update** | `PATCH` | `/courses/:courseId/status` | Owner / `ADMIN` | `{ status: "PENDING_REVIEW" | "PUBLISHED" | "ARCHIVED" }` | Transitions course lifecycle state (`200`) |
| **Delete** | `DELETE` | `/courses/:courseId` | Owner / `ADMIN` | — | Deletes `DRAFT` course (or archives if enrollments exist) (`200`) |

#### Example: Create Course (`POST /api/v1/courses`)

```json
// Request
{
  "title": "Full-Stack TypeScript Engineering",
  "description": "Master end-to-end type safety with Next.js, Express, and Prisma.",
  "category": "Software Engineering",
  "level": "MEDIUM",
  "price": 49.99,
  "currency": "USD"
}

// Response (201 Created)
{
  "success": true,
  "data": {
    "id": "cm9x1a2b30001",
    "title": "Full-Stack TypeScript Engineering",
    "slug": "full-stack-typescript-engineering",
    "status": "DRAFT",
    "price": "49.99",
    "instructorId": "usr_98123",
    "createdAt": "2026-12-15T05:00:00.000Z"
  }
}

```

---

### 2.3 Curriculum: Modules & Lessons (`/modules` & `/lessons`)

Supports hierarchical curriculum authoring, drag-and-drop reordering, and signed Cloudinary uploads.

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/courses/:courseId/modules` | Owner | `{ title, order? }` | Appends module to course (`201`) |
| **Read** | `GET` | `/courses/:courseId/modules` | Public / Enrolled | — | Lists ordered modules with lesson metadata (`200`) |
| **Update** | `PATCH` | `/modules/:moduleId` | Owner | `{ title }` | Renames module (`200`) |
| **Update** | `PATCH` | `/courses/:courseId/modules/reorder` | Owner | `{ items: [{ id, order }] }` | Batch-updates module ordering in transaction (`200`) |
| **Delete** | `DELETE` | `/modules/:moduleId` | Owner | — | Deletes module and cascades child lessons (`200`) |
| **Create** | `POST` | `/modules/:moduleId/lessons` | Owner | `{ title, type, content?, videoUrl?, resourceUrl?, durationSecs?, isFree? }` | Creates `VIDEO`, `ARTICLE`, or `RESOURCE` lesson (`201`) |
| **Read** | `GET` | `/lessons/:lessonId` | Enrolled / Free | — | Returns full lesson content, video URL & summary (`200`) |
| **Update** | `PATCH` | `/lessons/:lessonId` | Owner | `{ title?, content?, videoUrl?, resourceUrl?, isFree? }` | Updates lesson; invalidates Redis AI summary cache (`200`) |
| **Update** | `PATCH` | `/modules/:moduleId/lessons/reorder` | Owner | `{ items: [{ id, order }] }` | Batch-updates lesson order within module (`200`) |
| **Delete** | `DELETE` | `/lessons/:lessonId` | Owner | — | Deletes lesson and cleans up associated progress (`200`) |
| **Create** | `POST` | `/uploads/sign` | Auth | `{ folder: "videos" | "resources" | "avatars", resourceType }` | Returns time-limited signed Cloudinary upload signature (`200`) |

---

### 2.4 Enrollments & Lesson Progress (`/enrollments`)

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/enrollments/free` | `STUDENT` | `{ courseId }` | Enrolls student in a `$0` course (`201`) |
| **Read** | `GET` | `/enrollments/my` | `STUDENT` | `?status=ACTIVE|COMPLETED` | Lists student's enrolled courses with `progressPercent` (`200`) |
| **Read** | `GET` | `/courses/:courseId/enrollments` | Owner / `ADMIN` | `?page=&limit=&search=` | Lists all students enrolled in instructor's course (`200`) |
| **Read** | `GET` | `/courses/:courseId/learn` | Enrolled | — | Returns full curriculum tree + per-lesson `LessonProgress` (`200`) |
| **Update** | `PATCH` | `/lessons/:lessonId/progress` | Enrolled | `{ watchedSeconds?, isCompleted? }` | Upserts `LessonProgress` & recalculates `Enrollment.progressPercent` (`200`) |
| **Delete** | `DELETE` | `/enrollments/:enrollmentId` | `STUDENT` / `ADMIN` | — | Marks enrollment status as `DROPPED` (`200`) |

---

### 2.5 Quizzes & Questions (`/quizzes` & `/questions`)

Supports manual authoring, AI draft generation, human-in-the-loop publishing, and timed attempts.

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/lessons/:lessonId/quizzes` | Owner | `{ title, description?, timeLimitMins?, passingScore, difficulty }` | Creates quiz container (`isPublished: false`) (`201`) |
| **Read** | `GET` | `/lessons/:lessonId/quizzes` | Enrolled / Owner | — | Lists published quizzes (instructors also see drafts) (`200`) |
| **Read** | `GET` | `/quizzes/:quizId` | Enrolled / Owner | — | Returns quiz & questions (strips `correctAnswer` for students) (`200`) |
| **Update** | `PATCH` | `/quizzes/:quizId` | Owner | `{ title?, timeLimitMins?, passingScore?, isPublished? }` | Updates settings or approves AI draft for publishing (`200`) |
| **Delete** | `DELETE` | `/quizzes/:quizId` | Owner | — | Deletes quiz and cascades questions (`200`) |
| **Create** | `POST` | `/quizzes/:quizId/questions` | Owner | `{ type, prompt, options?, correctAnswer, rubric?, points, topicTag?, order }` | Adds `MCQ`, `TRUE_FALSE`, or `SHORT_ANSWER` item (`201`) |
| **Update** | `PATCH` | `/questions/:questionId` | Owner | `{ prompt?, options?, correctAnswer?, rubric?, points?, topicTag? }` | Edits individual quiz question (`200`) |
| **Delete** | `DELETE` | `/questions/:questionId` | Owner | — | Removes question from quiz (`200`) |
| **Create** | `POST` | `/quizzes/:quizId/attempts` | Enrolled | — | Starts a timed attempt; records `startedAt` (`201`) |
| **Update** | `POST` | `/attempts/:attemptId/submit` | Enrolled | `{ answers: { [questionId]: string } }` | Auto-grades objective items; flags short answers for AI/human grading; triggers `LearningGap` check (`200`) |
| **Read** | `GET` | `/attempts/:attemptId` | Student / Owner | — | Returns attempt score, breakdown, and explanations (`200`) |

---

### 2.6 Assignments, Submissions & Grading (`/assignments`, `/submissions`, `/grades`)

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/lessons/:lessonId/assignments` | Owner | `{ title, instructions, rubric?, maxScore, dueDate?, allowResubmission }` | Creates assignment spec (`201`) |
| **Read** | `GET` | `/assignments/:assignmentId` | Enrolled / Owner | — | Returns assignment instructions, rubric, and student's prior submissions (`200`) |
| **Update** | `PATCH` | `/assignments/:assignmentId` | Owner | `{ title?, instructions?, rubric?, dueDate?, allowResubmission? }` | Updates assignment parameters (`200`) |
| **Delete** | `DELETE` | `/assignments/:assignmentId` | Owner | — | Deletes assignment (`200`) |
| **Create** | `POST` | `/assignments/:assignmentId/submit` | Enrolled | `{ textContent?, fileUrl? }` | Creates `AssignmentSubmission`; emits Socket `submission:new` to instructor (`201`) |
| **Read** | `GET` | `/instructor/grading-queue` | `INSTRUCTOR` | `?courseId=&type=QUIZ|ASSIGNMENT&page=` | Lists all ungraded subjective items awaiting review (`200`) |
| **Create/Upd** | `POST` | `/grades` | Owner | `{ submissionId?, quizAttemptId?, finalScore, instructorFeedback, isApprovedByHuman: true }` | Finalizes/overrides score; emits Socket `grade:published` to student (`201`) |
| **Read** | `GET` | `/grades/my` | `STUDENT` | `?courseId=` | Lists all published grades and instructor feedback (`200`) |

---

### 2.7 Attendance Management (`/attendance`)

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/courses/:courseId/attendance` | Owner | `{ title, sessionDate, records: [{ studentId, status, remarks? }] }` | Creates `AttendanceSession` and bulk-inserts `AttendanceRecord` rows (`201`) |
| **Read** | `GET` | `/courses/:courseId/attendance` | Owner | `?from=&to=` | Returns all sessions and course-wide student attendance matrix (`200`) |
| **Read** | `GET` | `/courses/:courseId/attendance/me` | Enrolled | — | Returns student's personal attendance rate and session history (`200`) |
| **Update** | `PATCH` | `/attendance/records/:recordId` | Owner | `{ status: "PRESENT" | "ABSENT" | "LATE" | "EXCUSED", remarks? }` | Updates individual student attendance status; emits Socket `attendance:updated` (`200`) |
| **Delete** | `DELETE` | `/attendance/sessions/:sessionId` | Owner | — | Deletes an erroneously created attendance session (`200`) |

---

### 2.8 AI Engine (`/ai`)

Routed across Gemini 2.5 Flash, Grok, Gemma, and OpenRouter with Zod output validation and Redis caching.

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/ai/lessons/:lessonId/generate-quiz` | Owner | `{ count: 5, difficulty: "MEDIUM", types: ["MCQ", "TRUE_FALSE"] }` | Generates draft `Quiz` + `Question` records (`isPublished: false`) (`201`) |
| **Create/Read** | `POST` | `/ai/lessons/:lessonId/summarize` | Enrolled / Owner | `{ forceRegenerate?: boolean }` | Returns Redis-cached `LessonSummary` or generates new summary + key takeaways (`200`) |
| **Create** | `POST` | `/ai/submissions/:submissionId/evaluate` | Owner | — | Runs LLM against rubric; creates draft `Grade` (`isApprovedByHuman: false`) (`200`) |
| **Read** | `GET` | `/ai/students/me/gaps` | `STUDENT` | `?courseId=&isResolved=false` | Lists detected weak topics (`LearningGap`) with severity scores (`200`) |
| **Update** | `PATCH` | `/ai/gaps/:gapId/resolve` | `STUDENT` | `{ isResolved: true }` | Marks a learning gap as resolved after revision (`200`) |
| **Read** | `GET` | `/ai/students/me/recommendations` | `STUDENT` | — | Returns personalized next-lesson and revision recommendations (`200`) |
| **Update** | `PATCH` | `/ai/recommendations/:recId/dismiss` | `STUDENT` | — | Dismisses a recommendation card (`200`) |
| **Create** | `POST` | `/ai/chat/sessions` | Enrolled | `{ courseId, title? }` | Creates a new course-grounded AI tutor session (`201`) |
| **Read** | `GET` | `/ai/chat/sessions` | `STUDENT` | `?courseId=` | Lists student's AI tutor chat sessions (`200`) |
| **Read** | `GET` | `/ai/chat/sessions/:sessionId/messages` | `STUDENT` | `?page=&limit=` | Fetches conversation history for a session (`200`) |
| **Create** | `POST` | `/ai/chat/sessions/:sessionId/messages` | `STUDENT` | `{ content, lessonId? }` | Saves `USER` message; streams `ASSISTANT` response via Socket.io (`ai:chat:chunk`) (`202`) |
| **Delete** | `DELETE` | `/ai/chat/sessions/:sessionId` | `STUDENT` | — | Deletes a chat session and its message history (`200`) |

---

### 2.9 Commerce, Payments, Certificates & Analytics

| CRUD | Method | Endpoint | Access | Request Body / Query | Response / Behavior |
| --- | --- | --- | --- | --- | --- |
| **Create** | `POST` | `/orders/checkout` | `STUDENT` | `{ courseId, provider: "STRIPE" | "SSLCOMMERZ" | "BKASH" }` | Creates `PENDING` order and returns gateway checkout URL/clientSecret (`201`) |
| **Create** | `POST` | `/webhooks/payments/:provider` | Webhook | Raw Gateway Payload + Signature Header | Verifies signature, checks `idempotencyKey`, marks `Order` `PAID`, unlocks `Enrollment` (`200`) |
| **Read** | `GET` | `/orders/my` | `STUDENT` | `?page=&limit=` | Returns student's order history and receipt details (`200`) |
| **Create** | `POST` | `/courses/:courseId/certificate` | Enrolled | — | Validates 100% completion & passing grades; generates signed `Certificate` (`201`) |
| **Read** | `GET` | `/certificates/my` | `STUDENT` | — | Lists all earned certificates (`200`) |
| **Read** | `GET` | `/certificates/verify/:verificationCode` | Public | — | Verifies HMAC `signatureHash` and returns public credential metadata (`200`) |
| **Read** | `GET` | `/analytics/student` | `STUDENT` | — | Returns Recharts datasets: progress rings, quiz score trends, weak topics (`200`) |
| **Read** | `GET` | `/analytics/instructor` | `INSTRUCTOR` | `?courseId=` | Returns Recharts datasets: revenue trends, enrollments, grading queue, class gaps (`200`) |
| **Read** | `GET` | `/analytics/admin` | `ADMIN` | — | Returns platform-wide GMV, active users, course stats & Redis/DB health (`200`) |

---

## 3. Role-Based Access Control (RBAC) Permission Matrix

| Resource Domain | `STUDENT` | `INSTRUCTOR` | `ADMIN` |
| --- | --- | --- | --- |
| **Courses** | Read published | Full CRUD on own courses | Full CRUD + Approve/Archive any course |
| **Modules & Lessons** | Read if enrolled (or `isFree`) | Full CRUD + Reorder on own courses | Read / Moderate any lesson |
| **Enrollments** | Create (free/paid), Read own, Drop | Read enrolled roster for own courses | Full Read / Override |
| **Quizzes & Assignments** | Read, Attempt/Submit | Full CRUD + Publish AI drafts on own courses | Read / Delete |
| **Grades** | Read own published grades | Create/Approve/Override on own courses | Read / Audit |
| **Attendance** | Read own attendance | Full CRUD on own courses | Read |
| **AI Tutor & Summaries** | Create/Read/Delete own sessions | Generate quizzes/summaries/evals on own courses | Monitor usage & rate limits |
| **Orders & Certificates** | Create orders, Read own receipts/certs | View net course earnings | Full financial & refund oversight |
