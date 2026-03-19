# NeverGone Admin — Complete Repository Documentation

> **Repository:** `NevergoneAI/nevergone-admin`
> **Stack:** Next.js (App Router) · TypeScript · Bun · Kysely · PostgreSQL (Supabase) · `sury` validation · `jose` JWE · Google SSO
> **Purpose:** Secure internal admin portal for managing AI system prompts, monitoring Journey Control Plane data, and providing audit visibility into prompt lifecycle changes.

---

## Table of Contents

1. [Project Structure Overview](#1-project-structure-overview)
2. [Root Configuration & Middleware](#2-root-configuration--middleware)
3. [lib/ — Shared Infrastructure](#3-lib--shared-infrastructure)
4. [features/ — Domain Modules](#4-features--domain-modules)
5. [app/ — Next.js Pages & Components](#5-app--nextjs-pages--components)
6. [Key Strategies & Architecture Patterns](#6-key-strategies--architecture-patterns)
7. [Database Schema (Type Reference)](#7-database-schema-type-reference)
8. [Testing Inventory](#8-testing-inventory)
9. [Environment Variables Reference](#9-environment-variables-reference)
10. [CI/CD & Deployment](#10-cicd--deployment)
11. [Local Development Setup](#11-local-development-setup)
12. [Common Gotchas & Troubleshooting](#12-common-gotchas--troubleshooting)

---

## 1. Project Structure Overview

```
nevergone-admin/
├── middleware.ts                   # Route auth guard (JWE session verification)
├── middleware.test.ts              # Tests for route-level authentication
├── lib/
│   ├── db/
│   │   ├── db.ts                   # Kysely PostgreSQL client singleton
│   │   └── types.d.ts              # Auto-generated Kysely DB schema types
│   └── env/
│       ├── client.env.ts           # Public env validation (Google OAuth)
│       └── server.env.ts           # Secret env validation (DB URL, session secret)
├── features/
│   ├── auth/
│   │   ├── actions/auth.actions.ts # Server Actions: login, logout, getAuthStatus
│   │   ├── components/             # GoogleSignInButton, LogoutButton
│   │   ├── services/               # google-verify.service.ts, session.service.ts
│   │   └── types/auth.types.ts     # GoogleTokenPayload, AdminInfo
│   └── admins/
│       └── actions/admins.actions.ts # resolveActorNames
├── app/
│   ├── layout.tsx                  # Root layout (fonts, Toaster)
│   ├── (auth)/login/page.tsx       # Login page (Google One Tap)
│   ├── components/                 # Reusable UI: BackButton, NavLinks, PromptBody, SetActiveButton
│   ├── lib/
│   │   ├── constants.ts            # Prompt types, labels, variable configs, VAR_METADATA
│   │   └── utils.ts                # formatDate, formatShortDate
│   └── dashboard/
│       ├── layout.tsx              # Sidebar + top bar layout
│       ├── page.tsx                # Command Center landing page
│       ├── prompts/                # Prompt Library: list, detail, create
│       ├── active-prompts/         # Live production prompts view
│       ├── logs/                   # Prompt audit log history
│       └── journey/
│           ├── shared-schemas.ts   # numericField, checkRedaction, forbiddenFields
│           ├── schema.ts           # journeyProfileSchema, milestoneStatusSchema, journeyObservationSchema
│           ├── trace-schema.ts     # classifierTraceSchema, evidenceExcerptSchema, ClassifierTrace
│           └── users/[id]/
│               ├── page.tsx        # Tenant journey detail (milestones grid)
│               ├── actions.ts      # getJourneyTracesAction (Server Action)
│               ├── TraceTrigger.tsx# Client component: opens trace dialog via portal
│               └── TraceView.tsx   # Client component: full AI decision trace modal
```

---

## 2. Root Configuration & Middleware

### `middleware.ts`

**Purpose:** Route-level authentication guard using JWE (JSON Web Encryption) session cookies.

| Export | Type | Description |
|--------|------|-------------|
| `middleware` | `async function(request: NextRequest): Promise<NextResponse>` | Main middleware function. Reads the `nevergone_admin_session` cookie, decrypts it with AES-256-GCM, and enforces redirect rules. |
| `config` | `const` (Next.js matcher config) | Matches all routes except static assets (`_next/static`, `_next/image`, favicon, images). |

### Auth Authentication Flow (Mermaid)

```mermaid
sequenceDiagram
    participant User
    participant GSI as Google GSI (Client)
    participant Server as Next.js Server Action
    participant GJWKS as Google JWKS
    participant DB as PostgreSQL
    participant Session as JWE Cookie

    User->>GSI: Click "Sign in with Google"
    GSI->>Server: loginWithGoogle(idToken)
    Server->>GJWKS: Fetch Public Keys (Lazy/Cached)
    GJWKS-->>Server: Return Public Keys
    Server->>Server: Verify Token (Issuer, Aud, Domain)
    Server->>DB: Lookup/Provision Admin
    DB-->>Server: Admin Records
    Server->>Server: Generate JWE (A256GCM, 24h)
    Server->>Session: Set "nevergone_admin_session"
    Server-->>User: Redirect to /dashboard
```

**Logic:**
- `isAuthenticated(request)` — decrypts session cookie via `jose.jwtDecrypt`. Returns `true` only if valid, unexpired token present.
- `getSessionSecret()` — reads `SESSION_SECRET` from env (throws if missing).
- `getKey()` — decodes `SESSION_SECRET` from base64 to `Uint8Array`.
- **Authenticated user** accessing `/login` or `/` → redirect to `/dashboard`.
- **Unauthenticated user** accessing any protected path → redirect to `/login`.

**Security Notes:**
- Uses `dir` algorithm with `A256GCM` encryption (direct encryption, not HMAC signing — payload fully encrypted).
- Cookie name constant: `"nevergone_admin_session"`.

```typescript
export async function middleware(request: NextRequest) { ... }
export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|...)$).*)'] }
```

---

## 3. lib/ — Shared Infrastructure

### `lib/db/db.ts`

**Purpose:** Singleton Kysely PostgreSQL client. Server-only (enforced via `import "server-only"`).

| Export | Type | Description |
|--------|------|-------------|
| `Client` | `type` → `Kysely<DB>` | Type alias for the strongly-typed Kysely client. |
| `getClient()` | `function(): Client` | Returns the singleton Kysely instance connected to PostgreSQL via a connection pool. |

**Notes:**
- Uses a `Pool` from `pg` with `max: 1` connection (single-connection pool).
- Database URL is fetched via `getDbEnv()` at module initialization time (top-level await).
- Typed against the `DB` interface from `lib/db/types.d.ts`.

```typescript
export type Client = Kysely<DB>;
export function getClient(): Client { return client; }
```

---

### `lib/db/types.d.ts`

**Purpose:** Auto-generated Kysely type definitions from database schema (via `kysely-codegen`). Defines all database table interfaces.

| Export | Kind | Description |
|--------|------|-------------|
| `DB` | `interface` | Root database map: binds table names to their interface types. |
| `ActivePrompts` | `interface` | `active_prompts` table: `actor`, `prompt_id`, `prompt_type`, `updated_at`. |
| `AdminGoogleSsoAccounts` | `interface` | SSO accounts for admin users: `google_sub`, `google_email`, `admin_user_id`. |
| `AdminUsers` | `interface` | Admin user records: `email`, `role`, `is_active`, `first_name`, `last_name`. |
| `Prompts` | `interface` | Versioned prompt records: `prompt_type`, `prompt_body`, `version_number`, `actor`. |
| `PromptAuditLogs` | `interface` | Audit trail: `prompt_type`, `actor`, `current_prompt_id`, `previous_prompt_id`, `changed_at`. |
| `JourneyClassifierAuditLogs` | `interface` | AI classifier run logs: `classifier_name`, `classifier_stage`, `decision_outcome` (JSON), `input_payload` (JSON). |
| `JourneyMilestoneStatus` | `interface` | Per-tenant milestone tracking: `milestone_key`, `status`, `confidence`, `evidence_count`. |
| `JourneyProfiles` | `interface` | Aggregate journey progress per tenant: `progress_percent`, `completed_milestones_count`, `total_milestones`. |
| `ChatMessages` | `interface` | Chat message records with token usage. |
| `ChatSessions` | `interface` | Chat session records with provider info. |
| `MemoryEvents` | `interface` | Memory event records with `importance_score`, `kind`, `event_type`. |
| `MemorySummaries` | `interface` | Memory summary records. |
| `PromptType` | `type` enum | `"classifyMemory" \| "initiateConversationPrompt" \| "introductionPrompt" \| "summarizeMemory"` |
| `Generated<T>` | `type` | Utility: marks DB-generated columns (auto-populated if omitted on insert). |
| `Timestamp` | `type` | Column type accepting `Date \| string`. |
| `Json` / `JsonValue` | `type` | JSON column type union. |

---

### `lib/env/server.env.ts`

**Purpose:** Validated server-side environment access. Server-only.

| Export | Type | Signature | Description |
|--------|------|-----------|-------------|
| `getDbEnv` | `async function` | `(): Promise<{ DATABASE_URL: string }>` | Validates and returns the database connection string. |
| `getSessionEnv` | `async function` | `(): Promise<{ SESSION_SECRET: string }>` | Validates and returns the session encryption secret. |
| `DbEnv` | `type` | `Awaited<ReturnType<typeof getDbEnv>>` | Inferred type alias. |
| `SessionEnv` | `type` | `Awaited<ReturnType<typeof getSessionEnv>>` | Inferred type alias. |

**Notes:** Uses `sury` for runtime validation. Throws if required env vars are missing.

---

### `lib/env/client.env.ts`

**Purpose:** Validated public (client-safe) environment access.

| Export | Type | Signature | Description |
|--------|------|-----------|-------------|
| `getClientEnv` | `function` | `(): { NEXT_PUBLIC_GOOGLE_CLIENT_ID: string, NEXT_PUBLIC_GOOGLE_ALLOWED_DOMAIN: string, NODE_ENV: string }` | Returns validated public env values. Safe for use in browser code. |
| `ClientEnv` | `type` | `ReturnType<typeof getClientEnv>` | Inferred type alias. |

---

## 4. features/ — Domain Modules

### `features/auth/types/auth.types.ts`

| Export | Kind | Fields | Description |
|--------|------|--------|-------------|
| `GoogleTokenPayload` | `interface` | `sub`, `email`, `email_verified`, `hd?`, `name?`, `given_name?`, `family_name?` | Decoded Google ID token payload. |
| `AdminInfo` | `interface` | `id`, `email`, `role` | Lightweight admin identity. |

---

### `features/auth/services/session.service.ts`

**Purpose:** JWE-based session management via HTTP-only cookies. Server-only.

| Export | Type | Signature | Description |
|--------|------|-----------|-------------|
| `SessionData` | `interface` | `{ adminId: string; email: string; role: string }` | Shape of session payload. |
| `createSession` | `async function` | `(data: SessionData): Promise<void>` | Creates a JWE token (A256GCM, 24h TTL) and sets an HTTP-only cookie. Secure flag enabled in non-development. |
| `destroySession` | `async function` | `(): Promise<void>` | Deletes the session cookie. |
| `getSession` | `async function` | `(): Promise<SessionData \| null>` | Reads and decrypts the session cookie. Returns `null` on failure or missing cookie. |

**Constants:** Cookie name `"nevergone_admin_session"`, TTL `86400` seconds (24h).

---

### `features/auth/services/google-verify.service.ts`

**Purpose:** Verifies Google ID tokens (OIDC / GSI credential). Server-only.

| Export | Type | Signature | Description |
|--------|------|-----------|-------------|
| `verifyGoogleIdToken` | `async function` | `(idToken: string): Promise<GoogleTokenPayload>` | Validates issuer, audience, and hosted domain (hd). Fetches Google JWKS lazily and caches the `RemoteJWKSet`. Throws on invalid domain or unverified email. |

**Notes:**
- JWKS URL: `https://www.googleapis.com/oauth2/v3/certs`
- Issuer: `https://accounts.google.com`
- Enforces `hd` (hosted domain) restriction against `NEXT_PUBLIC_GOOGLE_ALLOWED_DOMAIN`.

---

### `features/auth/actions/auth.actions.ts`

**Purpose:** Next.js Server Actions for authentication. `"use server"` module.

| Export | Type | Signature | Returns | Description |
|--------|------|-----------|---------|-------------|
| `loginWithGoogle` | `async function` | `(credential: string)` | `{ success: true } \| { success: false, error: string }` | Full Google SSO login flow: verifies token, looks up/provisions admin in DB, creates JWE session. Auto-provisions first-time users. Updates `last_login_at` for existing users. Checks `is_active` before admitting. |
| `logout` | `async function` | `()` | `{ success: true } \| { success: false, error: string }` | Destroys the session cookie. |
| `getAuthStatus` | `async function` | `()` | `{ authenticated: false } \| { authenticated: true, admin: AdminInfo }` | Returns current auth state from session. |

**Notes:** `loginWithGoogle` uses a Kysely transaction that verifies the admin account exists in `admin_users` at the time of session creation to guard against race conditions.

---

### `features/auth/components/GoogleSignInButton.tsx`

**Purpose:** Client component that renders the Google One Tap / GSI button.

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `GoogleSignInButton` | React component | `onSuccess?: () => void; onError?: (error: string) => void` | Loads the Google GSI script lazily, initializes with client ID and hosted domain, renders the sign-in button. On credential response, calls `loginWithGoogle` Server Action and navigates to `/dashboard`. |
| `GsiButtonConfiguration` | `interface` | — | GSI button config options: `type`, `theme`, `size`, `text`, `shape`, `logo_alignment`, `width`. |

---

### `features/auth/components/LogoutButton.tsx`

**Purpose:** Client component for logging out.

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `LogoutButton` | React component | (none) | Calls `logout()` Server Action on click, shows loading spinner, redirects to `/login` on success. |

---

### `features/admins/actions/admins.actions.ts`

**Purpose:** Admin user utility Server Actions. `"use server"` module.

| Export | Type | Signature | Returns | Description |
|--------|------|-----------|---------|-------------|
| `resolveActorNames` | `async function` | `(actorIds: string[]): Promise<Record<string, string>>` | `{ [id]: "First Last" \| id }` | Batch-resolves admin UUIDs to display names from `admin_users`. Falls back to raw ID for deleted or unfound users. Deduplicates input IDs. |

---

## 5. app/ — Next.js Pages & Components

### `app/lib/constants.ts`

| Export | Type | Description |
|--------|------|-------------|
| `PROMPT_TYPES` | `const` object | Maps readable keys to DB enum values: `INTRODUCTION`, `INITIATE_CONVERSATION`, `CLASSIFY_MEMORY`, `SUMMARIZE_MEMORY`. |
| `ALL_PROMPT_TYPES` | `const` array | `Object.values(PROMPT_TYPES)` — all 4 prompt type strings. |
| `PROMPT_TYPE_LABELS` | `const Record<string, string>` | Human-readable labels for each prompt type (used in UI). |
| `PROMPT_VARIABLE_CONFIG` | `const Record<string, { required: string[]; optional: string[] }>` | Per-prompt-type required and optional template variables. Used for validation in `promptSchema`. |
| `VAR_METADATA` | `const Record<string, { label, desc, example }>` | Rich metadata for each template variable: label, description, usage example. Used in the Create form UI. |

---

### `app/lib/utils.ts`

| Export | Type | Signature | Description |
|--------|------|-----------|-------------|
| `formatDate` | `function` | `(date: string \| Date, includeTime?: boolean): string` | Formats a date as "Month DD, YYYY" (optionally with time). Uses `en-US` locale. |
| `formatShortDate` | `function` | `(date: string \| Date): string` | Formats as "Mon DD, YYYY" (abbreviated month). |

---

### `app/layout.tsx`

| Export | Type | Description |
|--------|------|-------------|
| `metadata` | `const Metadata` | SEO metadata: title `"NeverGone Admin"`, description `"Secure admin portal for NeverGone operations."` |
| `RootLayout` | Default export (React component) | Root layout. Wraps children with Geist/Geist Mono fonts, injects `<Toaster>` from `sonner` (top-right, rich colors). |

---

### `app/components/NavLinks.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `NavLinks` (default) | Client component | (none) | Renders sidebar navigation links with active state detection via `usePathname`. Items: Prompts, Active Prompts, Audit Logs, Journey. |

---

### `app/components/BackButton.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `BackButton` (default) | Client component | (none) | Calls `router.back()` on click. Renders an arrow-left icon with animated hover effect. |

---

### `app/components/PromptBody.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `PromptBody` (default) | Server component | `{ body: string }` | Renders prompt text with syntax highlighting: splits on `{{variable}}` patterns and wraps them in styled `<span>` elements (orange color, monospace). |

---

### `app/components/SetActiveButton.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `SetActiveButton` (default) | Client component | `{ promptId: string; promptType: string; isActive: boolean }` | Calls `setActivePrompt()` Server Action via `useTransition`. Shows success/error toasts (sonner). Hidden when `isActive` is true. |

---

### `app/(auth)/login/page.tsx`

**Route:** `/login`

| Export | Type | Description |
|--------|------|-------------|
| `LoginPage` (default) | Client component | Login UI with two-column layout: branding on left, Google Sign-In on right. Shows allowed domain restriction. Error messages rendered inline on sign-in failure. Reads allowed domain from `getClientEnv()`. |

---

### `app/dashboard/page.tsx`

**Route:** `/dashboard`

| Export | Type | Description |
|--------|------|-------------|
| `DashboardPage` (default) | Async Server component | "Command Center" landing page. Calls `getSession()`, redirects to `/login` if no session. Renders feature cards (Prompt Library, Active Prompts, Audit Logs) and session info (email, role, adminId). |

---

### `app/dashboard/layout.tsx`

| Export | Type | Description |
|--------|------|-------------|
| `DashboardLayout` (default) | Server component | Dashboard shell: fixed left sidebar (logo, nav, `NavLinks`), top header bar with `LogoutButton`, main content area. |

---

### `app/dashboard/prompts/schema.ts`

| Export | Type | Description |
|--------|------|-------------|
| `REQUIRED_PLACEHOLDERS` | `const Record<string, string[]>` | Pre-computed map of prompt type to required `{{placeholder}}` strings for display purposes. |
| `promptSchema` | `sury` object schema | Validates prompt creation: `prompt_type` (non-empty string, must be a valid type), `prompt_body` (1-10000 chars, must contain all type-required placeholders), `is_active` (optional boolean). Cross-field refinement checks for missing placeholders. |
| `PromptFormValues` | `type` | `S.Infer<typeof promptSchema>` — TypeScript type of validated form data. |

---

### `app/dashboard/prompts/actions.ts`

**Purpose:** Server Actions for prompt management. `"use server"` module.

| Export | Type | Signature | Returns | Description |
|--------|------|-----------|---------|-------------|
| `createPrompt` | `async function` | `(formData: FormData)` | `{ success: true } \| { error: string }` | Validates input with `promptSchema`. Inserts new prompt with auto-incremented `version_number` (via `FOR UPDATE` lock on transaction). Optionally upserts `active_prompts` if `is_active` is true. Revalidates `/dashboard/prompts` and `/dashboard/active-prompts`. |
| `setActivePrompt` | `async function` | `(promptId: string, promptType: string)` | `{ success: true } \| { error: string }` | Atomically sets a prompt as active via upsert on `active_prompts`. Validates prompt existence and type match. Requires authenticated session. Revalidates affected paths. |

**Notes:** Both actions verify the admin session. `createPrompt` uses a DB transaction with `FOR UPDATE` lock to ensure sequential version numbering.

---

### `app/dashboard/prompts/page.tsx`

**Route:** `/dashboard/prompts`

| Export | Type | Description |
|--------|------|-------------|
| `PromptsPage` (default) | Async Server component | Lists all prompts ordered by `created_at` desc. Enriches each prompt with active status by cross-referencing `active_prompts`. Shows type badge, version, active indicator, body preview, and date. Links to detail page. Has "Create New Prompt" button. |

---

### `app/dashboard/prompts/[id]/page.tsx`

**Route:** `/dashboard/prompts/[id]`

| Export | Type | Description |
|--------|------|-------------|
| `PromptDetailPage` (default) | Async Server component | Shows full prompt detail: type, version, active status, author (resolved via `resolveActorNames`), creation date, and full prompt body via `<PromptBody>`. Includes `<SetActiveButton>`. Returns `notFound()` if prompt doesn't exist. |

---

### `app/dashboard/prompts/create/page.tsx`

**Route:** `/dashboard/prompts/create`

Wrapper server page that renders the `PromptForm` client component.

---

### `app/dashboard/active-prompts/page.tsx`

**Route:** `/dashboard/active-prompts`

| Export | Type | Description |
|--------|------|-------------|
| `ActivePromptsPage` (default) | Async Server component | Shows one card per prompt type (all 4 types). Each card shows whether a prompt is currently active, the prompt body preview, version, creation date, and actor name. If no active prompt for a type, shows a placeholder message. |

---

### `app/dashboard/logs/page.tsx`

**Route:** `/dashboard/logs`

| Export | Type | Description |
|--------|------|-------------|
| `LogsPage` (default) | Async Server component | Shows the last 100 `prompt_audit_logs` entries, ordered by `changed_at` desc. Enriches each entry with prompt version numbers (from `prompts` table) and actor display names. Shows version transition (v1 to v2) or "first activation" label. Links to prompt detail pages. |

---

### `app/dashboard/journey/shared-schemas.ts`

| Export | Type | Description |
|--------|------|-------------|
| `numericField` | `sury` schema | Accepts `number` or numeric string (e.g., PostgreSQL `NUMERIC` returned as string). Transforms to `number`, fails if non-numeric. |
| `forbiddenFields` | `const string[]` | List of sensitive field names to block from admin contracts: `['content', 'raw_messages', 'summary', 'narrative', 'messages']`. |
| `checkRedaction` | `function` | `(obj: unknown, s: { fail: (msg: string) => void }, contractType?: string): void` — Recursively scans an object (including nested objects and arrays) for forbidden field names. Fails validation with a `"Security Violation: Sensitive field ..."` message if found. Used as Stage 1 in trace and journey schemas. |

### Redaction Pipeline (Mermaid)

```mermaid
graph LR
    Raw[Raw DB Payload] --> Redaction{checkRedaction}
    Redaction -- Found Forbidden Key --> Fail[Validation Failure 401]
    Redaction -- Safe --> Stage2[Stage 2: Sury Parsing]
    Stage2 --> UI[Sanitized Admin UI]
    
    subgraph Forbidden Fields
        F1[content]
        F2[messages]
        F3[summary]
        F4[narrative]
    end
```

---

### `app/dashboard/journey/schema.ts`

| Export | Type | Description |
|--------|------|-------------|
| `journeyProfileSchema` | `sury` object schema | Validates journey profile data: `tenant_id`, `email` (nullable), `progress_percent` (0-100), `completed_milestones_count`, `total_milestones`, `last_progressed_at`. Uses `numericField` for numeric tolerance. |
| `milestoneStatusSchema` | `sury` object schema | Validates individual milestone records: `milestone_key`, `status` (enum: `not_started \| in_progress \| complete`), `confidence` (0-1), `evidence_count`, `last_evaluated_at`. |
| `journeyObservationSchema` | `sury` chained schema | Two-stage: (1) `checkRedaction` security audit on raw data, (2) parse into `{ profile: journeyProfileSchema, milestones: milestoneStatusSchema[] }`. |
| `JourneyObservation` | `type` | `S.Infer<typeof journeyObservationSchema>` |

---

### `app/dashboard/journey/trace-schema.ts`

| Export | Type | Description |
|--------|------|-------------|
| `evidenceExcerptSchema` | `sury` object schema | Shape of a redacted evidence item: `{ source_id: string, snippet: string }`. |
| `classifierTraceSchema` | `sury` chained schema | Two-stage: (1) `checkRedaction` security audit (uses `'trace'` contract type), (2) parse into structured classifier trace object. Tolerates unknown diagnostic fields for forward compatibility. |
| `ClassifierTrace` | `type` | `S.Infer<typeof classifierTraceSchema>` — Full trace shape including `decision_outcome` with signals. |

**`ClassifierTrace` fields:**
- `id`, `classifier_name?`, `classifier_stage` (`'relevance' \| 'signal'`), `classifier_version`
- `milestone_key?`, `input_reference?`
- `decision_outcome`: `{ status?, confidence?, delta?, reasoning?, is_relevant?, relevant_keys?, importance?, specificity?, longevity?, utility?, novelty?, redacted_evidence?, milestone_key? }`
- `redacted_evidence?: EvidenceExcerpt[]`, `created_at?`

---

### `app/dashboard/journey/page.tsx`

**Route:** `/dashboard/journey`

| Export | Type | Description |
|--------|------|-------------|
| `JourneyControlPlaneHub` (default) | Async Server component | Lists all tenant journey profiles from `journey_profiles` joined with `auth.users`. Validates with `journeyProfileSchema`. Renders a data table with progress bars, milestone counts, last evaluation date, and an "Inspect" link to the per-tenant detail page. |

---

### `app/dashboard/journey/users/[id]/page.tsx`

**Route:** `/dashboard/journey/users/[id]`

| Export | Type | Description |
|--------|------|-------------|
| `TenantJourneyDetails` (default) | Async Server component | Detail view for a single tenant's journey. Fetches profile and milestones, validates both. Shows progress stats in the header, then a grid of milestone cards (each with status, confidence, evidence count). Each card has a `<TraceTrigger>` button for AI trace inspection. |

---

### `app/dashboard/journey/users/[id]/actions.ts`

**Purpose:** Server Action for fetching classifier traces. `"use server"` module.

| Export | Type | Signature | Returns | Description |
|--------|------|-----------|---------|-------------|
| `getJourneyTracesAction` | `async function` | `(tenantId: string, milestoneKey: string): Promise<ClassifierTrace[]>` | Array of validated `ClassifierTrace` | Requires `admin` role session. Queries `journey_classifier_audit_logs` for a tenant+milestone (searches `decision_outcome`, `input_payload`, and `input_reference` JSON columns). Applies `S.parseOrThrow` with `classifierTraceSchema` — throws `"Security Error: Data failed privacy validation"` on schema failure. Limit: 50 records. |

---

### `app/dashboard/journey/users/[id]/TraceTrigger.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `TraceTrigger` (default) | Client component | `{ tenantId: string; milestoneKey: string; email?: string }` | Renders a "Trace" button. On click, opens `<TraceView>` via `createPortal` into `document.body`. Manages open/close state locally. |

---

### `app/dashboard/journey/users/[id]/TraceView.tsx`

| Export | Type | Props | Description |
|--------|------|-------|-------------|
| `TraceView` (default) | Client component | `{ tenantId, email?, milestoneKey, isOpen, onClose }` | Full-screen modal dialog (ARIA: `role="dialog"`, `aria-modal`, `aria-labelledby`). Fetches classifier traces via `getJourneyTracesAction` on open. Two-panel layout: left timeline of runs, right detail pane with decision verdict, confidence score, internal signals (importance/specificity/longevity/utility), and evidence trail. Handles focus management (trap + restore) and keyboard (Escape to close, Tab trapping). |

---

## 6. Key Strategies & Architecture Patterns

### Authentication

- **Google One Tap / GSI** — OAuth credential verified server-side via Google JWKS.
- **Session Cookies** — JWE (JSON Web Encryption) with `dir` + `A256GCM`, 24-hour TTL, HTTP-only, SameSite=lax.
- **Hosted Domain Enforcement** — Only users from `NEXT_PUBLIC_GOOGLE_ALLOWED_DOMAIN` can log in.
- **Auto-provisioning** — First-time Google logins create `admin_users` + `admin_google_sso_accounts` records atomically.
- **Middleware Guard** — All routes protected by `middleware.ts`; redirect matrix covers both auth and non-auth paths.

### Database Access

- **Kysely** — Type-safe query builder, typed against auto-generated `DB` interface.
- **Singleton client** — `getClient()` returns a module-level singleton initialized at startup.
- **Server-only** — `import "server-only"` enforced on `db.ts` and session service to prevent client-side import.
- **Transactions** — Used in prompt creation and activation for atomicity (with `FOR UPDATE` locks for version numbering).

### Validation (sury)

- **Two-stage schemas** — Journey and trace schemas use: Stage 1 = security scan (`checkRedaction`) then Stage 2 = structured parse. This ensures forbidden fields are caught before any schema transformation strips them.
- **Numeric tolerance** — `numericField` handles PostgreSQL `NUMERIC` type returned as string, coercing to JS `number`.
- **Server Actions** — All actions validate inputs before any DB operation and return typed `{ success } | { error }` result objects.

### Privacy / Redaction

- **`forbiddenFields`** — `['content', 'raw_messages', 'summary', 'narrative', 'messages']` — blocked from all admin-facing contracts.
- **`checkRedaction`** — Deep recursive scan applied to raw DB output before it enters the admin portal.
- **Throw on violation** — `getJourneyTracesAction` converts validation failures into a security error thrown to the client.

### Server Components + Server Actions

- All data-fetching pages are async React Server Components (no client state for data loading).
- Mutations are handled via Next.js Server Actions (`"use server"` functions) called from Client Components or forms.
- `revalidatePath()` used after mutations to bust Next.js cache.
- `await connection()` called in pages that hit the DB to opt out of static rendering.

### UI Patterns

- **Glassmorphism** — `bg-black/20 backdrop-blur-md border border-white/5` pattern throughout.
- **Toasts** — `sonner` library for success/error notifications.
- **Loading states** — `useTransition` (Server Action pending) and `useState` (fetch loading) patterns.
- **Portal dialogs** — `TraceView` is mounted via `createPortal` to `document.body` for z-index isolation.
- **Focus management** — Manual focus trap and restore in `TraceView` for accessibility.

---

## 7. Database Schema (Type Reference)

### 📊 Database Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    ADMIN_USERS ||--o| ADMIN_GOOGLE_SSO_ACCOUNTS : "has SSO"
    ADMIN_USERS ||--o{ PROMPTS : "authored by"
    ADMIN_USERS ||--o{ ACTIVE_PROMPTS : "activated by"
    ADMIN_USERS ||--o{ PROMPT_AUDIT_LOGS : "logs changes"
    
    PROMPTS ||--o{ ACTIVE_PROMPTS : "current version"
    PROMPTS ||--o{ PROMPT_AUDIT_LOGS : "v1/v2 reference"
    
    TENANTS ||--o{ JOURNEY_PROFILES : "has journey"
    TENANTS ||--o{ JOURNEY_MILESTONE_STATUS : "milestone progress"
    TENANTS ||--o{ JOURNEY_CLASSIFIER_AUDIT_LOGS : "AI run trail"

    ADMIN_USERS {
        uuid id PK
        string email
        string role
        boolean is_active
    }
    PROMPTS {
        uuid id PK
        string prompt_type
        text prompt_body
        int version_number
        uuid actor FK
    }
    ACTIVE_PROMPTS {
        string prompt_type PK
        uuid prompt_id FK
        uuid actor FK
    }
```

### Application Tables (Custom)

| Table | Key Columns | Purpose |
|-------|-------------|---------|
| `admin_users` | `id`, `email`, `role`, `is_active`, `first_name`, `last_name`, `last_login_at` | Admin user accounts |
| `admin_google_sso_accounts` | `admin_user_id`, `google_sub`, `google_email`, `google_hosted_domain` | Google SSO link per admin |
| `prompts` | `id`, `prompt_type`, `prompt_body`, `version_number`, `actor`, `created_at` | Versioned AI prompt library |
| `active_prompts` | `prompt_type` (PK), `prompt_id`, `actor`, `updated_at` | Currently live prompt per type |
| `prompt_audit_logs` | `id`, `prompt_type`, `actor`, `current_prompt_id`, `previous_prompt_id`, `changed_at` | Change history for active prompts |
| `journey_profiles` | `tenant_id` (PK), `progress_percent`, `completed_milestones_count`, `total_milestones`, `last_progressed_at` | Aggregate journey progress per user |
| `journey_milestone_status` | `tenant_id`, `milestone_key` (composite PK), `status`, `confidence`, `evidence_count`, `last_evaluated_at` | Individual milestone state per user |
| `journey_classifier_audit_logs` | `id`, `tenant_id`, `classifier_name`, `classifier_stage`, `classifier_version`, `decision_outcome` (JSON), `input_payload` (JSON), `input_reference` | AI classifier run audit trail |
| `chat_messages` | `id`, `session_id`, `tenant_id`, `role`, `content`, `prompt_id`, `completion_tokens`, `prompt_tokens` | AI chat messages |
| `chat_sessions` | `id`, `tenant_id`, `provider_name`, `provider_model`, `prompt_id` | AI chat sessions |
| `memory_events` | `id`, `tenant_id`, `content`, `event_type`, `importance_score`, `kind` | User memory events |
| `memory_summaries` | `id`, `tenant_id`, `summary`, `prompt_id` | Summarized memories |

| `summarizeMemory` | Summarize Memory | `{{schema}}`, `{{steeringFocus}}`, `{{salienceCue}}`, `{{specificity}}`, `{{longevity}}`, `{{utility}}`, `{{novelty}}` |

### 📖 Prompt Variable Dictionary (VAR_METADATA)

These variables are injected into prompt templates at runtime. Understanding their intent is critical for effective prompt engineering.

| Variable | Label | Description | Example |
| :--- | :--- | :--- | :--- |
| `context` | Knowledge Context | Facts retrieved from documents for grounding. | "User worked at Google..." |
| `memoryContext` | Conversation Hist. | Relevant past conversations/memories. | "User likes Rust..." |
| `currentTime` | Current Time | Local time for the session. | "10:45:00 PM" |
| `schema` | Memory Schema | The JSON structure the model must follow. | `{"store": true, ...}` |
| `steeringFocus` | Refinement Focus | Advice on how to frame the summary. | "Don't mention X..." |
| `salienceCue` | Priority Cue | Level of detail based on importance score. | "Be crisply specific..." |
| `specificity` | Detail Score | How concrete the info is (0.0 to 1.0). | "0.9" |
| `longevity` | Relevance Span | How long info remains useful (0.0 to 1.0). | "1.0" |
| `utility` | Future Utility | Probability of being helpful later (0.0 to 1.0). | "0.7" |
| `novelty` | Uniqueness | How much *new* info this adds (0.0 to 1.0). | "0.4" |

---

## 8. Testing Inventory

| File | Framework | Coverage Focus |
|------|-----------|---------------|
| `middleware.test.ts` | Bun test | Route-based auth guard: unauthenticated redirect, authenticated redirect from login, invalid/expired/wrong-key tokens. 9 test cases. |
| `features/auth/services/session.service.test.ts` | Bun test | JWE crypto properties: key derivation (32-byte check), token opacity, correct decrypt, expired token rejection, wrong-key rejection, malformed token rejection, tampered payload rejection. 6 test cases. |
| `features/auth/services/google-verify.service.test.ts` | Bun test | Google ID token verification logic. |
| `app/dashboard/prompts/schema.test.ts` | Bun test | Prompt schema validation: required fields, length limits, per-type placeholder enforcement (missing context, missing currentTime, etc.). 8 test cases. |
| `app/dashboard/journey/schema.test.ts` | Bun test | Journey observation schema: valid data, numeric string coercion (Postgres NUMERIC), out-of-bounds values, invalid status, forbidden field rejection (`content`, `summary`), unknown field stripping, null email. 8 test cases. |
| `app/dashboard/journey/trace-schema.test.ts` | Bun test | Classifier trace schema validation. |

**Test Configuration:** `tsconfig.test.json` — separate TS config for test files. Bun's native test runner is used (`bun:test`).

---

## 9. Environment Variables Reference

| Variable | Location | Required | Description |
|----------|----------|----------|-------------|
| `DATABASE_URL` | Server | Yes | PostgreSQL connection string (Supabase). |
| `SESSION_SECRET` | Server | Yes | Base64-encoded 32-byte AES-256-GCM key for JWE session encryption. |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Public | Yes | Google OAuth app client ID for GSI button and token verification. |
| `NEXT_PUBLIC_GOOGLE_ALLOWED_DOMAIN` | Public | Yes | Allowed G Suite hosted domain (e.g., `nevergone.ai`). Enforced both client-side (GSI config) and server-side (token `hd` claim). |
| `NODE_ENV` | Both | Yes | Standard Node environment. Affects cookie `secure` flag (`false` in development). |

---

## 10. CI/CD & Deployment

**Platform:** Vercel (Production)
**CI/CD Engine:** GitHub Actions

### Workflow: `nevergone-admin-deploy.yml`

| Stage | Tooling | Description |
| :--- | :--- | :--- |
| **Lint** | `bun run lint` | Runs ESLint/Prettier checks. |
| **Test** | `bun run test:ci` | Executes Bun native tests in headless env. |
| **Typecheck** | `tsc --noEmit` | Verifies TypeScript static analysis. |
| **Build** | `bun run build` | Builds the Next.js production bundle. |
| **Secrets** | `1Password` | GitHub Actions loads Vercel tokens via 1Password Service Account. |
| **Deploy** | `vercel deploy` | Triggers a pre-built production deployment to Vercel. |

---

## 11. Local Development Setup

Follow these steps to spin up the admin portal locally:

### ⚙️ Prerequisites
- [Bun](https://bun.sh) (v1.2+)
- Access to Supabase (Database URL)
- Credential for Google Cloud Console (Client ID)

### 🚀 Getting Started

1. **Clone & Install**
   ```bash
   git clone [REDACTED]
   cd nevergone-admin
   bun install
   ```

2. **Environment Setup**
   Copy `.env.example` to `.env.local` and populate:
   - `DATABASE_URL`
   - `SESSION_SECRET` (Use `openssl rand -base64 32`)
   - `NEXT_PUBLIC_GOOGLE_CLIENT_ID`
   - `NEXT_PUBLIC_GOOGLE_ALLOWED_DOMAIN`

3. **Running Dev Server**
   ```bash
   bun run dev
   ```

4. **Running Tests**
   ```bash
   bun test
   ```

---

## 12. Common Gotchas & Troubleshooting

| Topic | Note |
| :--- | :--- |
| **Numeric Types** | PostgreSQL `NUMERIC` types are returned as **strings** by the driver. Always use the `numericField` Sury schema to coerce these to numbers before validation. |
| **JWE Secret** | The `SESSION_SECRET` MUST be a **base64-encoded 32-byte key**. If the key is shorter or longer, JWE decryption will fail silently or throw "invalid key length." |
| **GSI Debugging** | If the Google button doesn't appear, ensure `localhost:3000` is added to the **Authorized JavaScript origins** in Google Cloud Console. |
| **Schema Strictness** | We use `S.unknown.with(S.transform...)` for traces. This "loosity" is intentional to ignore diagnostic AI fields while strictly enforcing the **Privacy Guard**. |
| **Server-Only** | Critical logic (DB, Session, OIDC verify) is tagged with `import "server-only"`. This prevents sensitive logic from being accidentally bundled into client-side components. |
