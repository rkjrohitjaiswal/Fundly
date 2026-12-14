# Fundly — Peer-to-Peer Lending Platform

<p align="center">
  <strong>Peer-to-peer lending, made simple.</strong><br />
  A transparent lending and borrowing platform for managing personal loans, negotiating terms, and tracking repayments.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5%2B-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white" alt="Vite" />
</p>

## Overview

**Fundly** is a peer-to-peer (P2P) lending application that brings borrowers and lenders together through a structured, transparent loan workflow. It supports lending between connected friends as well as opportunities in a public marketplace, giving participants a clear view of proposed terms, repayment expectations, negotiations, and loan progress.

The platform is designed around clarity and accountability: loan terms are calculated by a dedicated backend amortization engine, offers can move through a defined negotiation lifecycle, and repayments are reflected in a payment schedule.

## Key Features

### Peer-to-Peer Lending
- Create loan offers as a lender or submit borrowing requests.
- Support lending between friends and with users discovered through the public marketplace.
- View lending and borrowing activity from dedicated dashboard sections.
- Track the lifecycle of each loan from proposal through completion.

### Public Loan Marketplace
- Browse available lending offers and borrowing requests.
- Switch between lending and borrowing marketplace views.
- Search listings by user display name, purpose, or public identifier.
- Present public listing information without exposing private contact details or financial history.

### Friends & Connections
- Build a personal circle of connected users.
- Invite and connect with other users through invitation codes.
- Track pending, active, and removed connection states.
- View connection details and related lending activity.

### Loan Negotiation
- Review proposed loan terms and submit counter-offers.
- Maintain a negotiation history for each loan.
- Compare changes to principal, interest rate, duration, payment frequency, and repayment values.
- Finalize an agreed offer through a dedicated loan finalization flow.

### Loan Calculator & Amortization
- Calculate repayment estimates using principal, annual interest rate, duration, and payment frequency.
- Support weekly, bi-weekly, and monthly repayment schedules.
- Support zero-interest loans.
- Calculate periodic payments, total interest, and total repayment.
- Generate a detailed schedule showing principal, interest, due date, payment amount, and remaining balance.
- Apply cent-level rounding and adjust the final installment to clear the remaining balance.

### Repayment Tracking
- Record repayments against active loans.
- Track paid, pending, and overdue schedule entries.
- Maintain repaid, recovered, and outstanding balances.
- View payment history and upcoming repayment obligations.

### Notifications & Account Management
- Receive in-app notifications related to loan and connection activity.
- Mark notifications as read and review notification history.
- Manage user profile information.
- Use authenticated areas for personal lending, borrowing, connections, loans, calculator, and notifications.

## Application Modules

| Module | Description |
|---|---|
| Dashboard | Overview of the user's lending and borrowing activity. |
| Lending | Manage offers created by a lender and review lending activity. |
| Borrowing | Explore and manage borrowing requests. |
| Marketplace | Discover public lending offers and borrowing requests. |
| Friends Circle | Manage user connections and invitations. |
| Loan Details | Review loan terms, status, negotiation history, and repayment progress. |
| Loan Creation | Prepare a loan offer or borrowing request with configurable terms. |
| Loan Calculator | Preview repayment values and amortization schedules. |
| Notifications | Review updates related to account and loan activity. |
| Profile | View and manage account details. |

## Technology Stack

### Frontend

- **React 19** — Component-based user interface.
- **TypeScript** — Static typing across application modules.
- **Vite** — Frontend development and production build tooling.
- **React Router 7** — Client-side routing and protected application routes.
- **Tailwind CSS 4** — Utility-first styling.
- **Motion** — UI motion and interaction effects.
- **Lucide React** — Interface iconography.
- **Axios** — HTTP communication with the backend API.

### Backend

- **Node.js** — JavaScript runtime.
- **Express 4** — REST API and server middleware.
- **TypeScript** — Typed backend controllers, services, and data models.
- **Mongoose** — MongoDB object modelling and persistence.
- **JSON Web Token (JWT)** — Authentication token handling.
- **bcryptjs** — Password hashing and comparison.
- **cookie-parser** — Cookie parsing middleware.

### Deployment & Build Infrastructure

- **Netlify Functions** — Serverless API integration.
- **serverless-http** — Express application integration with serverless environments.
- **esbuild** — Backend bundling.
- **Vite** — Frontend asset bundling.

## Architecture

Fundly follows a client–server architecture with a React frontend communicating with an Express REST API. Backend routes delegate application operations to controllers, while repositories and Mongoose models manage data access. Financial calculations are isolated in a dedicated loan-calculation service so that repayment previews and persisted loan schedules use the backend calculation logic.

```text
Fundly
│
├── Frontend (React + TypeScript)
│   ├── Pages and route views
│   ├── Reusable UI components
│   ├── Authentication context
│   ├── API service layer
│   └── Shared types and utilities
│
├── Backend (Node.js + Express)
│   ├── REST API routes
│   ├── Controllers
│   ├── Authentication middleware
│   ├── Data models and repositories
│   ├── Loan calculation service
│   └── Database configuration
│
└── Persistence
    └── MongoDB through Mongoose
```

## Loan Lifecycle

A loan moves through explicit states so that both participants can follow its progress.

```text
PENDING
   │
   ├── Negotiation begins ──> BARGAINING
   │                            │
   │                            └── Agreed terms ──> FINAL OFFER
   │                                                   │
   └───────────────────────────────────────────────────┘
                               │
                               v
                             ACTIVE
                               │
                               v
                           COMPLETED
```

Depending on the action taken, a loan may also be marked as **DECLINED** or **CANCELLED**. The application records negotiation proposals and maintains the loan's repayment schedule as payments are applied.

## Financial Calculation Engine

Fundly includes a deterministic amortization engine implemented on the backend. It calculates periodic interest and repayment amounts based on the selected payment frequency.

The calculation engine supports:

- Annual interest rates converted into weekly, bi-weekly, or monthly periodic rates.
- Standard amortized payment calculations.
- Zero-interest repayment calculations.
- Schedule generation with principal and interest breakdowns.
- Running outstanding-balance calculations.
- Final-payment adjustment to account for currency rounding differences.
- Repayment application against pending or overdue schedule entries.

The generated schedule is the basis for total interest, total repayment, and payment-level tracking.

## Data Model

The persistence layer is organized around the following primary entities:

| Entity | Responsibility |
|---|---|
| `User` | Account identity, email, password hash, and profile image. |
| `FriendConnection` | User-to-user connections, invitation codes, and connection status. |
| `Loan` | Loan participants, relationship type, financial terms, lifecycle status, and repayment schedule. |
| `LoanPayment` | Individual repayment records and payment status. |
| `LoanNegotiation` | Counter-offers and proposed loan terms associated with a loan. |
| `Notification` | User notifications and their read state. |

## Project Structure

```text
.
├── client/
│   └── src/
│       ├── components/       # Reusable interface components
│       ├── hooks/            # Authentication and shared React hooks
│       ├── pages/            # Application pages and route views
│       ├── services/         # Frontend API communication
│       ├── types/            # Shared TypeScript interfaces
│       └── utils/            # Formatting and utility functions
│
├── server/
│   └── src/
│       ├── config/           # Database configuration
│       ├── controllers/      # Request handlers and business operations
│       ├── middleware/       # Authentication and request middleware
│       ├── models/           # Schemas, repositories, and data access
│       ├── routes/           # REST API route definitions
│       ├── services/         # Domain services, including loan calculations
│       └── utils/            # Authentication and seed-data utilities
│
├── netlify/
│   └── functions/            # Serverless API entry point
│
├── public/                  # Static public assets
├── src/                     # Application entry point and global styles
├── server.ts                # Server entry point
├── netlify.toml             # Netlify configuration
├── package.json             # Project dependencies and scripts
└── tsconfig.json            # TypeScript configuration
```

## API Domains

The backend exposes REST endpoints grouped by application domain:

| Base path | Responsibility |
|---|---|
| `/api/auth` | User registration, sign-in, and authentication. |
| `/api/users` | User profile and user-related operations. |
| `/api/friends` | Friend connections and invitations. |
| `/api/loans` | Loan creation, retrieval, lifecycle actions, and calculation previews. |
| `/api/loans/:id/negotiations` | Loan counter-offers and negotiation history. |
| `/api/loans/:id/payments` | Loan repayment records and payment history. |
| `/api/notifications` | User notification operations. |
| `/api/marketplace` | Public lending offers and borrowing requests. |

## Authentication & Data Handling

- Authentication is applied to protected application routes and private API operations.
- Passwords are stored as hashes using `bcryptjs` rather than as plain text.
- JWT-based authentication is used by the backend authentication layer.
- Public marketplace responses are sanitized to avoid returning private contact details and financial history.
- Mongoose schemas define entity fields, validation rules, relationships, timestamps, and indexes.

## Design Principles

- **Transparency:** Make loan terms, interest, repayment totals, and schedules visible.
- **Accountability:** Keep negotiation and repayment activity associated with the relevant loan.
- **Predictability:** Use a consistent backend calculation engine for repayment schedules.
- **Privacy-conscious discovery:** Separate public marketplace information from private account data.
- **Modularity:** Organize the application into reusable UI components and focused backend domains.

## Current Scope

Fundly's codebase includes account authentication, friend connections, public marketplace listings, loan creation and management, loan negotiation, repayment tracking, notifications, profile management, and deterministic amortization calculations. The repository also includes a Netlify serverless API entry point and database-backed models with an in-memory fallback data store.

## License

No license is currently specified in this repository. All rights remain with the respective copyright holder unless a license is added.

---

<p align="center">
  <strong>Fundly</strong><br />
  Making peer-to-peer lending clearer, more structured, and easier to manage.
</p>
```

## Suggested GitHub Topics

`peer-to-peer-lending` `p2p-lending` `fintech` `lending-platform` `loan-management` `loan-calculator` `amortization` `repayment-tracking` `negotiation-system` `marketplace` `react` `typescript` `nodejs` `express` `mongodb` `mongoose` `tailwindcss` `vite` `netlify-functions`
