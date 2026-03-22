# LeadLens — Design Document

> **Status:** Pre-development
> **Last updated:** March 21, 2026
> **App name:** LeadLens (working title — subject to change)

---

## 1. Overview

LeadLens is a lead capture and management tool that replaces the manual process of collecting, transcribing, and organizing contact information from business cards and forms at sales events. It consists of two interfaces: a mobile app for capturing business card data via camera scan or manual entry, and a web app for managing, viewing, and exporting that data through customizable dashboards.

The product targets startups, SMBs, and mid-market companies whose sales teams attend events and trade shows but don't have (or don't want) a full CRM like Salesforce. LeadLens is a focused, standalone tool — low barrier to entry, no ecosystem lock-in.

---

## 2. Problem Statement

Sales teams that attend conferences, trade shows, and networking events to generate leads currently follow a manual, error-prone workflow:

1. Collect business cards from prospects.
2. For prospects without business cards, fill out a physical contact form or a Google Form.
3. After the event, manually transcribe all business card data, physical form data, and Google Form responses into a shared Excel spreadsheet.
4. The spreadsheet is then shared with management or imported into internal tools.

This process has several problems:

- **Time-consuming.** A salesperson scanning 50 cards at an event spends 1-2 hours on data entry afterward.
- **Error-prone.** Manual transcription introduces typos, missed fields, and inconsistent formatting.
- **Fragmented.** Data lives across three sources (cards, physical forms, Google Forms) that must be manually aggregated.
- **Delayed.** Leads aren't actionable until someone finishes the data entry, which can take days after a large event.

Existing solutions like Salesforce offer similar capabilities, but require purchasing seats, onboarding to a complex ecosystem, and justifying the integration overhead — a high barrier for companies that just need a focused lead capture tool.

---

## 3. Product Goals

- **Automate lead capture.** Replace manual transcription with camera-based scanning and AI-powered data extraction.
- **Centralize data.** All contacts from all sources (scans, manual entry) flow into a single, organized dashboard.
- **Immediate availability.** Scanned data should appear on the dashboard within seconds, not hours or days.
- **Accessible to small teams.** No CRM required. No complex setup. A salesperson should be able to sign up, create a dashboard, and start scanning cards within minutes.
- **Enterprise-ready architecture.** Multi-tenant from day one. Organizations, roles, SSO (deferred but wired), and usage-based plans are built into the foundation so enterprise features can be toggled on without architectural changes.

---

## 4. User Flows

### 4.1 Signup and Organization Creation

A new user signs up via WorkOS AuthKit (email/password for MVP). On first login, the system automatically creates a personal organization and assigns it to the free plan. The user is set as the organization's owner. There is no state where a user exists without an organization.

### 4.2 Dashboard Creation and Column Configuration

On the web app, a user creates a new dashboard by providing a name and optional description (e.g., "CES 2026 Leads" or "Web Summit Prospects"). The dashboard is created with a default set of predefined columns, all visible by default. The user can then toggle column visibility, reorder columns, and rename display labels through a configuration panel. Column configuration is stored as a JSONB object on the dashboard record.

The predefined columns are: first name, last name, email, phone, company, job title, website, address, notes, source, scanned by, and created at.

### 4.3 Scanning a Business Card (Mobile)

1. The user opens the mobile app, selects the target dashboard from a picker.
2. The user takes a photo of a business card using the device camera.
3. The app sends the scan request to the API, which creates a scan record with a pending status and returns a signed upload URL for Supabase Storage.
4. The app uploads the image directly to Supabase Storage using the signed URL (image data does not pass through the API server).
5. The app notifies the API that the upload is complete, which triggers a Trigger.dev background job.
6. The background job downloads the image from Supabase Storage, sends it to Gemini 2.0 Flash for structured extraction, and writes the results and per-field confidence assessments back to the scan record.
7. If all fields meet the organization's confidence threshold, a contact is automatically created and the scan is marked as completed.
8. If any fields fall below the threshold, the scan is marked as needs review and appears in the user's review queue.
9. The dashboard updates in real time via Supabase Realtime.

### 4.4 Manual Contact Entry

On mobile, a toggle switches between camera scan mode and a manual entry form. The form fields match the visible columns of the selected dashboard. On the web app, an inline row or modal allows direct manual entry into a dashboard. Manual entries create contacts with a source of "manual" and bypass the scan/review pipeline entirely.

### 4.5 Reviewing Extracted Data

Scans that fall below the confidence threshold land in a review queue, accessible on both mobile and web. The review screen shows the original scanned image alongside the extracted data in editable fields. The user corrects any errors and confirms, which creates the contact and marks the scan as completed. Failed scans show the error message and offer a retry button.

### 4.6 Viewing and Managing the Dashboard (Web)

The web app is the primary dashboard interface. Users can:

- View all contacts in a table layout with the configured columns.
- Sort by any column (ascending/descending).
- Filter by column values.
- Inline-edit any contact field.
- See recently auto-accepted contacts highlighted briefly for spot-checking.
- See duplicate indicators (flagged by matching email or phone within the same dashboard).

### 4.7 Exporting Data

From the web app, users can export a dashboard's contacts as a CSV file. The export respects the current column visibility and ordering. Google Sheets integration is deferred to V2.

### 4.8 Inviting Team Members

On the web app, an organization owner or admin can invite new members by email. The invitee receives an email, signs up (or logs in if they already have an account), and is added to the organization with a member role. The invitation is tracked via the organization members table (invited_at set, joined_at null until accepted). Admins can manage member roles and remove members.

### 4.9 Scan Status Tracking

Both mobile and web have a "Your Scans" view showing the status of each scan initiated by the current user: pending, processing, completed, needs review, or failed. Each entry shows a thumbnail of the scanned card, the target dashboard name, a status badge, and a timestamp.

---

## 5. Architecture

### System Overview

LeadLens is a monorepo containing two frontend applications (web and mobile) and a set of shared packages. The web app (Next.js) hosts the tRPC API layer, which both the web app and mobile app consume. Background processing runs on Trigger.dev. The database, file storage, and real-time subscriptions are provided by Supabase.

The data flow for a scan is:

1. **Mobile app** captures image and uploads to **Supabase Storage** via signed URL.
2. **Mobile app** calls the **tRPC API** (hosted in Next.js on Vercel) to initiate processing.
3. **tRPC API** creates a scan record in **Supabase Postgres** and triggers a **Trigger.dev** background job.
4. **Trigger.dev** downloads the image from **Supabase Storage**, sends it to **Gemini 2.0 Flash**, parses the structured response, and writes results to **Supabase Postgres**.
5. **Supabase Realtime** pushes the update to any connected clients (web dashboard, mobile app).

### Monorepo Structure

The project is scaffolded from create-t3-turbo, which provides a Turborepo-based monorepo with pnpm workspaces.

- **apps/web** — Next.js 15 web application (App Router). Hosts the tRPC API, dashboard UI, org management, and all web-facing features. Deployed to Vercel.
- **apps/mobile** — Expo SDK 54 + React Native mobile application. Camera scanning, manual entry, review queue, scan status. Built with Expo EAS.
- **packages/api** — tRPC v11 router definitions. Shared API layer consumed by both web and mobile. Contains all procedure definitions, input/output schemas (Zod), and business logic.
- **packages/db** — Drizzle ORM schema definitions, migrations, and database client. Single source of truth for the database schema.
- **packages/shared** — Shared TypeScript types, constants (predefined column definitions, plan tier names, PostHog event names), Zod schemas reused across packages, and utility functions.
- **packages/ui** — Shared UI components built with shadcn/ui. Used primarily by the web app; selectively used by mobile via NativeWind compatibility.

### Key Architectural Decisions

- **tRPC as the API layer** rather than raw Next.js API routes. Both clients (web and mobile) need the same API. tRPC provides end-to-end type safety across the monorepo — change a procedure's return type in `packages/api`, and both apps get compile-time errors if they're accessing it incorrectly. This replaces the need for a manually maintained API client package.
- **Trigger.dev for scan processing** rather than inline async processing in API routes. Vercel serverless functions have 10-60 second timeouts. Scan processing involves an external API call (Gemini) that can be slow or fail. Trigger.dev provides automatic retries, concurrency control, a monitoring dashboard, and decouples processing from the request lifecycle so users aren't blocked while their card is being processed.
- **Supabase Realtime** for live dashboard updates rather than polling. When a scan completes and a contact is created, the dashboard reflects the change immediately without a manual refresh.
- **Supabase Storage** for scanned card images rather than a separate service (e.g., UploadThing, direct S3). Supabase Storage shares the same RLS auth model as the database, supports signed URL uploads (keeping image data off the Vercel function), and is already included in the Supabase project — no additional service, SDK, or billing.

---

## 6. Tech Stack


| Layer           | Technology                             | Rationale                                                                                                                                                               |
| --------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Monorepo        | Turborepo (via create-t3-turbo)        | Pre-configured monorepo with Next.js + Expo + shared packages. Matches the stack almost exactly.                                                                        |
| Package manager | pnpm                                   | Reliable monorepo support with workspaces. Better React Native/Expo compatibility than Bun.                                                                             |
| Web app         | Next.js 15 (App Router)                | Industry standard for React web apps. Server Components for dashboard pages. Hosts tRPC API.                                                                            |
| Mobile app      | Expo SDK 54, React Native, Expo Router | Cross-platform mobile with managed workflow. expo-camera for card scanning.                                                                                             |
| API layer       | tRPC v11                               | End-to-end type-safe API shared between web and mobile clients. Uses TanStack Query v5 under the hood.                                                                  |
| Validation      | Zod                                    | Schema validation for tRPC inputs, form validation (shared between clients), Gemini response parsing, and environment variable validation.                              |
| Database        | Supabase (Postgres)                    | Managed Postgres with built-in Realtime subscriptions and Row-Level Security for multi-tenant data isolation.                                                           |
| Realtime        | Supabase Realtime                      | Row-level change subscriptions for live dashboard updates when new contacts are created.                                                                                |
| File storage    | Supabase Storage                       | S3-backed object storage for scanned card images. Same RLS auth model as the database. Signed URL uploads bypass the API server.                                        |
| ORM             | Drizzle                                | Type-safe, lightweight ORM. Works well in monorepo shared packages. Handles migrations.                                                                                 |
| Auth            | WorkOS AuthKit                         | Free unlimited user management. Enterprise SSO at $125/connection when needed. Integrated from day one, SSO toggled on later.                                           |
| Background jobs | Trigger.dev v3                         | Durable background job execution with automatic retries, concurrency limits, and a monitoring dashboard. No serverless timeouts.                                        |
| AI / OCR        | Gemini 2.0 Flash                       | Multimodal LLM for business card data extraction. Single API call returns structured JSON. ~$0.0003-0.001 per scan.                                                     |
| Analytics       | PostHog                                | Product analytics, session recordings, and event tracking. SDKs for both React and React Native. Generous free tier (1M events/month).                                  |
| Styling         | Tailwind CSS v4, NativeWind v5         | Utility-first CSS shared across web and mobile via NativeWind. Included in create-t3-turbo.                                                                             |
| UI components   | shadcn/ui                              | Accessible, customizable component library built on Radix UI. Included in create-t3-turbo.                                                                              |
| Billing         | Stripe                                 | Industry standard for SaaS billing. Stripe Checkout for upgrade flow, Stripe Billing for recurring charges, webhooks for plan changes. Integrated as the last MVP step. |
| Web hosting     | Vercel                                 | Automatic deployments from GitHub. Optimized for Next.js.                                                                                                               |
| Mobile builds   | Expo EAS                               | Cloud-based mobile builds for iOS and Android.                                                                                                                          |


---

## 7. Database Schema

The database consists of 8 tables. All tables use UUID primary keys and include created_at / updated_at timestamps. Row-Level Security (RLS) is enabled on all tables, with policies scoped to organization_id as the tenant isolation boundary.

### 7.1 plans

Defines the available subscription tiers. Seeded in a migration with three rows (free, pro, enterprise). A value of -1 indicates unlimited.


| Column          | Type         | Notes                              |
| --------------- | ------------ | ---------------------------------- |
| id              | UUID, PK     |                                    |
| name            | TEXT, UNIQUE | "free", "pro", "enterprise"        |
| display_name    | TEXT         | "Free", "Pro", "Enterprise"        |
| scans_per_month | INTEGER      | 50, 500, -1                        |
| max_dashboards  | INTEGER      | 3, 25, -1                          |
| max_members     | INTEGER      | 1, 10, -1                          |
| price_cents     | INTEGER      | 0, 2900, -1 (custom/contact sales) |
| created_at      | TIMESTAMPTZ  |                                    |
| updated_at      | TIMESTAMPTZ  |                                    |


For MVP, all plans have feature parity — the only differentiation is volume (scans, dashboards, members). Feature flags per plan tier (e.g., Google Sheets export, SSO) are deferred until the feature set warrants differentiation.

### 7.2 organizations

The tenant boundary. Every piece of data in the system belongs to an organization. A personal organization is auto-created for every new user on signup.


| Column                 | Type                     | Notes                                                     |
| ---------------------- | ------------------------ | --------------------------------------------------------- |
| id                     | UUID, PK                 |                                                           |
| name                   | TEXT                     |                                                           |
| slug                   | TEXT, UNIQUE             | URL-safe identifier                                       |
| plan_id                | UUID, FK → plans         |                                                           |
| workos_org_id          | TEXT                     | WorkOS organization identifier                            |
| stripe_customer_id     | TEXT, nullable           | Set when Stripe billing is connected                      |
| override_scans_limit   | INTEGER, nullable        | Custom limit for enterprise deals; overrides plan default |
| auto_accept_confidence | TEXT, default "all_high" | Org-level confidence threshold for auto-accepting scans   |
| created_at             | TIMESTAMPTZ              |                                                           |
| updated_at             | TIMESTAMPTZ              |                                                           |


The effective scan limit is: override_scans_limit if set, otherwise the plan's scans_per_month.

### 7.3 users

Individual user accounts. A user exists independently of organizations and can belong to multiple organizations.


| Column         | Type         | Notes                  |
| -------------- | ------------ | ---------------------- |
| id             | UUID, PK     |                        |
| email          | TEXT, UNIQUE |                        |
| first_name     | TEXT         |                        |
| last_name      | TEXT         |                        |
| avatar_url     | TEXT         |                        |
| workos_user_id | TEXT, UNIQUE | WorkOS user identifier |
| created_at     | TIMESTAMPTZ  |                        |
| updated_at     | TIMESTAMPTZ  |                        |


### 7.4 organization_members

Join table linking users to organizations with role-based access. A user can belong to multiple organizations. Pending invitations are represented by rows where joined_at is null.


| Column          | Type                        | Notes                       |
| --------------- | --------------------------- | --------------------------- |
| id              | UUID, PK                    |                             |
| organization_id | UUID, FK → organizations    |                             |
| user_id         | UUID, FK → users            |                             |
| role            | ENUM (owner, admin, member) |                             |
| invited_by      | UUID, FK → users, nullable  | Null for the founding owner |
| invited_at      | TIMESTAMPTZ                 |                             |
| joined_at       | TIMESTAMPTZ, nullable       | Null = pending invitation   |
| UNIQUE          | (organization_id, user_id)  |                             |


### 7.5 dashboards

A collection of contacts, analogous to a sheet in an Excel workbook. Each dashboard belongs to an organization and has a configurable column layout stored as JSONB.


| Column          | Type                     | Notes                                              |
| --------------- | ------------------------ | -------------------------------------------------- |
| id              | UUID, PK                 |                                                    |
| organization_id | UUID, FK → organizations |                                                    |
| name            | TEXT                     | e.g., "CES 2026 Leads"                             |
| description     | TEXT                     |                                                    |
| columns_config  | JSONB                    | Array of objects: key, visible, order, displayName |
| created_by      | UUID, FK → users         |                                                    |
| created_at      | TIMESTAMPTZ              |                                                    |
| updated_at      | TIMESTAMPTZ              |                                                    |


When a dashboard is created, columns_config is seeded with the full predefined column list, all visible by default. Each entry in the JSONB array contains: key (column identifier), visible (boolean), order (integer for display ordering), and displayName (user-facing label). Users toggle visibility and reorder through the web UI.

All members of an organization can see all dashboards within that organization. There are no per-dashboard permissions for MVP.

### 7.6 contacts

The core data table. Each row is a lead/contact captured via scan or manual entry, belonging to a specific dashboard.


| Column          | Type                       | Notes                                      |
| --------------- | -------------------------- | ------------------------------------------ |
| id              | UUID, PK                   |                                            |
| organization_id | UUID, FK → organizations   | Denormalized for RLS and query performance |
| dashboard_id    | UUID, FK → dashboards      |                                            |
| scanned_by      | UUID, FK → users, nullable | Null for manual entries not tied to a scan |
| first_name      | TEXT                       |                                            |
| last_name       | TEXT                       |                                            |
| email           | TEXT                       |                                            |
| phone           | TEXT                       |                                            |
| company         | TEXT                       |                                            |
| job_title       | TEXT                       |                                            |
| website         | TEXT                       |                                            |
| address         | TEXT                       |                                            |
| notes           | TEXT                       | Salesperson's notes about the contact      |
| source          | ENUM (scan, manual)        |                                            |
| created_at      | TIMESTAMPTZ                |                                            |
| updated_at      | TIMESTAMPTZ                |                                            |


Duplicate detection: contacts with matching email or phone within the same dashboard are flagged in the UI. Duplicates are flagged, not blocked — the user decides whether to merge or keep both.

### 7.7 scans

Tracks every business card scan through its processing lifecycle. A scan exists independently from a contact until processing is confirmed (either auto-accepted or manually reviewed), at which point contact_id is set.


| Column             | Type                          | Notes                                                         |
| ------------------ | ----------------------------- | ------------------------------------------------------------- |
| id                 | UUID, PK                      |                                                               |
| organization_id    | UUID, FK → organizations      |                                                               |
| dashboard_id       | UUID, FK → dashboards         |                                                               |
| contact_id         | UUID, FK → contacts, nullable | Null until scan is confirmed and contact is created           |
| scanned_by         | UUID, FK → users              |                                                               |
| image_url          | TEXT                          | Path in Supabase Storage                                      |
| raw_extracted_data | JSONB                         | Full structured response from Gemini                          |
| field_confidences  | JSONB                         | Per-field confidence assessment from Gemini (high/medium/low) |
| status             | ENUM                          | pending, processing, completed, needs_review, failed          |
| error_message      | TEXT                          | Populated on failure                                          |
| input_tokens       | INTEGER, nullable             | Gemini API input token count                                  |
| output_tokens      | INTEGER, nullable             | Gemini API output token count                                 |
| cost_microdollars  | INTEGER, nullable             | Computed cost in microdollars ($0.000001 per unit)            |
| created_at         | TIMESTAMPTZ                   |                                                               |
| processed_at       | TIMESTAMPTZ                   |                                                               |


Status lifecycle:

1. **pending** — scan record created, image upload in progress.
2. **processing** — Trigger.dev job has picked up the scan, Gemini API call in progress.
3. **completed** — extraction successful, contact created (either auto-accepted or manually reviewed).
4. **needs_review** — extraction successful but one or more fields fell below the confidence threshold. Awaiting user confirmation.
5. **failed** — extraction failed (Gemini error, malformed response, etc.). error_message is populated. User can retry.

### 7.8 usage_records

Tracks monthly usage per organization for plan limit enforcement. One row per organization per billing period.


| Column           | Type                            | Notes                           |
| ---------------- | ------------------------------- | ------------------------------- |
| id               | UUID, PK                        |                                 |
| organization_id  | UUID, FK → organizations        |                                 |
| period_start     | DATE                            | First day of the billing period |
| period_end       | DATE                            | Last day of the billing period  |
| scans_used       | INTEGER, default 0              |                                 |
| contacts_created | INTEGER, default 0              |                                 |
| created_at       | TIMESTAMPTZ                     |                                 |
| updated_at       | TIMESTAMPTZ                     |                                 |
| UNIQUE           | (organization_id, period_start) |                                 |


---

## 8. API Design

The API is implemented as a tRPC router in `packages/api`, consumed by both the web app and mobile app. Below are the key router namespaces and their primary procedures.

### 8.1 auth

- **getSession** — Returns the current user and their active organization context.
- **switchOrganization** — Changes the user's active organization context (for users in multiple orgs).

### 8.2 organizations

- **get** — Returns the current organization's details, plan, and usage summary.
- **update** — Updates organization name, slug, or settings (owner/admin only).
- **getMembers** — Lists all members of the organization with roles.
- **inviteMember** — Sends an invitation email to a new member (admin/owner only).
- **updateMemberRole** — Changes a member's role (owner only).
- **removeMember** — Removes a member from the organization (admin/owner only).

### 8.3 dashboards

- **list** — Returns all dashboards for the current organization.
- **get** — Returns a single dashboard with its columns_config.
- **create** — Creates a new dashboard with default columns_config. Checks max_dashboards limit.
- **update** — Updates dashboard name, description, or columns_config.
- **delete** — Deletes a dashboard and all associated contacts and scans.

### 8.4 contacts

- **list** — Returns contacts for a given dashboard with pagination, sorting, and filtering.
- **get** — Returns a single contact with full details.
- **create** — Manually creates a contact (source: manual). Increments contacts_created in usage_records.
- **update** — Updates one or more fields on a contact.
- **delete** — Deletes a contact.
- **checkDuplicates** — Given an email or phone, returns potential duplicate contacts within the same dashboard.

### 8.5 scans

- **initiate** — Creates a scan record (status: pending), generates a signed Supabase Storage upload URL, and returns both the scan ID and the upload URL to the client. Checks scans_per_month limit before proceeding.
- **confirmUpload** — Called after the client has uploaded the image. Triggers the Trigger.dev background job and sets status to processing.
- **list** — Returns scans for the current user with status, thumbnail URL, and dashboard name.
- **getForReview** — Returns a scan's extracted data, field confidences, and the original image URL for the review screen.
- **confirmReview** — Accepts the (possibly edited) extracted data, creates a contact, links it to the scan, and sets status to completed.
- **retry** — Re-triggers the Trigger.dev job for a failed scan.

### 8.6 usage

- **getSummary** — Returns the current organization's usage for the active billing period (scans used, contacts created) alongside the plan limits. Used for displaying usage indicators in the UI.

### 8.7 billing

- **createCheckoutSession** — Creates a Stripe Checkout session for upgrading to a paid plan. Returns the checkout URL.
- **createPortalSession** — Creates a Stripe Customer Portal session for managing payment methods and cancellation. Returns the portal URL.

---

## 9. Core Features (MVP)

### 9.1 Business Card Scanning and AI Extraction

The mobile app uses expo-camera to capture a photo of a business card. The image is uploaded directly to a private Supabase Storage bucket via a signed URL (the image data does not pass through the API server on Vercel). A Trigger.dev background job then downloads the image and sends it to Gemini 2.0 Flash with a structured extraction prompt requesting a JSON response containing the predefined contact fields. The prompt also asks Gemini to provide a per-field confidence assessment (high, medium, or low) based on how clearly the information appears on the card.

Gemini's response includes a usage_metadata object containing prompt_token_count and candidates_token_count. These are stored on the scan record along with the computed cost in microdollars, calculated using the published Gemini pricing rates. The pricing constants are maintained in `packages/shared` so they can be updated in one place when rates change.

The Trigger.dev task is configured with automatic retries (3 attempts with exponential backoff) and a concurrency limit to prevent overwhelming the Gemini API during high-volume scanning at events.

### 9.2 Confidence Thresholds and Review Flow

Each organization has a configurable confidence threshold (stored as auto_accept_confidence on the organizations table, defaulting to "all_high"). When a scan is processed:

- If all fields meet or exceed the threshold, a contact is automatically created and the scan is marked as completed. The contact appears on the dashboard immediately via Supabase Realtime.
- If any field falls below the threshold, the scan is marked as needs_review and appears in the user's review queue. No contact is created until the user reviews and confirms.

The review screen (available on both mobile and web) displays the original scanned card image alongside the extracted data in editable form fields. The user corrects any errors and confirms, which creates the contact and marks the scan as completed.

Even auto-accepted contacts are briefly highlighted in the dashboard so users can spot-check recent additions.

### 9.3 Dashboard Management

Dashboards are created and configured on the web app. Each dashboard has a name, description, and a columns_config JSONB object controlling which columns are visible, their display order, and their display names.

The predefined column set is: first_name, last_name, email, phone, company, job_title, website, address, notes, source, scanned_by, created_at. All are visible by default when a dashboard is created. Users cannot add custom columns for MVP — they can only show/hide and reorder from the predefined set.

The dashboard view supports:

- Sorting by any visible column (ascending/descending).
- Filtering by column values.
- Inline editing of any contact field.

### 9.4 Manual Contact Entry

Both the mobile app and web app support manual contact entry. On mobile, a toggle switches between camera scan mode and a manual entry form. The form fields correspond to the visible columns of the selected dashboard. On the web app, inline row creation or a modal form provides the same functionality.

Manual entries create contacts directly with a source of "manual" and bypass the scan processing pipeline entirely. They still count toward the contacts_created usage metric.

### 9.5 CSV Export

From the web app, users can export a dashboard's contacts as a CSV file. The export respects the current column visibility and ordering — hidden columns are excluded, and the column order matches the dashboard configuration. All contacts in the dashboard are included (not just the currently filtered/sorted view).

### 9.6 Usage Tracking and Plan Enforcement

Usage is tracked at the organization level via the usage_records table. One row per organization per billing period stores the count of scans used and contacts created.

When a user initiates a scan, the API performs an atomic check-and-increment: it attempts to increment scans_used on the current period's usage_records row, but only if the current count is below the organization's effective limit (plan default or override). If the increment fails (limit reached), the scan is rejected with a clear error message returned to the client.

The effective scan limit is determined by: override_scans_limit on the organization if set, otherwise scans_per_month from the organization's plan. A value of -1 means unlimited (no enforcement).

Dashboard creation is similarly gated against max_dashboards, and member invitations against max_members.

Usage indicators are displayed in the mobile app (before scanning: "12 of 50 scans used this month") and in the web app's organization settings (progress bar with current usage).

### 9.7 Duplicate Detection

When a contact is created (via scan confirmation or manual entry), the system checks for existing contacts within the same dashboard that share the same email address or phone number. If a match is found, the duplicate is flagged — not blocked. The dashboard UI displays a visual indicator on flagged contacts. The user decides whether to keep both, merge, or delete the duplicate.

### 9.8 Offline Scan Queuing (Mobile)

Events often have unreliable network connectivity. The mobile app handles offline scenarios by queuing captured images locally on-device using Expo's file system. When connectivity is restored, the queued images are uploaded and scan processing is initiated automatically. A "pending uploads" indicator shows the user how many scans are waiting to sync.

For MVP, this is a simple file-based queue — not a full offline-first architecture with local database sync.

---

## 10. Third-Party Integrations

### 10.1 Gemini 2.0 Flash (AI Extraction)

- **Purpose:** Extract structured contact data from business card images.
- **Integration point:** Called from the Trigger.dev background job.
- **Input:** Business card image + structured extraction prompt requesting JSON output with field confidences.
- **Output:** JSON object with contact fields (first_name, last_name, email, phone, company, job_title, website, address) and per-field confidence levels.
- **Cost:** ~$0.0003-0.001 per scan. Input pricing ~$0.075/M tokens (images are ~1,290 tokens each), output pricing ~$0.30/M tokens.
- **Configuration:** Gemini pricing constants stored in `packages/shared` for easy updates when rates change.

### 10.2 WorkOS AuthKit (Authentication)

- **Purpose:** User authentication and identity management. Enterprise SSO when toggled on.
- **Integration point:** Auth middleware in the Next.js app. Mobile app uses WorkOS AuthKit's hosted login flow.
- **MVP scope:** Email/password authentication with free unlimited users. MFA available but optional.
- **Enterprise (deferred):** SAML/OIDC SSO connections at $125/connection/month. The WorkOS organization ID is stored on the organizations table from day one so enabling SSO is a configuration change, not an architectural one.

### 10.3 Trigger.dev v3 (Background Jobs)

- **Purpose:** Durable background processing for scan extraction, decoupled from the API request lifecycle.
- **Integration point:** Triggered from tRPC scan procedures. Tasks defined in the web app codebase.
- **Configuration:** Retry policy (3 attempts, exponential backoff), concurrency limit per task type to prevent Gemini API rate limiting.
- **Monitoring:** Trigger.dev dashboard provides visibility into job status, logs, and errors.

### 10.4 PostHog (Analytics)

- **Purpose:** Product analytics and event tracking across web and mobile.
- **Integration point:** PostHog React SDK in the web app, PostHog React Native SDK in the mobile app. Shared event names defined in `packages/shared`.
- **User identification:** PostHog's identify() call on login, with organization context via group() for org-level analytics.
- **Key events to track:**
  - scan_initiated, scan_completed, scan_failed, scan_reviewed
  - contact_created (with source property: scan or manual)
  - dashboard_created, dashboard_exported
  - user_signed_up, user_invited, user_joined_org
  - plan_limit_reached

### 10.5 Supabase Storage (Image Storage)

- **Purpose:** Store scanned business card images.
- **Integration point:** Client-side signed URL uploads (mobile and web), server-side downloads in Trigger.dev jobs.
- **Bucket:** A private "scans" bucket with RLS policies restricting access by organization_id.
- **Upload flow:** The API generates a signed upload URL, the client uploads directly to Supabase Storage, then notifies the API that the upload is complete. This keeps image data off the Vercel function and avoids bandwidth/timeout constraints.

### 10.6 Stripe (Billing)

- **Purpose:** Subscription billing for paid plans.
- **Integration point:** Stripe Checkout for upgrade flows, Stripe Customer Portal for self-service management, Stripe webhooks for subscription lifecycle events.
- **Data model:** stripe_customer_id stored on the organizations table. Stripe Products and Prices mirror the plans table.
- **Webhook handling:** On subscription change events (created, updated, deleted), update the organization's plan_id accordingly.
- **MVP note:** Stripe integration is the last development step in the MVP. Until then, plan assignment is done manually (setting plan_id directly in the database). The usage enforcement and plan limits work independently of whether Stripe is connected.

---

## 11. Plan Tiers and Billing

### Tier Definitions


|                 | Free | Pro       | Enterprise             |
| --------------- | ---- | --------- | ---------------------- |
| Scans per month | 50   | 500       | Unlimited (or custom)  |
| Dashboards      | 3    | 25        | Unlimited              |
| Members         | 1    | 10        | Custom                 |
| CSV export      | Yes  | Yes       | Yes                    |
| SSO             | No   | No        | Yes (when enabled)     |
| Price           | $0   | $29/month | Custom (contact sales) |


For MVP, all plans have feature parity. The only differentiator is volume limits. Feature-based differentiation (e.g., Google Sheets export, advanced filtering, SSO) will be introduced as those features are built.

### Billing Strategy

**Phase 1 (MVP launch):** Manual plan assignment. Free tier is the default. When a user or company wants to upgrade, they contact the LeadLens team, and plan_id is updated directly in the database. Payment can be collected via a simple Stripe Payment Link.

**Phase 2 (post-MVP):** Self-service billing via Stripe. Users upgrade through Stripe Checkout (hosted payment page — no custom payment UI). They manage payment methods and cancel through Stripe Customer Portal. Stripe webhooks automatically update plan_id on subscription changes.

### Usage Enforcement

All plan limits are enforced at the organization level. All members share the organization's pooled usage. There are no per-user limits.

The enforcement check is an atomic database operation: increment the usage counter only if it's below the limit, within a single query. This prevents race conditions when multiple users scan simultaneously.

When a limit is reached, the user sees a clear message indicating the limit and a prompt to upgrade.

---

## 12. MVP Scope

### In Scope

- User signup and login via WorkOS AuthKit (email/password)
- Auto-creation of personal organization on signup
- Organization member invitation and role management (owner, admin, member)
- Dashboard creation with configurable predefined columns
- Business card scanning via mobile camera
- AI extraction via Gemini 2.0 Flash with confidence assessment
- Confidence-based auto-accept or review routing
- Review queue for low-confidence scans (mobile and web)
- Manual contact entry (mobile and web)
- Dashboard view with sorting, filtering, and inline editing (web)
- Duplicate detection flagging (email and phone match)
- CSV export (web)
- Scan status tracking (mobile and web)
- Usage tracking and plan limit enforcement
- Per-scan cost tracking (tokens and microdollars)
- Offline scan queuing on mobile (simple file-based queue)
- PostHog analytics integration
- Supabase RLS for multi-tenant data isolation
- Stripe billing integration (last development step)

### Out of Scope (Deferred)

- Custom columns and data types (potential paid feature)
- Google Sheets export
- Google Forms integration / webhook receiver
- Enterprise SSO (WorkOS is integrated but SSO connections are not enabled)
- Per-user rate limits within an organization
- Feature flags per plan tier (all plans have feature parity for MVP)
- Mobile dashboard view (mobile is data entry only)
- Advanced duplicate handling (merge contacts UI)
- Audit logging
- Admin panel for internal operations
- GDPR/data privacy tooling (data export, deletion requests)
- Push notifications
- QR code scanning
- Batch scan processing (scan multiple cards in sequence without individual confirmation)

---

## 13. Future Considerations

The following items have been acknowledged during design but are intentionally deferred. They do not require architectural changes — the current schema and architecture are designed to accommodate them.

- **Custom columns and data types.** The contacts table could gain a custom_fields JSONB column, and columns_config could be extended with a type property per column. This enables user-defined columns as a paid feature.
- **Google Sheets export.** Requires Google OAuth and the Sheets API. A natural extension of the existing CSV export flow.
- **Google Forms / webhook integration.** A webhook endpoint that accepts form submissions and creates contacts with a source of "form". Extends the source enum on contacts.
- **Enterprise SSO.** WorkOS organization IDs are stored from day one. Enabling SSO for a customer is a WorkOS configuration change plus setting the organization's plan to enterprise.
- **Feature flags per plan.** The plans table can gain a features JSONB column to control which features each tier has access to. Currently all plans are feature-equivalent.
- **Per-user rate limits.** An admin-configurable setting on organization_members. The usage_records table could gain a user-scoped variant.
- **GDPR and data privacy.** Contact deletion cascading, data export endpoints, retention policies. The RLS model ensures data isolation; deletion and export flows are application-level additions.
- **Push notifications.** Notify users when a scan completes or needs review. Expo Push Notifications for mobile; web push or email for web.

---

## 14. Implementation Plan

Development is organized into sequential phases. Each phase builds on the previous one. Within each phase, tasks can be parallelized where noted.

### Phase 1: Project Setup

- Scaffold the monorepo using create-t3-turbo.
- Configure pnpm workspaces and Turborepo.
- Set up Supabase project (database, storage, realtime).
- Set up environment variables for all services (Supabase, WorkOS, Gemini, Trigger.dev, PostHog).
- Swap Better Auth (T3 Turbo default) with WorkOS AuthKit.
- Define Drizzle schema for all 8 tables in `packages/db`.
- Write seed migration for the plans table (free, pro, enterprise).
- Enable RLS policies on all tables.
- Set up Supabase Storage bucket ("scans", private).
- Initialize PostHog in both apps.

### Phase 2: Auth and Organization Foundation

- Implement WorkOS AuthKit login/signup flow (web and mobile).
- Implement auto-creation of personal organization on signup.
- Build organization settings page (web): name, slug, plan info, usage display.
- Build member invitation flow: invite by email, accept invitation on signup/login.
- Build member management: list members, change roles, remove members.

### Phase 3: Dashboards (Web)

- Build dashboard creation flow (name, description, default columns_config).
- Build column configuration panel (toggle visibility, reorder, rename display labels).
- Build dashboard list view.
- Build dashboard detail view with contacts table (empty state for now).
- Implement sorting and filtering on the contacts table.
- Implement inline editing of contact fields.

### Phase 4: Scanning (Mobile + Backend)

- Implement camera capture screen (expo-camera).
- Implement dashboard picker for selecting the target dashboard.
- Build the scan initiation tRPC procedure (create scan record, generate signed upload URL, check usage limits).
- Build the upload confirmation tRPC procedure (trigger Trigger.dev job).
- Build the Trigger.dev scan processing task (download image, call Gemini, parse response, write results, apply confidence threshold, auto-accept or mark needs_review).
- Implement scan status tracking view (mobile).
- Implement offline scan queuing (file-based local queue, sync on connectivity).

### Phase 5: Review and Manual Entry

- Build the review queue screen (mobile and web): list of needs_review scans with count badge.
- Build the review detail screen: scanned card image alongside editable extracted fields, confirm/reject actions.
- Build the manual entry form (mobile): toggle between camera and form mode, fields match dashboard columns.
- Build the manual entry form (web): inline row creation or modal.
- Implement duplicate detection: flag contacts with matching email/phone within the same dashboard.

### Phase 6: Export and Usage

- Implement CSV export (web): export dashboard contacts respecting column config.
- Build usage summary display (web: org settings, mobile: pre-scan indicator).
- Implement plan limit enforcement for dashboards (max_dashboards) and members (max_members).
- Implement limit-reached messaging and upgrade prompts.

### Phase 7: Stripe Billing

- Create Stripe Products and Prices mirroring the plans table.
- Implement Stripe Checkout session creation for plan upgrades.
- Implement Stripe Customer Portal session creation for payment management.
- Build Stripe webhook handler for subscription lifecycle events (update plan_id on changes).
- Add stripe_customer_id to organization on first checkout.
- Test the full upgrade, downgrade, and cancellation flows.

### Phase 8: Polish and Launch Prep

- End-to-end testing of all core flows.
- Error handling review: scan failures, network errors, edge cases.
- Performance review: dashboard load times, scan processing latency.
- Mobile build via Expo EAS (iOS and Android).
- Vercel production deployment configuration.
- Environment variable audit.

