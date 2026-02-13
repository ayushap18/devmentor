# DevMentor - Design Specification

> **Project:** DevMentor - AI-Powered Developer Mentorship Platform
> **Version:** 1.0
> **Generated via:** Kiro Spec > Design Flow
> **Date:** 2026-02-13

---

## 1. System Architecture

### 1.1 Architecture Style
DevMentor follows a **modular monolith** architecture for Phase 1, with clear domain boundaries to enable future migration to microservices.

```
                    +-----------------------+
                    |    CDN (CloudFront)   |
                    +-----------+-----------+
                                |
                    +-----------v-----------+
                    |   Next.js Frontend    |
                    |   (React + TypeScript) |
                    +-----------+-----------+
                                |
                    +-----------v-----------+
                    |    API Gateway /       |
                    |    Load Balancer       |
                    +-----------+-----------+
                                |
          +---------------------+---------------------+
          |                     |                     |
+---------v-------+  +---------v-------+  +---------v-------+
|  Auth Service   |  |  Core API       |  |  AI Service     |
|  (NextAuth.js)  |  |  (Node.js +     |  |  (Python /      |
|                 |  |   Express)      |  |   FastAPI)      |
+---------+-------+  +---------+-------+  +---------+-------+
          |                     |                     |
          +---------------------+---------------------+
                                |
                    +-----------v-----------+
                    |    PostgreSQL         |
                    |    (Primary DB)       |
                    +-----------+-----------+
                                |
                    +-----------v-----------+
                    |    Redis              |
                    |    (Cache + Sessions) |
                    +-----------------------+
```

### 1.2 High-Level Component Diagram

```
+------------------------------------------------------------------+
|                        FRONTEND (Next.js)                        |
|  +------------+  +----------+  +---------+  +---------+         |
|  | Auth Pages |  | Dashboard|  | Session |  | Code    |         |
|  | (Login,    |  | (Mentor/ |  | Manager |  | Review  |         |
|  |  Signup)   |  |  Mentee) |  |         |  | UI      |         |
|  +------------+  +----------+  +---------+  +---------+         |
+------------------------------------------------------------------+
                              |  REST / GraphQL
+------------------------------------------------------------------+
|                        BACKEND (Node.js)                         |
|  +--------+  +---------+  +---------+  +----------+  +--------+ |
|  | Auth   |  | User    |  | Match   |  | Session  |  | Review | |
|  | Module |  | Module  |  | Engine  |  | Module   |  | Module | |
|  +--------+  +---------+  +---------+  +----------+  +--------+ |
|  +--------+  +---------+  +---------+                            |
|  | Notif  |  | Analytics| | Learning|                            |
|  | Module |  | Module  |  | Path    |                            |
|  +--------+  +---------+  +---------+                            |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                     AI SERVICE (FastAPI)                          |
|  +------------------+  +------------------+  +-----------------+ |
|  | Matching Engine  |  | Learning Path    |  | Code Review     | |
|  | (Recommendation) |  | Generator        |  | Assistant       | |
|  +------------------+  +------------------+  +-----------------+ |
+------------------------------------------------------------------+
```

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript | SSR/SSG support, excellent DX, type safety |
| **UI Library** | Tailwind CSS + shadcn/ui | Rapid prototyping, consistent design system |
| **State Management** | Zustand + React Query (TanStack Query) | Lightweight global state + server state caching |
| **Backend API** | Node.js 20 + Express.js + TypeScript | JavaScript ecosystem consistency, strong async I/O |
| **AI Service** | Python 3.12 + FastAPI | Best ML/AI library ecosystem, async support |
| **Database** | PostgreSQL 16 | Relational integrity, JSON support, full-text search |
| **ORM** | Prisma | Type-safe queries, easy migrations, great DX |
| **Cache** | Redis 7 | Session storage, caching, real-time pub/sub |
| **Auth** | NextAuth.js v5 | Built-in OAuth providers, JWT/session support |
| **Real-time** | Socket.IO | WebSocket-based messaging and notifications |
| **File Storage** | AWS S3 / Cloudflare R2 | Profile images, session recordings, attachments |
| **Search** | PostgreSQL full-text search (Phase 1), Elasticsearch (Phase 2) | Mentor search, resource search |
| **CI/CD** | GitHub Actions | Automated testing, linting, deployment |
| **Hosting** | Vercel (frontend) + AWS ECS (backend) + AWS RDS (DB) | Scalable, managed infrastructure |
| **Monitoring** | Sentry (errors) + Datadog (APM) | Error tracking and performance monitoring |

---

## 3. Database Design

### 3.1 Entity-Relationship Diagram

```
+------------------+       +-------------------+       +------------------+
|      users       |       |   mentor_profiles |       |  mentee_profiles |
+------------------+       +-------------------+       +------------------+
| id (PK)          |<----->| user_id (FK)      |       | user_id (FK)     |
| email            |       | title             |       | experience_level |
| name             |       | bio               |       | learning_goals[] |
| avatar_url       |       | skills[]          |       | current_skills[] |
| role             |       | years_experience  |       | preferred_stack[] |
| github_id        |       | hourly_rate       |       | availability     |
| created_at       |       | availability      |       | created_at       |
| updated_at       |       | timezone          |       +------------------+
+------------------+       | rating            |
         |                 | is_active         |
         |                 +-------------------+
         |
         |          +-------------------+
         +--------->|   mentorships     |
                    +-------------------+
                    | id (PK)           |
                    | mentor_id (FK)    |
                    | mentee_id (FK)    |
                    | status            |  (pending/active/completed/cancelled)
                    | started_at        |
                    | ended_at          |
                    | learning_path_id  |
                    +-------------------+
                             |
              +--------------+--------------+
              |                             |
    +---------v--------+          +---------v--------+
    |    sessions      |          |  learning_paths  |
    +------------------+          +------------------+
    | id (PK)          |          | id (PK)          |
    | mentorship_id(FK)|          | mentorship_id(FK)|
    | type             |          | title            |
    | scheduled_at     |          | description      |
    | duration_minutes |          | milestones[]     |
    | status           |          | generated_by_ai  |
    | meeting_url      |          | approved_by_mentor|
    | agenda           |          | created_at       |
    | notes            |          +------------------+
    | action_items[]   |                   |
    | recording_url    |          +---------v--------+
    +------------------+          |   milestones     |
              |                   +------------------+
    +---------v--------+          | id (PK)          |
    |   reviews        |          | learning_path_id |
    +------------------+          | title            |
    | id (PK)          |          | description      |
    | session_id (FK)  |          | resources[]      |
    | reviewer_id (FK) |          | order            |
    | rating (1-5)     |          | status           |
    | comment          |          | completed_at     |
    | is_anonymous     |          +------------------+
    +------------------+

    +------------------+          +------------------+
    | code_submissions |          |    messages      |
    +------------------+          +------------------+
    | id (PK)          |          | id (PK)          |
    | mentorship_id(FK)|          | mentorship_id(FK)|
    | submitted_by(FK) |          | sender_id (FK)   |
    | title            |          | content          |
    | code_content     |          | sent_at          |
    | github_pr_url    |          | read_at          |
    | status           |          +------------------+
    | comments[]       |
    +------------------+
```

### 3.2 Key Indexes
```sql
CREATE INDEX idx_mentor_profiles_skills ON mentor_profiles USING GIN (skills);
CREATE INDEX idx_mentee_profiles_goals ON mentee_profiles USING GIN (learning_goals);
CREATE INDEX idx_mentorships_status ON mentorships (status);
CREATE INDEX idx_sessions_scheduled ON sessions (scheduled_at);
CREATE INDEX idx_messages_mentorship ON messages (mentorship_id, sent_at);
```

---

## 4. API Design

### 4.1 RESTful API Endpoints

#### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/login` | Login with credentials |
| GET | `/api/auth/github` | GitHub OAuth redirect |
| GET | `/api/auth/google` | Google OAuth redirect |
| POST | `/api/auth/logout` | End session |

#### Users & Profiles
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/me` | Get current user profile |
| PUT | `/api/users/me` | Update profile |
| GET | `/api/mentors` | List/search mentors (with filters) |
| GET | `/api/mentors/:id` | Get mentor profile |
| GET | `/api/mentees/:id` | Get mentee profile |

#### Matching
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/matching/recommend` | Get AI mentor recommendations |
| POST | `/api/matching/request` | Send mentorship request |
| PUT | `/api/matching/request/:id` | Accept/decline request |

#### Mentorships
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/mentorships` | List user's mentorships |
| GET | `/api/mentorships/:id` | Get mentorship details |
| PUT | `/api/mentorships/:id` | Update mentorship status |

#### Sessions
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/sessions` | Schedule a session |
| GET | `/api/sessions` | List user's sessions |
| GET | `/api/sessions/:id` | Get session details |
| PUT | `/api/sessions/:id` | Update session (notes, status) |
| POST | `/api/sessions/:id/review` | Submit post-session review |

#### Learning Paths
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/learning-paths/generate` | AI-generate learning path |
| GET | `/api/learning-paths/:id` | Get learning path |
| PUT | `/api/learning-paths/:id` | Mentor edits learning path |
| PUT | `/api/learning-paths/:id/milestones/:mid` | Update milestone status |

#### Code Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/code-reviews` | Submit code for review |
| GET | `/api/code-reviews/:id` | Get code review |
| POST | `/api/code-reviews/:id/comments` | Add inline comment |

#### Messages
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/messages/:mentorshipId` | Get conversation |
| POST | `/api/messages/:mentorshipId` | Send message |

### 4.2 AI Service Endpoints (Internal)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ai/match` | Compute mentor-mentee compatibility scores |
| POST | `/ai/learning-path` | Generate personalized learning path |
| POST | `/ai/code-review` | AI code review suggestions |
| POST | `/ai/progress-report` | Generate progress summary |

---

## 5. UI/UX Design

### 5.1 Key Pages & Wireframe Descriptions

#### Landing Page
- Hero section with value proposition
- How it works (3-step flow)
- Featured mentors carousel
- Testimonials
- CTA: "Find Your Mentor" / "Become a Mentor"

#### Mentee Dashboard
```
+------------------------------------------------------------------+
| Nav: Logo | Dashboard | Sessions | Learning Path | Messages | Profile |
+------------------------------------------------------------------+
|                                                                    |
|  +---------------------+  +------------------------------------+  |
|  | My Mentor            |  | Learning Path Progress             |  |
|  | [Avatar] John D.     |  | =========>-------  67%             |  |
|  | Next Session: Feb 15 |  | Current: React Fundamentals        |  |
|  | [Message] [Schedule] |  | Next: State Management              |  |
|  +---------------------+  +------------------------------------+  |
|                                                                    |
|  +---------------------+  +------------------------------------+  |
|  | Upcoming Sessions    |  | Skill Progression                  |  |
|  | - Feb 15: Code Review|  | JavaScript  ████████░░ 80%         |  |
|  | - Feb 22: Mock Intv  |  | React       ██████░░░░ 60%         |  |
|  | [View All]           |  | Node.js     ████░░░░░░ 40%         |  |
|  +---------------------+  +------------------------------------+  |
|                                                                    |
|  +-------------------------------------------------------------+  |
|  | Recent Action Items                                          |  |
|  | [ ] Complete React hooks exercise                            |  |
|  | [x] Read "Clean Code" Chapter 3                              |  |
|  | [ ] Refactor auth module PR                                  |  |
|  +-------------------------------------------------------------+  |
+------------------------------------------------------------------+
```

#### Mentor Dashboard
```
+------------------------------------------------------------------+
| Nav: Logo | Dashboard | Mentees | Sessions | Content | Profile    |
+------------------------------------------------------------------+
|                                                                    |
|  +------------------+  +------------------+  +------------------+ |
|  | Active Mentees: 5|  | Sessions This    |  | Avg Rating       | |
|  |                  |  | Month: 12        |  | 4.8 / 5.0        | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                    |
|  +-------------------------------------------------------------+  |
|  | My Mentees                                                   |  |
|  | [Avatar] Alice - React Track - 67% complete - Last: Feb 10  |  |
|  | [Avatar] Bob   - Python Track - 45% complete - Last: Feb 8  |  |
|  | [Avatar] Carol - DevOps Track - 30% complete - Last: Feb 5  |  |
|  +-------------------------------------------------------------+  |
|                                                                    |
|  +-------------------------------------------------------------+  |
|  | Pending Requests (2)                                         |  |
|  | [Avatar] Dave - Wants: Full-stack JS - [Accept] [Decline]   |  |
|  | [Avatar] Eve  - Wants: System Design - [Accept] [Decline]   |  |
|  +-------------------------------------------------------------+  |
+------------------------------------------------------------------+
```

### 5.2 Design System
- **Typography:** Inter (headings), JetBrains Mono (code)
- **Primary Color:** `#6366F1` (Indigo-500)
- **Secondary Color:** `#10B981` (Emerald-500)
- **Neutral Palette:** Slate scale
- **Border Radius:** 8px (cards), 6px (buttons), 4px (inputs)
- **Spacing:** 4px base unit (4, 8, 12, 16, 24, 32, 48, 64)

---

## 6. AI Matching Algorithm Design

### 6.1 Compatibility Score Computation

```
Score = w1 * SkillOverlap + w2 * AvailabilityMatch + w3 * TimezoneProximity
      + w4 * ExperienceGap + w5 * StyleCompatibility + w6 * MentorRating

Where:
  w1 = 0.30  (skill alignment is most important)
  w2 = 0.20  (scheduling feasibility)
  w3 = 0.15  (timezone within 3 hours preferred)
  w4 = 0.15  (mentor should be 3-10 years ahead)
  w5 = 0.10  (communication style match)
  w6 = 0.10  (historical rating)
```

### 6.2 Learning Path Generation
1. Input: mentee's current skills, target goals, available time per week.
2. LLM prompt constructs a structured curriculum with milestones.
3. Each milestone includes: topic, learning resources, practical project, estimated duration.
4. Mentor reviews and can modify before activation.

---

## 7. Security Design

| Concern | Mitigation |
|---------|-----------|
| Authentication | OAuth 2.0 + JWT with refresh tokens (15min access / 7d refresh) |
| Authorization | Role-based access control (RBAC): admin, mentor, mentee |
| API Security | Rate limiting (100 req/min per user), CORS whitelist, input validation (Zod) |
| Data Protection | AES-256 encryption at rest, TLS 1.3 in transit |
| Session Recording | Encrypted storage, access restricted to mentorship participants |
| Code Submissions | Sandboxed rendering, no execution on server, XSS sanitization |
| Secrets | Environment variables via AWS Secrets Manager; never in codebase |

---

## 8. Deployment Architecture

```
                    +------------------+
                    |   Vercel Edge    |
                    |   (Frontend)     |
                    +--------+---------+
                             |
                    +--------v---------+
                    |   AWS ALB        |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
    +---------v-------+           +---------v-------+
    |  ECS Fargate    |           |  ECS Fargate    |
    |  (Node.js API)  |           |  (Python AI)    |
    |  Auto-scaling   |           |  Auto-scaling   |
    +---------+-------+           +---------+-------+
              |                             |
    +---------v-------+           +---------v-------+
    |  RDS PostgreSQL |           |  ElastiCache    |
    |  (Multi-AZ)     |           |  (Redis)        |
    +-----------------+           +-----------------+
```

### 8.1 CI/CD Pipeline
1. **PR Created** -> Lint + Type Check + Unit Tests (GitHub Actions)
2. **PR Merged to `main`** -> Build + Integration Tests -> Deploy to Staging
3. **Release Tag** -> E2E Tests -> Deploy to Production
4. **Rollback** -> One-click revert via ECS deployment history

---

## 9. Monitoring & Observability

| Tool | Purpose |
|------|---------|
| Sentry | Frontend & backend error tracking with source maps |
| Datadog | APM, infrastructure metrics, custom dashboards |
| AWS CloudWatch | ECS container logs, RDS metrics |
| Uptime Robot | External uptime monitoring, status page |

### Key Metrics
- API latency (P50, P95, P99)
- Error rate by endpoint
- Active mentorships count
- Session completion rate
- AI matching acceptance rate
- User retention (7d, 30d, 90d)

---

## 10. Phase Roadmap

| Phase | Scope | Key Features |
|-------|-------|-------------|
| **Phase 1 (MVP)** | Core Platform | Auth, profiles, manual + AI matching, session scheduling, basic learning paths, messaging, code review |
| **Phase 2** | Monetization + Mobile | Stripe payments, native mobile apps, advanced analytics, session recording |
| **Phase 3** | Scale + Enterprise | Enterprise teams, certification, live collaborative IDE, Elasticsearch, multi-language |
