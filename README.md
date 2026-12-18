# Certification Approval Management System (FSD-31)

A full-stack **Certification Approval Management System** built with the MERN stack (MongoDB, Express.js, React.js, Node.js), featuring JWT authentication, strict role-based authorization (`APPLICANT` and `VERIFIER`), persistent MongoDB storage, and database-level atomic single-verification enforcement.

---

## Project Overview

Organizations frequently need a trustworthy workflow where applicants can submit professional certifications and authorized verifiers can audit, verify, or reject those credentials. This application implements the complete lifecycle end-to-end:

1. Users register and authenticate using hashed passwords (`bcryptjs`) and signed JSON Web Tokens (`JWT`).
2. **Applicants** submit certification requests (initially `PENDING`), track real-time statuses, and inspect verification remarks.
3. **Verifiers** review all submitted requests, inspect full certificate metadata, and issue a final `VERIFIED` or `REJECTED` decision with remarks.
4. **Atomic Single Verification**: Once a certification transitions from `PENDING` to `VERIFIED` or `REJECTED`, MongoDB's atomic `findOneAndUpdate` ensures it can never be processed a second time—even under simultaneous concurrent requests (returning `HTTP 409 Conflict`).

---

## Features

- **Authentication & Security**
  - Password hashing with `bcryptjs` (10 salt rounds)
  - JWT generation and Bearer token authorization
  - Authoritative role lookup from MongoDB on every protected request (never trusts client-supplied roles)
  - Protected frontend routes with automatic unauthenticated redirect to `/login` and `/unauthorized` guard
- **Applicant Capabilities**
  - Applicant dashboard with live summary cards (Total, Pending, Verified, Rejected)
  - Validated certification submission form (Certificate Name, Issuing Organization, Certificate Number, Issue Date, optional Expiry Date, Description)
  - Certification history table with status badges (`PENDING` yellow, `VERIFIED` green, `REJECTED` red) and verifier remarks
  - Detailed view for each submitted certification
- **Verifier Capabilities**
  - Verifier dashboard with system-wide summary statistics
  - Real-time search (applicant name/email, certificate name, organization, certificate number) and status filtering
  - Review detail page and confirmation modal before submitting `VERIFIED` or `REJECTED` decisions with remarks
  - Disabled action buttons for completed requests and database-enforced `409 Conflict` protection against duplicate or concurrent decisions
- **UI/UX**
  - Responsive blue-and-white dashboard with collapsible mobile sidebar navigation
  - Loading indicators, toast notifications, and confirmation dialogs

---

## Technology Stack

### Frontend
- **React.js** (with **Vite**)
- **JavaScript** (ES Modules / JSX)
- **React Router DOM** v7
- **Axios** (with request/response Bearer token interceptors)
- **Tailwind CSS** v4 (`@tailwindcss/vite`)
- **Lucide React** icons
- **React Context API** (`AuthContext`, `ToastContext`)

### Backend
- **Node.js** & **Express.js**
- **MongoDB** & **Mongoose**
- **JSON Web Token** (`jsonwebtoken`)
- **bcryptjs**
- **dotenv**
- **cors**

---

## User Roles and Permissions

| Capability | `APPLICANT` | `VERIFIER` |
| --- | :---: | :---: |
| Register & Log In | Yes | Yes |
| Access Applicant Dashboard & Submit Request | Yes | No (`403 Forbidden`) |
| View Own Certification Requests | Yes | N/A |
| Access Verifier Dashboard & View All Requests | No (`403 Forbidden`) | Yes |
| View Certification Details | Own only | All requests |
| Approve (`VERIFIED`) or Reject (`REJECTED`) Pending Request | No (`403 Forbidden`) | Yes (once per request) |

---

## Project Folder Structure

```text
certification-approval-system/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   └── certificationController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── errorMiddleware.js
│   │   └── roleMiddleware.js
│   ├── models/
│   │   ├── Certification.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── certificationRoutes.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── DashboardLayout.jsx
│   │   │   ├── DecisionModal.jsx
│   │   │   ├── LoadingSpinner.jsx
│   │   │   ├── StatsCard.jsx
│   │   │   └── StatusBadge.jsx
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── ToastContext.jsx
│   │   ├── pages/
│   │   │   ├── ApplicantDashboard.jsx
│   │   │   ├── CertificationDetailsPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── NotFoundPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── SubmitCertificationPage.jsx
│   │   │   ├── UnauthorizedPage.jsx
│   │   │   └── VerifierDashboard.jsx
│   │   ├── routes/
│   │   │   └── ProtectedRoute.jsx
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   └── certificationService.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── .gitignore
└── README.md
```

---

## Database Schema

### `User` Collection
| Field | Type | Constraints |
| --- | --- | --- |
| `name` | `String` | Required, trimmed, 2–100 chars |
| `email` | `String` | Required, unique, lowercase, valid email |
| `password` | `String` | Required, min 6 chars, hashed via `bcryptjs`, excluded by default (`select: false`) |
| `role` | `String` | Required, enum: `APPLICANT`, `VERIFIER` |
| `createdAt` / `updatedAt` | `Date` | Managed automatically via Mongoose `timestamps: true` |

### `Certification` Collection
| Field | Type | Constraints |
| --- | --- | --- |
| `applicant` | `ObjectId` | Reference to `User`, required, indexed |
| `certificateName` | `String` | Required, trimmed, 2–150 chars |
| `issuingOrganization` | `String` | Required, trimmed, 2–150 chars |
| `certificateNumber` | `String` | Required, trimmed, 2–100 chars |
| `issueDate` | `Date` | Required |
| `expiryDate` | `Date` | Optional; if provided, must be `>= issueDate` |
| `description` | `String` | Required, trimmed, 5–1000 chars |
| `status` | `String` | Enum: `PENDING`, `VERIFIED`, `REJECTED` (default: `PENDING`, indexed) |
| `verifiedBy` | `ObjectId` | Reference to `User`, optional (default: `null`) |
| `verificationRemarks` | `String` | Trimmed, max 500 chars (default: `""`) |
| `verifiedAt` | `Date` | Optional (default: `null`) |
| `createdAt` / `updatedAt` | `Date` | Managed automatically via Mongoose `timestamps: true` |

---

## API Endpoint Documentation

Base URL: `http://localhost:5000/api`

### Authentication Endpoints
| Method | Endpoint | Access | Description | Status Codes |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a new `APPLICANT` or `VERIFIER` | `201`, `400`, `409` |
| `POST` | `/api/auth/login` | Public | Authenticate user and return JWT + user profile | `200`, `400`, `401` |
| `GET` | `/api/auth/me` | Protected (JWT) | Return authenticated user details from DB | `200`, `401` |

### Certification Endpoints
| Method | Endpoint | Access | Description | Status Codes |
| --- | --- | --- | --- | --- |
| `POST` | `/api/certifications` | `APPLICANT` | Submit a new certification request (`status: PENDING`) | `201`, `400`, `401`, `403` |
| `GET` | `/api/certifications/my` | `APPLICANT` | Retrieve logged-in applicant's requests | `200`, `401`, `403` |
| `GET` | `/api/certifications` | `VERIFIER` | Retrieve all certification requests (`?status=&search=`) | `200`, `400`, `401`, `403` |
| `GET` | `/api/certifications/:id` | `APPLICANT` (own) / `VERIFIER` | View full details of a certification request | `200`, `400`, `401`, `403`, `404` |
| `PATCH` | `/api/certifications/:id/decision` | `VERIFIER` | Atomically set `VERIFIED` or `REJECTED` once | `200`, `400`, `401`, `403`, `404`, `409` |

#### Atomic Decision Payload (`PATCH /api/certifications/:id/decision`)
```json
{
  "decision": "VERIFIED",
  "remarks": "Verified against issuing organization registry."
}
```
- Uses `Certification.findOneAndUpdate({ _id: id, status: "PENDING" }, { $set: { ... } }, { new: true, runValidators: true })`.
- If a request has already been processed, returns `409 Conflict`:
```json
{
  "success": false,
  "message": "This certification has already been processed."
}
```

---

## Environment Variable Setup

### Backend (`backend/.env`)
Copy `backend/.env.example` to `backend/.env` and configure:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/certification_approval_db
JWT_SECRET=your_strong_secret_key
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
```

### Frontend (`frontend/.env`)
Copy `frontend/.env.example` to `frontend/.env` (optional; defaults to `http://localhost:5000/api`):

```env
VITE_API_URL=http://localhost:5000/api
```

---

## MongoDB Setup

1. **Local MongoDB**: Ensure MongoDB Community Server is installed and running on port `27017` (`mongodb://127.0.0.1:27017/certification_approval_db`).
2. **MongoDB Atlas**: Create a cluster, copy the SRV connection string, and assign it to `MONGO_URI` in `backend/.env`.

---

## Installation & Running Locally

### 1. Backend Setup
```bash
cd backend
npm install
cp .env.example .env   # On Windows PowerShell: Copy-Item .env.example .env
npm run dev            # Or: npm start
```
The backend API will run at `http://localhost:5000`.

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
The frontend application will run at `http://localhost:5173`.

---

## Testing Instructions

### Automated End-to-End API & Concurrency Test
With MongoDB running, execute the backend workflow test (or run manual curl/UI checks):
1. Register an `APPLICANT` and log in.
2. Submit a certification request and verify it persists in MongoDB with `status: PENDING`.
3. Register/log in as a `VERIFIER` and verify the request appears in `GET /api/certifications`.
4. Submit a `VERIFIED` decision and confirm status updates to `VERIFIED` with `verifiedBy`, `verificationRemarks`, and `verifiedAt`.
5. Attempt to verify or reject the same certification again -> confirm backend returns `HTTP 409`.
6. Submit two simultaneous `PATCH /api/certifications/:id/decision` requests (`Promise.all`) on a `PENDING` certification -> confirm exactly one returns `200` and the other returns `409`.
7. Verify unauthorized requests (`401`), invalid JWT (`401`), wrong-role access (`403`), duplicate email registration (`409`), and invalid payloads (`400`).

---

## Deployment URLs

- **Live Frontend URL**: `http://localhost:5173` *(local development — replace with your deployed Vercel/Netlify URL after deployment)*
- **Live Backend URL**: `http://localhost:5000` *(local development — replace with your deployed Render/Railway URL after deployment)*
