# MysteryVault Interactive Detective Gaming Platform

**Category:** Web Development


## Context

MysteryVault Interactive is building a browser-based detective gaming platform that lets players investigate criminal cases by examining evidence, identifying clues, and submitting verdicts. The platform targets casual and puzzle-game audiences who play in short sessions on desktop and mobile browsers. This milestone covers the core web application with at least three fully playable detective cases, the supporting gameplay systems, and an administrative panel for managing cases and leaderboard data.

This milestone is a single-region web deployment. It does not include native mobile apps, real-money competitions, or multiplayer real-time features.


## Project Information

| Field | Details |
|---|---|
| Category | Web Development |
| Project Type | Browser-Based Detective Gaming Platform |
| Client / Brand | MysteryVault Interactive |
| Platform / Medium | Responsive Web Application (React + Node.js) |
| Deliverable Type | Source Code (.zip) + Documentation (.md) + PRD (.docx) |
| Primary Goal | Deliver a playable detective case investigation flow with accounts, scoring, and a leaderboard |


## Main Goal

Build a responsive web application where a registered player can select a detective case, examine digital evidence items, mark and track clues, submit a final verdict, and view their score on a global leaderboard. An administrator must be able to create and manage cases, evidence items, and clues through a separate admin interface.

1. Player-facing gameplay flow: homepage, case selection, evidence room, clue board, verdict submission
2. Account system with registration, login, and progress tracking
3. Scoring system tied to verdict accuracy and clue discovery
4. Global leaderboard ranked by total score
5. Administrative panel for case, evidence, and clue management


## About MysteryVault Interactive

MysteryVault Interactive is a six-person gaming and entertainment studio that builds browser-based mystery and detective experiences. The studio has no existing live web product; this is its first platform build. The studio has selected a placeholder logo (provided in the reference assets) and a fixed color palette but has no existing component library, design system, or codebase.

**Brand tone:** investigative, focused, minimal
**Brand line / tagline:** `Every Detail Matters.`


## Requirements

You will build a full-stack web application consisting of a player-facing game client and an admin management panel, backed by a shared database.

### Core Gameplay Features

1. The homepage displays the platform name, tagline, a "Start Investigation" call-to-action button, and a preview of the featured case.
2. The case selection screen lists at least three detective cases, each shown with a title, a short synopsis (40-80 words), a difficulty label (Easy, Medium, Hard), and a "Begin Case" button.
3. Selecting a case opens the Evidence Room screen, which displays a grid of at least six evidence items per case (documents, photos, or objects represented as image cards).
4. Clicking an evidence item opens a detail view showing a larger image, a text description, and a "Mark as Reviewed" toggle.
5. The Clue Board screen displays all clues unlocked by the player for the current case, each shown as a card with a clue title and clue text.
6. Clues are unlocked automatically when their linked evidence item is marked as reviewed.
7. The Verdict Submission screen presents a form with a dropdown to select the suspect, a dropdown to select the means, and a dropdown to select the motive.
8. Submitting a verdict locks the case for that player and displays a result screen showing whether each of the three selections (suspect, means, motive) was correct or incorrect.
9. The platform calculates a numeric score for each completed case based on the number of correct verdict selections and the number of evidence items reviewed before submission.

### Account System

- Players register using an email address, a username, and a password.
- Passwords are hashed before storage using bcrypt with a minimum cost factor of 10.
- Registered players can log in and log out, with sessions persisted using JSON Web Tokens.
- Each player has a profile page showing their username, total score across all completed cases, and a list of completed case titles with individual scores.

### Leaderboard System

- The leaderboard screen lists all players ranked by total score in descending order.
- Each leaderboard row displays rank number, username, and total score.
- The leaderboard updates the displayed ranking immediately after a player submits a verdict, without requiring a full page reload.
- The leaderboard table paginates at 20 entries per page.

### Admin Panel

- The admin panel is accessible only to accounts with an `admin` role flag set to `true` in the database.
- Admin users can create a new case by entering a title, synopsis, difficulty label, and correct verdict (suspect, means, motive).
- Admin users can add evidence items to a case, each with an uploaded image, a text description, and an optional linked clue.
- Admin users can delete existing cases, evidence items, and clues.
- Admin users can view a table of all registered players with their total scores.


## Visual & Technical Specs

### Dimensions / Sizing

- **Layout breakpoints:** Mobile 320-767px (single column), Tablet 768-1023px (two-column evidence grid), Desktop 1024px+ (three-column evidence grid)
- **Evidence card image size:** 320 × 240 px within the grid, 800 × 600 px in the detail view
- **Resolution:** Web-standard 72 DPI for all UI assets

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | Inter, Bold | Used for screen titles and case titles |
| Body | Inter, Regular | Used for descriptions, clue text, and form labels |
| Monospace accents | Roboto Mono, Regular | Used for evidence ID tags and score numbers |

**Not allowed:** script fonts, handwriting fonts, decorative display fonts

### Colors

| Purpose | Color name | Hex |
|---|---|---|
| Primary | Ink Navy | `#1B2A41` |
| Accent | Evidence Amber | `#E8A33D` |
| Background | Paper Grey | `#F4F2ED` |
| Text | Charcoal | `#2B2B2B` |

**Color rules:**
1. No gradients, glow effects, or drop shadows on buttons or cards.
2. Maximum 4 colors used across the entire UI, limited to the palette above plus white.
3. All interactive elements (buttons, links, toggles) use the Accent color for their active state.


## Technical Requirements

- **Frontend Framework:** React 18 with React Router for navigation
- **Backend Framework:** Node.js with Express
- **Database:** PostgreSQL
- **Authentication:** JSON Web Tokens with bcrypt password hashing
- **Hosting:** Deployable to a single Node.js server process serving both API and built frontend
- **Browser support:** Chrome, Edge, Firefox, Safari (latest two major versions)
- **Code quality:** Source code organized into separate folders for frontend, backend, and database scripts, with inline comments on all non-trivial functions.

### Allowed Tech Stack
1. React + Express + PostgreSQL (primary)
2. Vite for frontend build tooling
3. Tailwind CSS for styling

### Not Allowed
- Paid third-party plugins or themes
- Third-party authentication providers (Google, Facebook login, etc.)
- Real-money payment processing


## Folder Structure

```
project-root/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── assets/
│   └── public/
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── middleware/
├── database/
│   └── schema.sql
├── docs/
└── README.md
```

- `frontend/src/pages/` contains one component per screen (Home, CaseSelect, EvidenceRoom, ClueBoard, Verdict, Leaderboard, Profile, Admin).
- `frontend/src/components/` contains reusable UI elements (EvidenceCard, ClueCard, LeaderboardRow).
- `backend/routes/` defines API endpoints grouped by resource (auth, cases, evidence, clues, leaderboard, admin).
- `backend/models/` defines PostgreSQL data models for User, Case, Evidence, Clue, and Verdict.
- `database/schema.sql` contains the full table definitions and seed data for three demo cases.


## Deliverables

| ID | Deliverable | Type |
|---|---|---|
| D-01 | Player Web Application (Home, Case Select, Evidence Room, Clue Board, Verdict, Leaderboard, Profile) | Frontend |
| D-02 | Admin Panel (Case, Evidence, Clue, and Player Management) | Frontend |
| D-03 | Authentication API (Register, Login, Session Handling) | Backend |
| D-04 | Gameplay API (Cases, Evidence, Clues, Verdicts, Scoring) | Backend |
| D-05 | Leaderboard API with Real-Time Update on Submission | Backend |
| D-06 | Database Schema with 3 Seeded Demo Cases | Database |
| D-07 | README with Setup, Build, and Run Instructions | Documentation |

Deliverables must be measurable and testable against the Requirements and Acceptance Checklist sections of this document.


## File Formats

- Source Code: `.zip`
- Documentation: `.md`
- PRD: `.docx`
- Database Scripts: `.sql`
- UI Assets: `.png` / `.svg`


## Scope Boundaries

### DO
- Build all three player-facing core screens (Case Select, Evidence Room, Clue Board) plus Verdict, Leaderboard, and Profile screens.
- Build the Admin Panel for case, evidence, clue, and player management.
- Seed the platform with at least 3 playable detective cases, each containing evidence items and clues sufficient to support the gameplay flow.

### DO NOT
- Real-time multiplayer or chat features
- Native mobile applications (iOS/Android)
- Payment processing or real-money prize systems
- Social media login integrations


## Tool Requirements

- **Required tools:** Node.js 18+, PostgreSQL 14+, npm
- **Acceptable alternatives:** Yarn instead of npm
- **Forbidden:** Paid UI component libraries, paid icon packs


## Quality Control / Pre-Submission Checklist

1. [ ] All seven screens (Home, Case Select, Evidence Room, Clue Board, Verdict, Leaderboard, Profile) are implemented and reachable through navigation.
2. [ ] The Admin Panel is accessible only to accounts with `admin` set to `true`.
3. [ ] All 3 demo cases are seeded in the database with at least 6 evidence items and 4 clues each.
4. [ ] Passwords are stored as bcrypt hashes, never as plain text.
5. [ ] The leaderboard updates without a full page reload after verdict submission.
6. [ ] The application renders correctly at 320px, 768px, and 1024px+ widths.
7. [ ] The README contains setup, build, and run instructions that complete without errors on a fresh install.


## Acceptance Checklist

1. [ ] A new player can register, log in, and see an empty profile with zero completed cases.
2. [ ] A player can select a case, review at least 6 evidence items, and see clues unlock on the Clue Board as evidence is reviewed.
3. [ ] A player can submit a verdict and see a result screen indicating correctness for suspect, means, and motive individually.
4. [ ] A completed case appears on the player's profile with its score, and the player's total score updates on the leaderboard.
5. [ ] An admin account can create a new case with title, synopsis, difficulty, and correct verdict, and it appears in case selection for players.
6. [ ] An admin account can add an evidence item with an image and description to an existing case.
7. [ ] A non-admin account is denied access to the Admin Panel routes.
8. [ ] The leaderboard displays players ranked by descending total score, paginated at 20 per page.


## Evaluation Criteria

- All seven player-facing screens function and link together in the correct gameplay sequence (Home → Case Select → Evidence Room → Clue Board → Verdict → Result → Leaderboard/Profile).
- Clue unlock logic correctly ties each clue to its linked evidence item.
- Scoring calculation reflects both verdict accuracy and evidence review count.
- Admin role restriction is enforced on both frontend routes and backend API endpoints.
- Database schema matches the 5 entities described (User, Case, Evidence, Clue, Verdict) with correct relationships.
- Responsive layout breakpoints match the specified pixel values.


## Developer's Choices

| Decision | Accepted Options |
|---|---|
| State management approach | React Context, Redux, Zustand |
| Scoring formula weighting | You may define exact point values, provided both verdict accuracy and evidence review count contribute |
| Icon set | Any free icon library (e.g., Lucide, Feather) |


## Delivery Terms

- **Revisions included:** 2 rounds of minor revisions
- **Allowed revision types:** Layout adjustments, copy changes, color/style corrections, bug fixes
- **What does not count as a revision:** Adding new screens, new gameplay mechanics, or changing the database structure
- **Delivery method:** ZIP file under 1.5 GB containing full source code, database schema, and README


## Final Goal

A player opens the platform in a browser, registers an account, selects a detective case, reviews evidence items to unlock clues, submits a verdict, and immediately sees their result and updated position on the global leaderboard. An administrator can independently manage the pool of cases, evidence, and clues, and oversee the player list, all from a separate admin interface.