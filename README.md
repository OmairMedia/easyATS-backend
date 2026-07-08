# ATS Resume Backend 🚀

The backend engine powering the **ATS Resume SaaS** ecosystem. It provides a secure, scalable, and high-performance GraphQL API designed to handle resume building, parsing, scoring, user authentication, and payment subscriptions.

---

## 🏗️ Architecture Overview

The backend is built as a **Node.js** application running a **GraphQL Yoga** server. It communicates with frontend applications via Apollo Client and coordinates operations across database, caching, and object storage layers.

```
                  ┌─────────────────────────────────────────┐
                  │              GraphQL Yoga               │
                  │          (api.ats-resume.io)            │
                  └────────────────────┬────────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌──────────────────┐          ┌──────────────────┐          ┌──────────────────┐
│    PostgreSQL    │          │      Redis       │          │    S3 Storage    │
│    (Supabase)    │          │    (Upstash)     │          │ (Cloudflare R2)  │
│  User & Resumes  │          │   Caching/Auth   │          │ Resume Uploads   │
└──────────────────┘          └──────────────────┘          └──────────────────┘
```

---

## 🛠️ Tech Stack & Services

- **Runtime:** Node.js (with Bun as the package runner)
- **API Framework:** GraphQL Yoga + Envelop (for custom plugins)
- **Database:** PostgreSQL hosted on **Supabase**
- **ORM:** Prisma or Drizzle ORM
- **Cache & Session Store:** Redis hosted on **Upstash**
- **File Storage:** S3-compatible bucket on **Cloudflare R2** (for resume PDFs, templates, and profile pictures)
- **Authentication:** JWT (JSON Web Tokens) with secure HTTP-only refresh token rotation
- **Billing/Payments:** **LemonSqueezy** API & webhooks for subscription management

---

## 📁 Suggested Directory Structure

```
backend/
├── prisma/                  # Database schema and migrations
│   └── schema.prisma
├── src/
│   ├── context.ts           # GraphQL context generator (DB client, Auth sessions)
│   ├── index.ts             # Application entrypoint (Server setup & listener)
│   ├── resolvers/           # GraphQL Resolvers split by domain
│   │   ├── auth.resolver.ts
│   │   ├── resume.resolver.ts
│   │   ├── check.resolver.ts
│   │   └── payment.resolver.ts
│   ├── schema/              # GraphQL type definitions (SDL)
│   │   ├── auth.graphql
│   │   ├── resume.graphql
│   │   ├── check.graphql
│   │   └── payment.graphql
│   ├── services/            # Business Logic & Core Integrations
│   │   ├── ats.service.ts   # Resume parsing, keyword extraction, and ATS scoring
│   │   ├── s3.service.ts    # Cloudflare R2 file uploads
│   │   └── lemon.service.ts # LemonSqueezy payment & webhook handler
│   └── utils/
│       └── auth.ts          # Password hashing, JWT signing/verifying
├── .env.example             # Template for environment configurations
├── package.json
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Prerequisites

Ensure you have **Bun** installed globally:

```bash
powershell -Command "irm https://bun.sh/install.ps1 | iex"
```

### 2. Configure Environment Variables

Create a `.env` file in the root of this folder:

```env
PORT=4000
NODE_ENV=development

# Database (Supabase)
DATABASE_URL="postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres"

# Redis (Upstash)
REDIS_URL="redis://default:[TOKEN]@..upstash.io:[PORT]"

# Object Storage (Cloudflare R2)
R2_ACCOUNT_ID="your-r2-account-id"
R2_ACCESS_KEY_ID="your-access-key"
R2_SECRET_ACCESS_KEY="your-secret-access-key"
R2_BUCKET_NAME="ats-resumes"

# Authentication
JWT_ACCESS_SECRET="your-super-secret-access-key"
JWT_REFRESH_SECRET="your-super-secret-refresh-key"

# Payments
LEMON_SQUEEZY_API_KEY="your-lemonsqueezy-api-key"
LEMON_SQUEEZY_WEBHOOK_SECRET="your-webhook-secret"
```

### 3. Install Dependencies

```bash
bun install
```

### 4. Running the Server

- **Development mode** (with auto-reload):
  ```bash
  bun run dev
  ```
- **Production Build & Run**:
  ```bash
  bun run build
  bun run start
  ```

---

## 🔑 Core API Features & Modules

### 🔐 Authentication (`auth.graphql`)

Handles user signup, login, password recovery, and secure sessions via HTTP-only Cookies.

- `signUp(input: SignUpInput!)` - Registers a new user.
- `signIn(input: SignInInput!)` - Issues JWT tokens.
- `refreshToken` - Rotates expired access tokens.
- `me` - Retrieves the authenticated user's profile.

### 📝 Resume Builder (`resume.graphql`)

Manages templates, user resume data, and custom styling configurations.

- `getResumes` - Lists all resumes owned by the user.
- `createResume(input: CreateResumeInput!)` - Initializes a new resume using a specific template.
- `updateResume(id: ID!, input: UpdateResumeInput!)` - Modifies resume fields, layouts, and styles.
- `deleteResume(id: ID!)` - Trashes a resume.

### 🤖 ATS Checker & Parser (`check.graphql`)

Runs the intelligent evaluation engine to score resumes against target job descriptions.

- `parseResume(file: Upload!)` - Parses PDF/DOCX to extract plaintext text structure.
- `checkATSScore(resumeId: ID!, jobDescription: String!)` - Compares resume contents with job descriptions and yields keyword recommendations, formatting scores, and general feedback.

### 💳 Payments & Subscriptions (`payment.graphql`)

Integrates billing features.

- `createCheckoutSession(planId: String!)` - Generates a checkout link for LemonSqueezy subscription upgrade.
- `getUserSubscription` - Returns active plans, renewal dates, and billing history.
