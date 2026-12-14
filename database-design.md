%% ============================================================================
%% SCHOLARLY: AI-FIRST LEARNING MANAGEMENT PLATFORM — MERMAID DIAGRAMS
%% ============================================================================

%% ----------------------------------------------------------------------------
%% 1. HIGH-LEVEL SYSTEM ARCHITECTURE
%% ----------------------------------------------------------------------------
flowchart TB
subgraph ClientTier ["Client Tier (Vercel)"]
Browser["Next.js App Router (TypeScript)"]
State

$$"TanStack Query + Zustand + TanStack Form (Zod)"$$


UI

$$"TailwindCSS + ShadCN UI + Recharts"$$


Browser --- State
Browser --- UI
end

subgraph AppTier ["Application Tier (Render / Railway)"]
    API["Express.js REST API (/api/v1)"]
    Auth["BetterAuth + RBAC Middleware"]
    Socket["Socket.io Real-Time Server"]
    Worker["BullMQ Background Workers"]
    API --- Auth
    API --- Socket
    API --- Worker
end

subgraph DataTier ["Data, Cache & Media Tier"]
    Postgres[("PostgreSQL (NeonDB)\nvia Prisma ORM")]
    Redis[("Redis\nCache / Rate Limit / PubSub / Queues")]
    Cloudinary["Cloudinary CDN\n(Video, Docs, Images)"]
end

subgraph AITier ["Multi-LLM AI Orchestration Layer"]
    Orchestrator["Task-Aware AI Router\n(Zod Validation + Redis Cache)"]
    Gemini["Gemini 2.5 Flash\n(Quizzes, Summaries, Eval)"]
    Grok["Grok\n(Reasoning & Tutor)"]
    Gemma["Gemma\n(Topic Tagging)"]
    OpenRouter["OpenRouter\n(Resilient Fallback)"]
    Orchestrator --> Gemini
    Orchestrator --> Grok
    Orchestrator --> Gemma
    Orchestrator -.->|Fallback| OpenRouter
end

subgraph ExternalTier ["External Gateways"]
    Payments["Payment Gateways\n(Stripe / SSLCommerz / bKash)"]
end

Browser <-->|"HTTPS REST (Ofetch)"| API
Browser <-->|"WSS WebSockets"| Socket
API <--> Postgres
API <--> Redis
API <--> Cloudinary
API <--> Orchestrator
API <--> Payments
Socket <-->|"Pub/Sub Adapter"| Redis
Worker <--> Redis
Worker <--> Postgres
Worker <--> Orchestrator



%% ----------------------------------------------------------------------------
%% 2. ENTITY-RELATIONSHIP DIAGRAM (ERD)
%% ----------------------------------------------------------------------------
erDiagram
USER ||--o{ SESSION : has
USER ||--o{ ACCOUNT : has
USER ||--o{ COURSE : instructs
USER ||--o{ ENROLLMENT : enrolls
USER ||--o{ LESSON_PROGRESS : tracks
USER ||--o{ QUIZ_ATTEMPT : takes
USER ||--o{ ASSIGNMENT_SUBMISSION : submits
USER ||--o{ GRADE : grades
USER ||--o{ ATTENDANCE_RECORD : has
USER ||--o{ ORDER : places
USER ||--o{ CERTIFICATE : earns
USER ||--o{ LEARNING_GAP : has
USER ||--o{ RECOMMENDATION : receives
USER ||--o{ CHAT_SESSION : initiates

COURSE ||--o{ MODULE : contains
COURSE ||--o{ ENROLLMENT : has
COURSE ||--o{ ATTENDANCE_SESSION : schedules
COURSE ||--o{ ORDER : purchased_via
COURSE ||--o{ CERTIFICATE : certifies
COURSE ||--o{ LEARNING_GAP : scoped_to
COURSE ||--o{ CHAT_SESSION : context_for

MODULE ||--o{ LESSON : contains

LESSON ||--o| LESSON_SUMMARY : summarized_by
LESSON ||--o{ LESSON_PROGRESS : tracked_in
LESSON ||--o{ QUIZ : assesses
LESSON ||--o{ ASSIGNMENT : assigns
LESSON ||--o{ LEARNING_GAP : linked_to

QUIZ ||--o{ QUESTION : contains
QUIZ ||--o{ QUIZ_ATTEMPT : attempted_in
QUIZ_ATTEMPT ||--o| GRADE : scored_by

ASSIGNMENT ||--o{ ASSIGNMENT_SUBMISSION : receives
ASSIGNMENT_SUBMISSION ||--o| GRADE : scored_by

ATTENDANCE_SESSION ||--o{ ATTENDANCE_RECORD : logs

ORDER ||--o| PAYMENT : settled_by

CHAT_SESSION ||--o{ CHAT_MESSAGE : contains

USER {
    string id PK
    string email UK
    string name
    enum role "STUDENT | INSTRUCTOR | ADMIN"
    datetime createdAt
}

COURSE {
    string id PK
    string title
    string slug UK
    string category
    enum level
    decimal price
    enum status "DRAFT | PENDING_REVIEW | PUBLISHED | ARCHIVED"
    string instructorId FK
}

MODULE {
    string id PK
    string courseId FK
    string title
    int order
}

LESSON {
    string id PK
    string moduleId FK
    string title
    enum type "VIDEO | ARTICLE | RESOURCE"
    string videoUrl
    int order
    boolean isFree
}

ENROLLMENT {
    string id PK
    string userId FK
    string courseId FK
    enum status "ACTIVE | COMPLETED | DROPPED"
    float progressPercent
}

QUIZ {
    string id PK
    string lessonId FK
    string title
    float passingScore
    boolean isAiGenerated
    boolean isPublished
}

QUESTION {
    string id PK
    string quizId FK
    enum type "MCQ | TRUE_FALSE | SHORT_ANSWER"
    string prompt
    string correctAnswer
    string topicTag
}

GRADE {
    string id PK
    string quizAttemptId FK
    string submissionId FK
    string graderId FK
    float aiSuggestedScore
    float finalScore
    boolean isApprovedByHuman
}

LEARNING_GAP {
    string id PK
    string studentId FK
    string courseId FK
    string topic
    float severity
    boolean isResolved
}

ORDER {
    string id PK
    string userId FK
    string courseId FK
    decimal amount
    enum status "PENDING | PAID | FAILED | REFUNDED"
}

PAYMENT {
    string id PK
    string orderId FK
    enum provider "STRIPE | SSLCOMMERZ | BKASH"
    string transactionId UK
    string idempotencyKey UK
}

CERTIFICATE {
    string id PK
    string verificationCode UK
    string studentId FK
    string courseId FK
    string signatureHash
}



%% ----------------------------------------------------------------------------
%% 3. SEQUENCE DIAGRAM: AI-ASSISTED GRADING & LEARNING GAP DETECTION
%% ----------------------------------------------------------------------------
sequenceDiagram
autonumber
actor Student
actor Instructor
participant Client as Next.js Client
participant API as Express API
participant AI as AI Orchestrator (Gemini/Grok)
participant DB as PostgreSQL (Prisma)
participant Socket as Socket.io

Student->>Client: Submit Quiz / Assignment
Client->>API: POST /attempts/:id/submit
API->>DB: Save Submission & Auto-Grade Objective Items
API->>AI: Evaluate Subjective Answers against Rubric
AI-->>API: Structured JSON (aiSuggestedScore, aiFeedback, weakTopics)
API->>DB: Create Draft Grade (isApprovedByHuman = false)
API->>Socket: Emit "submission:new" to Instructor
Socket-->>Instructor: Real-time Grading Queue Alert

Instructor->>Client: Review AI Draft Score & Feedback
Instructor->>API: POST /grades/:gradeId/approve (Accept or Override)
API->>DB: Update Grade (isApprovedByHuman = true, finalScore)

alt Score Below Mastery Threshold
    API->>DB: Upsert LearningGap & Generate Recommendation
    API->>Socket: Emit "gap:detected" to Student
end

API->>Socket: Emit "grade:published" to Student
Socket-->>Student: Instant Notification & Updated Analytics



%% ----------------------------------------------------------------------------
%% 4. SEQUENCE DIAGRAM: STREAMING AI TUTOR (RAG GROUNDED)
%% ----------------------------------------------------------------------------
sequenceDiagram
autonumber
actor Student
participant Client as Next.js Chat UI
participant API as Express API
participant Redis as Redis Cache & RateLimit
participant DB as PostgreSQL (Prisma)
participant AI as AI Orchestrator
participant Socket as Socket.io

Student->>Client: Ask question in Course Tutor
Client->>API: POST /ai/chat/sessions/:id/message
API->>Redis: Check sliding-window rate limit (30/hr)
API->>DB: Verify Enrollment & Fetch Lesson Context (RAG)
API->>DB: Persist USER ChatMessage
API-->>Client: 202 Accepted (Stream started)

API->>AI: Stream prompt with grounded course context
loop Token Stream
    AI-->>API: Token chunk
    API->>Socket: Emit "ai:chat:chunk" to room user:{id}
    Socket-->>Client: Render incremental markdown response
end

API->>DB: Persist ASSISTANT ChatMessage
API->>Socket: Emit "ai:chat:done"
Socket-->>Client: Finalize message & enable follow-ups



%% ----------------------------------------------------------------------------
%% 5. SEQUENCE DIAGRAM: IDEMPOTENT PAYMENT & ENROLLMENT UNLOCK
%% ----------------------------------------------------------------------------
sequenceDiagram
autonumber
actor Student
participant Client as Next.js Checkout
participant API as Express API
participant DB as PostgreSQL (Prisma)
participant Gateway as Stripe / SSLCommerz

Student->>Client: Click "Enroll Now" (Paid Course)
Client->>API: POST /orders/checkout { courseId, provider }
API->>DB: Create Order (status: PENDING)
API->>Gateway: Initialize Checkout Session (orderId metadata)
Gateway-->>API: Checkout Redirect URL
API-->>Client: Return Redirect URL
Client->>Gateway: Student completes payment

Gateway->>API: POST /webhooks/payments/:provider (Signed Payload)
API->>API: Verify HMAC / Webhook Signature
API->>DB: Begin $transaction & check Payment.idempotencyKey
alt Already Processed
    API-->>Gateway: 200 OK (Idempotent Ignore)
else New Valid Payment
    API->>DB: Insert Payment record
    API->>DB: Update Order (status: PAID)
    API->>DB: Create Enrollment (status: ACTIVE)
    API-->>Gateway: 200 OK
end

