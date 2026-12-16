# Scholarship Matcher

A full-stack scholarship discovery and application portal. Students can create accounts, browse/filter scholarships, submit applications and upload supporting documents. Administrators can manage scholarships and review student applications.

## Stack
- Frontend: React, Vite, React Router, Axios, Lucide React, plain CSS
- Backend: Node.js, Express, MongoDB/Mongoose, JWT, bcrypt, Multer

## Features
- Student registration and login; administrator login
- Scholarship catalogue with eligibility, award, provider, deadline, category and external application URL
- Search and filter by category / study level
- Student dashboard with application status
- Apply with a short statement and supporting document uploads
- Admin dashboard to add/edit/delete scholarships and review applications
- Closing dates are stored as dates and displayed in the user's local date format

## Run locally
### Requirements
Node.js 18+ and MongoDB (local MongoDB or MongoDB Atlas).

### Backend
```bash
cd backend
cp .env.example .env
# Set MONGODB_URI and JWT_SECRET. Set ADMIN_EMAIL and ADMIN_PASSWORD.
npm install
npm run seed
npm run dev
```
Backend runs at http://localhost:5000.

### Frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```
Frontend runs at http://localhost:5173.

## Demo administrator
Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `backend/.env`. On startup the server creates/updates that admin account. Do not commit real credentials or `.env` files.

## Notes
- Seed records are clearly labelled sample data. Verify scholarship eligibility, deadlines, amounts and application links with the official provider before applying.
- Uploaded documents are stored in `backend/uploads` for local development. For production, use private object storage and authenticated download URLs.
- This starter includes basic JWT role checks. Before public deployment, add email verification, password reset, rate limiting, malware scanning for uploads, stronger audit logging, and production-grade storage/backup policies.
