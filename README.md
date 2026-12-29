# NSCT Prep Platform

A **National Skill Competency Test (NSCT) 2027** preparation platform for BS Computing & IT students in Pakistan.

One **Next.js** project holds both the screens (frontend) and the server logic (backend). **Firebase** handles login, database, background jobs, and hosting. **Gemini** is the AI, and only the server (Cloud Functions) talks to it.

> **Disclaimer:** This is an independent preparation platform and is not officially affiliated with or endorsed by the Higher Education Commission (HEC) of Pakistan. All AI-graded prompt scores are practice estimates, not official HEC scores.

---

## Tech Stack

* **Framework:** Next.js 16 (App Router, TypeScript, Tailwind CSS, ESLint)
* **UI & Charts:** shadcn/ui, Recharts
* **Authentication:** Firebase Authentication (Google & Email link) with HTTP-only server session cookies
* **Database:** Cloud Firestore (all reads/writes go through the server Admin SDK; client Security Rules deny direct access)
* **Background Jobs & AI:** Firebase Cloud Functions v2 + Google Gemini API (`@google/genai`, `gemini-3.8-flash`)
* **Validation:** Zod
* **Hosting:** Firebase App Hosting (Blaze plan required for App Hosting and Cloud Functions — set budget alerts on day one)

---

## Folder Structure

```text
nsct-prep/
├── src/
│   ├── app/                          # Pages and API routes
│   │   ├── (marketing)/page.tsx      # Landing page
│   │   ├── (auth)/                   # login, signup, onboarding
│   │   ├── (student)/                # Student layout + dashboard, modules, attempts,
│   │   │                             # prompt-lab, feedback, mocks, leaderboard,
│   │   │                             # progress, revision, profile
│   │   ├── (admin)/admin/            # review, schedule
│   │   └── api/
│   │       ├── session/route.ts      # POST login cookie / DELETE logout
│   │       └── v1/.../route.ts       # Versioned backend API routes
│   ├── components/                   # Shared UI (ui/, layout/)
│   ├── features/                     # One folder per feature (auth, quiz, prompt-lab, mocks, progress)
│   │   └── <feature>/                # components/, api.ts, schema.ts
│   ├── server/                       # Server-only logic (import 'server-only')
│   │   ├── firebase-admin.ts, auth.ts, http.ts, limits.ts
│   │   └── services/                 # scoring.ts, leaderboard.ts, readiness.ts, prompts.ts
│   ├── lib/                          # firebase-client.ts, api-client.ts, login.ts
│   └── proxy.ts                      # Quick redirects (Next.js 16 equivalent of middleware.ts)
├── functions/src/                    # Background jobs and AI
│   ├── index.ts                      # Firestore trigger for grading
│   └── ai/                           # client.ts, grade-prompt.ts, judge.ts
├── scripts/                          # seed.ts, generate-mcqs.ts
├── tests/
├── firestore.rules                   # Denies direct client reads/writes
├── firestore.indexes.json
├── apphosting.yaml                   # Production App Hosting env vars
└── firebase.json
```

---

## Getting Started

### Prerequisites

* Node.js (current LTS) and Git
* A Firebase project upgraded to the **Blaze (pay-as-you-go)** plan with budget alerts configured
* **Authentication** enabled (Google and Email link)
* **Cloud Firestore** database created in the closest region to your users *(cannot be changed later)*

### 1. Install dependencies

```bash
cd nsct-prep
npm install
npm i -D firebase-tools
```

Install AI and validation packages inside the `functions` directory as well:

```bash
cd functions
npm i @google/genai zod
cd ..
```

### 2. Log in and initialize Firebase

```bash
npx firebase login
npx firebase init   # Firestore, Functions (TypeScript), App Hosting, Emulators
```

### 3. Configure local environment variables

Create `.env.local` in the project root *(never commit this file to Git)*:

```env
# Public Firebase web app config (from Firebase Console -> Project settings)
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

# Local server settings
GOOGLE_APPLICATION_CREDENTIALS=/full/path/outside-repo/dev-key.json
APP_ORIGIN=http://localhost:3000
```

> **Safety rule:** Firebase web settings are designed to be public; Security Rules protect your data. Keep the Gemini API key and any service account JSON file **outside** the repo and never prefix them with `NEXT_PUBLIC_`.

### 4. Set the Gemini secret for Cloud Functions

```bash
npx firebase functions:secrets:set GEMINI_API_KEY
```

### 5. Run locally

```bash
# Terminal 1: Start Firebase emulators (Auth, Firestore, Functions)
npx firebase emulators:start

# Terminal 2: Start Next.js dev server
npm run dev
```

Open <http://localhost:3000>.

---

## Firestore Collections & Security

All reads and writes go through the server via the **Firebase Admin SDK**. Direct client access is locked down in `firestore.rules`:

```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} { allow read, write: if false; }
  }
}
```

| Collection | Stores | Access |
| --- | --- | --- |
| `users/{uid}` | Name, programme, semester, role | Server |
| `users/{uid}/mastery` | Score per course | Server |
| `questions` | Question, options, tags, status | Server |
| `questionKeys` | Correct answers and rationales | Server only |
| `tests` | Mock times and question IDs | Server |
| `promptScenarios` | Practice scenarios | Server |
| `attempts/{testId_uid}` | Mock answers, deadline, score | Server |
| `submissions` | Prompt text, status, AI result | Server & Cloud Function |
| `leaderboards/{testId}/entries` | Alias, programme, score, time | Server |
| `dailyUsage/{uid_date}` | AI requests count (2/day limit) | Server |

---

## Backend API Routes

All endpoints live under `src/app/api/`, use the shared wrapper (`src/server/http.ts`) for auth/origin/error handling, validate inputs with **Zod**, and delegate business logic to `src/server/services/`.

| Method & Endpoint | File | Purpose |
| --- | --- | --- |
| `POST`, `DELETE /api/session` | `session/route.ts` | Create/delete HTTP-only session cookie |
| `GET`, `PATCH /api/v1/me` | `v1/me/route.ts` | Profile and programme |
| `GET /api/v1/modules` | `v1/modules/route.ts` | Module list |
| `GET /api/v1/modules/{id}` | `v1/modules/[id]/route.ts` | Study notes |
| `POST /api/v1/attempts` | `v1/attempts/route.ts` | Start quiz or mock |
| `PUT /api/v1/attempts/{id}/answers` | `v1/attempts/[id]/answers/route.ts` | Save answers |
| `POST /api/v1/attempts/{id}/submit` | `v1/attempts/[id]/submit/route.ts` | Score attempt |
| `POST /api/v1/prompts` | `v1/prompts/route.ts` | Queue prompt for AI grading (2/day limit) |
| `GET /api/v1/prompts/{id}` | `v1/prompts/[id]/route.ts` | Poll grading status & feedback (owner only) |
| `GET /api/v1/leaderboards/{testId}` | `v1/leaderboards/[testId]/route.ts` | Ranking |
| `GET`, `PATCH /api/v1/admin/questions` | `v1/admin/questions/route.ts` | Review questions (reviewer/admin) |

---

## AI Prompt Grading Flow (Module 5)

1. The student submits a prompt to `POST /api/v1/prompts`.
2. In a Firestore transaction, the server verifies login, input length, scenario existence, and the **2 prompts/day** quota (`dailyUsage`), then writes a `submissions` document with `status: "queued"`.
3. The `grade` Cloud Function (`onDocumentCreated` on `submissions/{id}`) calls **Gemini (`gemini-3.8-flash`)** using the official five-criterion rubric (C1–C5, weights: `20, 25, 25, 20, 10`).
4. The output is validated with **Zod**, weighted totals are computed server-side, and the document is updated to `status: "done"` with the feedback (or `"failed"` on error).
5. The frontend polls `GET /api/v1/prompts/{id}` every 3 seconds until complete (or after 2 minutes).

---

## Deployment

### Firestore & Cloud Functions

```bash
npx firebase deploy --only firestore,functions
```

### Next.js App Hosting

1. Connect your GitHub repository to **Firebase App Hosting** in the console.
2. Configure `apphosting.yaml` with `APP_ORIGIN` and the `NEXT_PUBLIC_FIREBASE_*` variables.
3. Add your live domain under **Authentication → Settings → Authorized domains**.
4. Each push to your connected branch deploys the web app automatically (Admin SDK credentials are provided automatically on App Hosting).

---

## Team Plan & Git Workflow

| Role | Owns |
| --- | --- |
| **Developer 1** | Design system and student pages (sidebar, dashboard, theme) |
| **Developer 2** | Firestore, Auth, Security Rules (collections and login) |
| **Developer 3** | Quiz, mocks, leaderboard (attempt and scoring flow) |
| **Developer 4** | AI, Cloud Functions, admin review (grader & calibration) |
| **Reviewers (2–4)** | Question accuracy and core course question bank |

### Milestones

* **28 Dec – 1 Jan:** Firebase setup, collections, login, layout
* **2 – 8 Jan:** Quiz, dashboard, prompt grader beta; launch MVP
* **9 – 17 Jan:** Weekend mocks, leaderboard, fixes
* **18 – 22 Jan:** Stabilize only; no new features from 20 Jan

### Git Rules

* Keep `main` always working. Use one branch per task (e.g., `feat/quiz-timer`).
* Every change goes through a Pull Request with at least one reviewer.
* Test locally with Firebase emulators before merging. Keep separate dev and live Firebase projects.
* A task is **done** when it works on mobile & desktop (with loading/empty/error states), checks permissions server-side, validates inputs with Zod, passes `npm run lint` and `npm run build`, and is reviewed.