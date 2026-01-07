# TalentHub - Complete Framework & API Documentation

## 📋 Project Overview
**TalentHub** is a full-stack talent recruitment and job matching platform built with modern web technologies. It enables candidates to apply for jobs, recruiters to post positions, and admins to manage the system with AI-powered skill matching and career insights.

---

## 🏗️ Architecture Overview

### Tech Stack
```
Frontend: React 18.3 + TypeScript
Backend: Express.js 4.21 + Node.js
Database: PostgreSQL 16 + Drizzle ORM
Build Tools: Vite 5.4 + esbuild
Styling: Tailwind CSS 3.4 + Radix UI
State Management: TanStack React Query 5.6 + Context API
Authentication: Passport.js + Session-based (memorystore)
AI Services: Google Gemini, Groq, OpenAI APIs
```

---

## 🎯 Framework Details

### Backend Framework Stack

#### 1. **Express.js** (Web Framework)
- REST API server on port 5000
- Middleware for logging, JSON parsing, URL encoding
- Session management with express-session
- Error handling with centralized error middleware

#### 2. **Database Layer (Drizzle ORM)**
- PostgreSQL driver: `pg` (v8.16)
- Type-safe SQL queries with Drizzle ORM (v0.39)
- Schema validation with `drizzle-zod` and Zod
- Migrations: `drizzle-kit` (v0.31)
- Connection pooling via PostgreSQL connection

#### 3. **Authentication (Passport.js)**
- Local strategy: username/password authentication
- Session-based authentication
- OpenID Connect client for OAuth integration
- Role-based access control (RBAC):
  - **Candidate**: Job seekers
  - **Recruiter**: Job posters
  - **Admin**: System administrators

#### 4. **File Upload & Processing**
- **Multer** (v2.0): File upload middleware
- **Resume Processing**:
  - PDF parsing: `pdf-parse` (v1.1)
  - Word document: `mammoth` (v1.11)
  - Custom resume parser service
- **PDF Generation**: `pdfkit` (v0.17)

#### 5. **AI Integration Services**
Three AI providers configured (system uses first available):

**Option 1: Groq API** (Recommended - FREE)
- SDK: `groq-sdk` (v0.37)
- 14,400 requests/day limit
- Used for: Chat, skill recommendations, interview questions

**Option 2: Google Gemini**
- SDK: `@google/generative-ai` (v0.24)
- Free tier with quota limits
- Used for: Skill analysis, career paths, market demand analysis

**Option 3: OpenAI**
- SDK: `openai` (v6.9)
- Paid API (~$0.01 per request)
- Used for: High-quality skill analysis

#### 6. **Real-time Communication**
- **WebSocket** (ws v8.18): Real-time chat functionality
- Integrated with Express HTTP server

### Frontend Framework Stack

#### 1. **React 18.3** (UI Framework)
- Functional components with hooks
- Context API for global state
- TypeScript for type safety

#### 2. **Styling**
- **Tailwind CSS 3.4**: Utility-first CSS framework
- **Radix UI**: Headless component library (30+ components)
- **Framer Motion**: Animation library
- **Lucide React**: Icon library (453+ icons)

#### 3. **Form Management**
- **React Hook Form** (v7.55): Efficient form handling
- **@hookform/resolvers**: Zod integration for validation

#### 4. **Data Fetching & Caching**
- **TanStack React Query** (v5.60): Server state management
- **axios**: HTTP client (via api.ts wrapper)
- Automatic caching, refetching, and background updates

#### 5. **Routing**
- **Wouter** (v3.3): Lightweight client-side router
- Protected routes with role-based access control

#### 6. **Additional UI Libraries**
- **Embla Carousel**: Image carousel
- **React Day Picker**: Calendar widget
- **cmdk**: Command palette/search
- **Vaul**: Drawer component
- **Next Themes**: Dark mode support

---

## 📊 Database Schema

### Core Tables

#### 1. **users** (Authentication)
```typescript
{
  id: UUID (primary key)
  username: string (unique)
  password: string (hashed)
  email: string
  phone: string
  role: "candidate" | "recruiter" | "admin"
  createdAt: timestamp
  updatedAt: timestamp
}
```

#### 2. **candidates** (Candidate Profiles)
```typescript
{
  id: UUID
  userId: UUID (FK)
  firstName: string
  lastName: string
  bio: text
  location: string
  skills: string[] (array of skill tags)
  yearsOfExperience: integer
  experienceDetails: JSON (array of work history)
  educationDetails: JSON
  certificationsDetails: JSON
  projectsDetails: JSON
  languagesDetails: JSON
  volunteerDetails: JSON
  awardsDetails: JSON
  publicationsDetails: JSON
  coursesDetails: JSON
  resume_url: string
  headline: string
  expectedSalary: string
  availability: string
  jobSearchStatus: "available" | "selected" | "not_available"
  createdAt: timestamp
  updatedAt: timestamp
}
```

#### 3. **jobs** (Job Postings)
```typescript
{
  id: UUID
  recruiterId: UUID (FK to users)
  title: string
  description: text
  requiredSkills: string[] (array)
  mustHaveSkills: string[] (critical skills - higher weight)
  location: string
  salary_min: integer
  salary_max: integer
  jobType: "full-time" | "part-time" | "contract" | "remote"
  externalUrl: string
  linkedinUrl: string
  isActive: boolean
  createdAt: timestamp
  updatedAt: timestamp
}
```

#### 4. **applications** (Job Applications)
```typescript
{
  id: UUID
  candidateId: UUID (FK)
  jobId: UUID (FK)
  status: "applied" | "viewed" | "shortlisted" | "interview" | "rejected" | "offered"
  matchScore: integer (0-100)
  coverLetter: text
  appliedAt: timestamp
  updatedAt: timestamp
}
```

#### 5. **savedJobs** (Bookmarked Jobs)
```typescript
{
  id: UUID
  candidateId: UUID (FK)
  jobId: UUID (FK)
  savedAt: timestamp
}
```

#### 6. **interviewQuestions** (AI-Generated Questions)
```typescript
{
  id: UUID
  jobId: UUID (FK)
  question: text
  category: "technical" | "behavioral" | "situational"
  difficulty: "easy" | "medium" | "hard"
  createdAt: timestamp
}
```

#### 7. **contactRequests** (Recruiter-Candidate Requests)
```typescript
{
  id: UUID
  recruiterId: UUID (FK)
  candidateId: UUID (FK)
  status: "pending" | "approved" | "rejected"
  message: text
  jobId: UUID (optional)
  createdAt: timestamp
  updatedAt: timestamp
}
```

---

## 🔌 REST API Endpoints

### Authentication (No Auth Required)
```
POST   /api/auth/register          - Register new user
POST   /api/auth/login             - Login user
GET    /api/auth/me                - Get current user
POST   /api/auth/logout            - Logout user
```

### Health Check
```
GET    /api/health/db              - Check database connection
```

### Chat & AI Services (Optional Auth)
```
POST   /api/chat                   - AI chatbot (context-aware)
```

### Skill Analysis (Gemini API)
```
POST   /api/recommendations/skills - Get skill recommendations
POST   /api/skills/market-demand   - Analyze market demand for skills
POST   /api/skills/career-paths    - Suggest career paths
POST   /api/skills/gap-analysis    - Analyze skill gaps
GET    /api/skills/ai-status       - Check AI service status
```

### Matching & Scoring
```
POST   /api/match/score            - Calculate job-candidate match score
```

### Interview Generation
```
POST   /api/interview/generate     - Generate interview questions for job
```

### Job Management (Recruiter)
```
POST   /api/jobs                   - Create job posting (Recruiter only)
GET    /api/jobs                   - List all active jobs
GET    /api/jobs/:id               - Get job details
PUT    /api/jobs/:id               - Update job (Owner only)
DELETE /api/jobs/:id               - Delete job (Owner only)
```

### Candidate Management
```
GET    /api/candidates             - Get all candidates (Auth required)
POST   /api/candidates             - Create candidate profile
GET    /api/candidates/me          - Get current user's candidate profile
PUT    /api/candidates/me          - Update current user's profile
GET    /api/candidates/:id         - Get specific candidate
PUT    /api/candidates/:id         - Update candidate (Owner/Admin)
```

### Resume Handling
```
POST   /api/candidates/resume      - Upload resume (multipart/form-data)
GET    /api/candidates/resume/:filename - Download resume
GET    /api/candidates/cv/download - Generate & download CV as PDF
DELETE /api/candidates/resume      - Delete resume
```

### Job Applications
```
POST   /api/applications           - Apply to job
GET    /api/applications/me        - Get current user's applications
GET    /api/jobs/:jobId/applications - Get job's applications (Recruiter)
PUT    /api/applications/:id/status - Update application status
DELETE /api/applications/:id       - Withdraw application
```

### Saved Jobs
```
POST   /api/saved-jobs             - Save job for later
GET    /api/saved-jobs/me          - Get user's saved jobs
DELETE /api/saved-jobs/:jobId      - Unsave job
```

### Availability Calendar
```
POST   /api/availability           - Update candidate availability
```

### Contact Requests (Recruiter → Candidate)
```
POST   /api/contact-requests       - Send contact request to candidate
GET    /api/contact-requests/candidate - Get requests received by candidate
GET    /api/contact-requests/recruiter - Get requests sent by recruiter
PUT    /api/contact-requests/:id/respond - Approve/reject request
GET    /api/contact-requests/check/:candidateId - Check request status
```

### Admin Dashboard
```
GET    /api/admin/users            - Get all users (Admin only)
PUT    /api/admin/users/:id        - Update user (Admin only)
DELETE /api/admin/users/:id        - Delete user (Admin only)
GET    /api/admin/applications     - Get all applications (Admin only)
GET    /api/admin/stats            - Get platform statistics (Admin only)
```

---

## 🔒 Authentication & Authorization

### Session Management
- Express session with memory store
- Session timeout: 24 hours (86400000ms)
- Secure cookies with MAX_AGE
- CSRF protection via raw body capture

### Role-Based Access Control (RBAC)
```typescript
// Middleware: requireAuth - Any authenticated user
// Middleware: requireRole(["recruiter"]) - Specific roles only
// Middleware: attachUser - Optional user attachment
```

### User Roles
1. **Candidate**: Apply for jobs, save jobs, view profile
2. **Recruiter**: Post jobs, view applications, contact candidates
3. **Admin**: Manage users, view analytics, system controls

---

## 🤖 AI & ML Services

### Service 1: Chatbot (routes.ts lines 53-221)
- Context-aware responses based on user role
- Rate limiting: 10 messages/minute
- User context includes:
  - Profile completion %
  - Application statistics
  - Active jobs/applications count
- Integration: Groq/OpenAI/Gemini

### Service 2: Skill Matching (routes.ts lines 311-643)
- Calculates skill match score (0-100)
- Weighs "must-have" skills higher
- Considers skill level descriptions
- Returns detailed match breakdown

### Service 3: Interview Question Generation (routes.ts lines 644-791)
- AI generates 10 questions per job
- Categories: Technical, Behavioral, Situational
- Difficulty levels: Easy, Medium, Hard
- Cached in database

### Service 4: Skill Recommendations (routes.ts lines 792-890)
- Uses Gemini API
- Analyzes candidate skills vs job market
- Suggests career progression paths
- Analyzes market demand trends
- Performs skill gap analysis

---

## 🛠️ Server Configuration

### Environment Variables
```env
# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/talenthub

# Server
PORT=5000
NODE_ENV=development|production
SESSION_SECRET=your-secret-key

# AI Services (choose one or configure all)
GROQ_API_KEY=gsk_...
GEMINI_API_KEY=AIzaSy...
OPENAI_API_KEY=sk-...
```

### NPM Scripts
```bash
npm run dev           # Start dev server with tsx
npm run dev:win       # Windows dev server
npm run build         # Build for production
npm start             # Start production server
npm run check         # TypeScript type checking
npm run db:push       # Push schema to database
npm run create-admin  # Create admin user
```

---

## 📁 Project Structure

```
TalentHubDoc/
├── client/
│   ├── src/
│   │   ├── components/      # React UI components
│   │   ├── pages/           # Page components
│   │   ├── hooks/           # Custom hooks
│   │   ├── lib/             # Utilities
│   │   ├── contexts/        # Context providers
│   │   └── App.tsx
│   ├── index.html
│   └── public/
├── server/
│   ├── routes.ts            # API route definitions
│   ├── index.ts             # Server initialization
│   ├── db.ts                # Database connection
│   ├── auth.ts              # Authentication middleware
│   ├── upload.ts            # File upload handling
│   ├── storage.ts           # Database queries
│   ├── chatbot/             # AI chatbot system prompts
│   └── services/            # AI services
├── shared/
│   └── schema.ts            # Database schema (Drizzle)
├── migrations/              # Database migrations
├── script/                  # Build & utility scripts
├── uploads/                 # Resume storage
├── package.json
├── tsconfig.json
├── vite.config.ts
└── drizzle.config.ts
```

---

## 🚀 Deployment Considerations

### Production Build
```bash
npm run build          # Creates dist/index.cjs + dist/public/
npm start              # Starts production server
```

### Database Setup
```bash
npm run db:push        # Apply migrations to database
npm run create-admin   # Initialize admin user
```

### Environment Setup
- Set `NODE_ENV=production`
- Use PostgreSQL database (not in-memory)
- Configure at least one AI service
- Set strong `SESSION_SECRET`

---

## 📈 Key Features Enabled by Framework

| Feature | Technology |
|---------|-----------|
| Real-time Chat | Express + WebSocket + Groq/OpenAI |
| Job Matching | Drizzle ORM + Gemini API |
| Resume Parsing | Multer + pdf-parse + mammoth |
| Rich UI | React + Radix UI + Tailwind |
| Type Safety | TypeScript + Zod + Drizzle |
| Form Validation | React Hook Form + Zod |
| State Management | React Query + Context API |
| Authentication | Passport.js + express-session |
| PDF Generation | PDFKit |

---

## 🔄 Data Flow

### Job Application Flow
1. **Candidate** visits job listing (GET /api/jobs/:id)
2. **Candidate** applies (POST /api/applications)
3. **System** calculates match score (AI)
4. **Recruiter** reviews applications (GET /api/jobs/:jobId/applications)
5. **Recruiter** updates status (PUT /api/applications/:id/status)
6. **Candidate** receives notifications

### AI Enhancement Flow
1. Candidate uploads resume (POST /api/candidates/resume)
2. System parses resume (pdf-parse/mammoth)
3. AI extracts skills (Gemini)
4. System generates recommendations (Gemini)
5. Interview questions generated (Groq/OpenAI)

---

## 🔐 Security Features

- **Password Hashing**: Via Passport local strategy
- **Session Security**: HttpOnly cookies, session rotation
- **CORS**: Configured via Express middleware
- **Rate Limiting**: Chat endpoint (10 req/min)
- **SQL Injection Prevention**: Parameterized queries (Drizzle ORM)
- **Role-Based Access Control**: Middleware enforcement
- **File Upload Validation**: Multer with restrictions

---

## 📚 Key Dependencies

**Backend Critical**:
- express, pg, drizzle-orm, zod, passport
- groq-sdk, @google/generative-ai, openai
- express-session, multer, pdf-parse

**Frontend Critical**:
- react, react-dom, react-hook-form
- @tanstack/react-query, wouter
- @radix-ui/*, tailwindcss, lucide-react

**DevTools**:
- TypeScript, Vite, esbuild, tsx
- drizzle-kit, tailwindcss

---

## 🎓 Learning Resources

- **Drizzle ORM**: Type-safe database queries
- **Radix UI**: Accessible component patterns
- **React Query**: Advanced data fetching
- **Zod**: Runtime schema validation
- **Groq API**: Low-latency LLM inference

---

## ✅ Current Status

✓ Full REST API implemented  
✓ Database schema with migrations  
✓ AI services integrated (Groq/Gemini/OpenAI)  
✓ Resume parsing and CV generation  
✓ Real-time chatbot  
✓ Role-based access control  
✓ TypeScript throughout  
✓ Production-ready build process  

**Server**: Running on http://localhost:5000  
**Database**: PostgreSQL connected ✓  
**AI Services**: Configured ✓
