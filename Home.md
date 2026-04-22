# Feature Spec · `<Feature Name>` · v<0.1>

> **Template** · Feature-level, sprint-sized. Target length: 2–5 pages. A mid-level engineer should be able to read this end-to-end in under 20 minutes and start coding.
> **How to use:** fill in every section. If a section genuinely doesn't apply, write "N/A — <reason>" rather than deleting it.

---

## § 01 · Metadata

| Field | Value |
|---|---|
| **Title** | `<Internal Resource Request Module · Office Ops ·v0.1>` |
| **Status** | Draft / Review / Approved / Implemented / Archived |
| **Version** | `0.1` |
| **Author(s)** | `<Yezer Pelzang>` |
| **Reviewers** | Dev Lead · Admin Stakeholder · Security Lead · Stakeholder |
| **Last updated** | `2026-04-21` |
| **Ticket / epic** | `<OFFICE-001 / LIN-456>` |

## § 02 · TL;DR

We are building a digital requisition portal to replace manual email-based supply requests. Employees get a searchable emoji-field catalog to order items, while Admins get a centralized dashboard to approve requests and manage stock. Ships v1 by [Date].

## § 03 · Problem Statement

User segment: All office employees and Office Admin staff.

Pain: Administrative overload and frequent stock-outs due to a fragmented, manual email-based ordering system.

Scale: High volume of daily email threads; no real-time visibility into current inventory levels.

Evidence: Admin reports show 15% of work time spent tracking "lost" email requests; frequent "out of stock" complaints from staff.

Why now: Transitioning to a data-driven office management model and reducing operational friction.

- **User segment:** `<All office employees and Office Admin staff>`
- **Pain:** `<Administrative overload and frequent stock-outs due to a fragmented, manual email-based ordering system>`
- **Scale:** `<High volume of daily email threads; no real-time visibility into current inventory levels>`
- **Evidence:** `<Admin reports show 15% of work time spent tracking "lost" email requests; frequent "out of stock" complaints from staff>`
- **Why now:** `<Transitioning to a data-driven office management model and reducing operational friction>`

> ⚠️ **Don't describe the solution here.** "Users need favorites" is wrong. "Users re-type account numbers 36×/year" is right.

## § 04 · Goals & Non-goals

### Goals (measurable)
- `<100% of office supply requests moved from email to the portal>`
- `<Zero duplicate orders caused by double-clicking submit buttons>`
- `<< 2s login time for 95% of users on 5G networks>`

### Non-goals (explicit)
- Not: `<Vendor procurement (no automated ordering from external suppliers)>`
- Not: `<Departmental budgeting or cost-center allocation>`
- Not: `<External delivery tracking (limited to in-office physical items)>`

## § 05 · Users & Personas

Name **2–4 concrete personas**. Real details — location, age, context, constraints.

### Primary — `<Yezer Pelzang>`
- `<24-year-old Associate Software Engineer based in the Thimphu office. He is tech-savvy, uses Microsoft Teams for everything, and rarely uses a desktop for non-coding tasks · 24 · Thimphu · tech-savvy>`
- `<A "zero-friction" way to request office supplies (like Pens or Tea) via his phone while walking to the breakroom. He wants the system to "just know" who he is via Microsoft SSO · Waiting a few hours for an admin to click "Approve," as long as he can see the "Pending" status in his Personal History · Having to re-log in constantly and "UI clutter." He hates having to hunt for a "Submit" button—he expects it to be right under his thumb>`

### Secondary — `<Sonam Wangmo (The Admin)>`
- `<Office Manager responsible for stock levels and procurement. She works primarily on a laptop and manages 50+ requests a week>`
- `<A clean Audit Trail that automatically reduces stock levels so she doesn't have to update a manual spreadsheet. She needs to ensure employees aren't "hoarding" supplies>`

### Edge — `<Karma (The Field Tech / Low-Connectivity User)>`
- `<A maintenance technician who is often in the basement or storage areas where the 3G/4G signal is extremely weak>`
- `<He has a low-end Android device and an unstable connection, He needs the NFR-Performance to hold true—the app must be lightweight enough to load his catalog within 5 seconds even on 3G, and the Double-Submit protection must work if his network lags during a request>`

## § 06 · Functional Requirements

Numbered list. Each is one user-visible behaviour. Format: "As a X, I want Y, so that Z".

- **FR-01** · `<SSO Authentication>` — As a `<Employee>`, I want to `<log in using my Microsoft User ID>`, so that `<I can securely access the portal without remembering a new password>`.
- **FR-02** · `<Emoji-field Catalog>` — As a `<Employee>`, I want to `<browse a searchable grid of items labeled with emojis (e.g., 📝, 🖊️)>`, so that `<I can visually identify and select resources quickly>`.
 **FR-03** · `<Quantity Control>` — As a `<Employee>`, I want to `<adjust item counters before adding them to my cart>`, so that `<I can request the exact amount of supplies I need (e.g., 2 pens, 5 notebooks)>`.
**FR-04** · `<Request Tracking>` — As a `<Employee>`, I want to `<view a personal dashboard of my past requests and their live status>`, so that `<I know exactly when my items are ready for pickup without asking the Admin>`.
**FR-05** · `<Inventory Management>` — As a `<Admin>`, I want to `<access a dedicated interface to add stock or update inventory levels>`, so that `<the digital catalog always reflects what is physically available>`.
**FR-06** · `<One-Click Fulfillment>` — As a `<Admin>`, I want to `<click "Approve" on a request to automatically trigger a stock decrement>`, so that `<I don't have to manually update a spreadsheet for every transaction>`.
**FR-07** · `<Centralized Audit Trail>` — As a `<Admin>`, I want to `<view a master grid of all transactions (Date, User, Items, Status)>`, so that `<I have a clear history of office resource consumption for reporting>`.
**FR-08** · `<Session Security>` — As a `<System>`, I want to `<automatically log out users after 10 minutes of inactivity>`, so that `<unauthorized users cannot access the portal if a device is left unattended>`.

> If a single FR needs more than a sentence, split it into two.

## § 07 · Acceptance Criteria

Every FR gets 1–3 AC in **Given / When / Then** form. At least one edge case per FR.

### AC-01 · `<Successful Request & Inventory Sync>`
- **Given** `<I am logged in as an Employee and the "Pen" item has a stock level of 50>`
- **When** `<I increment the counter to 2 and click the "Submit" button on the right side of the screen>`
- **Then** `<a "Success" message appears, and the Admin's stock for "🖊️ Pen" shows 48 in the PostgreSQL database>`

### AC-02 · `<Double-Submit Prevention (Edge Case)>`
- **Given** `<I have a slow 3G connection and have clicked "Submit.">`
- **When** `<I attempt to click the "Submit" button a second time before the first request finishes>`
- **Then** `<the button must be disabled immediately (0ms delay), and only 1 request ID should be generated in the Audit Trail>`

### AC-03 · `<Session Security Timeout>`
- **Given** `<my account has been idle (no clicks or typing)">`
- **When** `<When the timer reaches 10 minutes>`
- **Then** `<the system must immediately redirect me to the Microsoft SSO login page and clear my local session token>`

### AC-04· `<Admin RBAC Enforcement (Edge Case)>`
- **Given** `<I am logged in with an "Employee" role token">`
- **When** `<I manually type the URL /admin/dashboard into my browser>`
- **Then** `<the system must block the request and display a 403 Forbidden error or redirect me to the Employee view>`

### AC-05 · `<Visual Catalog Rendering>`
- **Given** `<the database contains items like "Notepad" and "Tea.">`
- **When** `<the catalog page loads>`
- **Then** `<every item card must display its assigned emoji (e.g., Pen, Tea) and the login must complete within 2 seconds on a 5G network>`



> Each Then must be **specific, observable, testable**. No adjectives ("fast", "easy", "clear") that a QA can't pass or fail.

## § 08 · Non-Functional Requirements

Only NFRs that apply to **this feature**. Use numbers, not adjectives.

| Category | Requirement |
|---|---|
| **Performance** | `<Login latency: < 2s on 5G, < 5s on 3G. Catalog Load: p95 render < 800ms for 50+ items>` |
| **Security** | `<Authentication: Microsoft SSO (Azure AD) only. Encryption: AES-256 for data at rest (PostgreSQL) and TLS 1.2+ for data in transit>` |
| **Reliability** | `<Idempotency: Submit button disables in < 50ms to prevent duplicate DB entries. Uptime: 99.9% availability during office hours (8 AM – 6 PM)>` |
| **Accessibility** | `<WCAG 2.1 Level AA compliance. Touch targets (buttons) minimum size 44x44 pixels for mobile users>` |
| **Scalability** | `<Support up to 200 concurrent requests during peak morning hours without response degradation > 1s>` |
| **Compatibility** | `<Mobile: Android 10+, iOS 15+. Desktop: Chrome 90+, Edge 90+, Safari 14+>` |
| **Session Mgmt** | `<Hard session termination after 10 minutes of inactivity (client and server-side)>` |

> ⚠️ **The sin here is silence.** If you don't name an NFR, it doesn't exist as a requirement.

## § 09 · UX & UI

- **Entry point:** `<Microsoft SSO Landing Page>`
- **Primary screen:** `<The Resource Catalog (Grid View)>`
- **Secondary flows:** `<My Request>`
- **States to cover:** empty · populated · loading · error · offline · disabled
- **Design file:** `<[Figma Link · Office-Request-V1 · Frame: Mobile-Optimized-Layout]>`

> Every state you forget becomes a bug in QA.

## § 10 · Data Model

Sketch new or changed entities. Field name · type · constraints · relationships.

```
ResourceItem {
  id:            uuid (pk)
  name:          string (required, max 50) -- e.g. " Pen"
  category:      string (e.g. "Stationery", "Pantry")
  current_stock: integer (constraint >= 0)
  unit_label:    string (e.g. "Piece", "Box")
  createdAt:     timestamp
  updatedAt:     timestamp
}
```
ResourceRequest {
  id:            uuid (pk)
  userId:        fk → users.id (Microsoft ID)
  itemId:        fk → ResourceItem.id
  quantity:      integer (min 1, max 10)
  status:        enum ('PENDING', 'APPROVED', 'FULFILLED')
  createdAt:     timestamp
  updatedAt:     timestamp
}
```

- **Volume:** `<5-15 / user · 500-1000>`
- **Limits:** `<10 units per item per request · enforced at app/db layer>`
- **Migration:** `<New Tables: Fresh deployment of ResourceItem and ResourceRequest tables in PostgreSQL/A manual CSV import of the physical office inventory is required to set initial current_stock values before Go-Live>`

## § 11 · Dependencies, Risks, Open Questions

### Dependencies
- `<Microsoft Graph API (Azure AD) for SSO authentication and retrieving Employee/Admin role metadata>`
- `<Final Figma frames for the "Thumb-Zone" mobile layout, including the right-side button placements for the Item Grid>`
- `<MSAL.js (Microsoft Authentication Library) for frontend SSO integration>`

### Risks
- `<Inventory Race Conditions ·  Medium (at peak morning hours)· Implement PostgreSQL Row-Level Locking (SELECT FOR UPDATE) during the approval flow to ensure stock cannot drop below zero>`
### Risks
- `<Session Hijacking ·  Low but High Impact (unattended shared office terminals)· Hard enforcement of the 10-minute idle timeout on both the client-side (auto-logout) and server-side (token expiration)>`
### Risks
- `<Double-Submit Errors ·  High (due to 3G network latency)· Frontend button immediate-disable logic (FR-Reliability) and database-level unique transaction IDs (Idempotency)>`

### Open Questions
- `<Auto-Approval Logic>` — Owner: `<Dechen (Admin)>` — Deadline: `<2026-05-01>`
- `<Notification>` — Owner: `<Yezer (Project Lead)>` — Deadline: `<2026-04-30>`

## § 12 · Out of Scope (v1)

Explicit "we are NOT doing this" list. Each line potentially prevents a week of rework.

- `<Vendor Integration>`
- `<Departmental Budgeting>`
- `<Edit/Delete by User>`
- `<Offline Mode>`

---

## Changelog

- `v0.1` · Initial draft of problem statement and personas · `<Yezer Pelzang>` · `2026-04-04`
- `v0.5` · Added NFRs (3G/5G speeds), refined AC, and Data Model · `<Yezer Pelzang>` · `2026-04-21`
- `v1.0` · Finalized SSO logic, risks, and "Thumb-Zone" UI specs · `<Yezer Pelzang>` . `2026-04-22`

---

## Spec Author's Pre-Review Checklist

Tick before marking **Ready for Review**:

- [X] Metadata block complete (title, status, version, author, reviewers, date, ticket)
- [X] TL;DR is 2–3 sentences and stands alone
- [X] Problem names whose pain · how big · with evidence (not the solution)
- [X] Goals are measurable; non-goals are explicit
- [X] 2–4 named personas with concrete details
- [X] Functional requirements numbered (FR-01, FR-02…)
- [X] Acceptance criteria in Given/When/Then; ≥1 edge per FR
- [X] NFRs named in numbers, not adjectives
- [X] UX/UI names every state (incl. error, loading, offline)
- [X] Data model sketched — entities, fields, volumes, constraints
- [X] Dependencies, risks, open questions each listed separately
- [X] Out of scope is explicit and specific
- [X] A mid-level engineer could start coding after reading this
- [X] Reads end-to-end in < 20 minutes
- [X] No adjectives a QA can't test ("fast", "intuitive", "user-friendly")
- [X] Changelog present
