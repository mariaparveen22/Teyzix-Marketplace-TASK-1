# Teyzix Marketplace — Multi-Vendor Service Marketplace Platform

A full-stack service marketplace where customers can browse services, hire providers, submit
service requests, and track project progress — built for the Teyzix Core Internship (FSWD-1).

## Tech Stack

- **Frontend:** React 19 (Vite), Tailwind CSS, Axios, React Router, react-hot-toast, lucide-react
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (MongoDB Atlas) via Mongoose
- **Authentication:** JWT + bcrypt (role-based: customer, provider, admin)
- **File Uploads:** Multer + Cloudinary (profile pictures, portfolio items, service images)

## Features

- Authentication & Authorization (register, login, logout, JWT, role-based access)
- Service provider profiles (bio, skills, experience, hourly rate, portfolio with image upload)
- Service listings (CRUD, categories, pricing, delivery time, images)
- Service request system (search, filter, category, requirements, budget, deadline)
- Project tracking workflow: **Pending → Accepted → In Progress → Completed → Delivered**
  (plus Rejected / Cancelled)
- Review & rating system (1–5 stars, feedback, automatically averaged provider rating)
- Dashboards:
  - **Customer:** active requests, completed projects, profile
  - **Provider:** earnings overview, active projects, pending requests, listings, portfolio
  - **Admin:** user / service / project statistics, user & listing management
- Fully responsive UI (desktop, tablet, mobile)

## Project Structure

```
marketplace/
├── backend/
│   ├── config/        # DB & Cloudinary config
│   ├── controllers/    # Route handlers
│   ├── middleware/      # Auth, error handling, file upload
│   ├── models/        # Mongoose schemas
│   ├── routes/        # Express routers
│   ├── utils/          # JWT helper + seed script
│   └── server.js
└── frontend/
    └── src/
        ├── api/         # Axios instance
        ├── components/   # Reusable UI components
        ├── context/      # Auth context
        └── pages/        # Public, auth, customer, provider, admin pages
```

## Setup Instructions

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env   # then fill in your MongoDB Atlas URI, JWT secret, Cloudinary keys
npm run dev            # starts on http://localhost:5000
```

Optional: seed sample data (admin, providers, customers, services):

```bash
npm run seed
```

Seeded accounts:

| Role     | Email                          | Password    |
|----------|--------------------------------|-------------|
| Admin    | admin@marketplace.com           | admin123    |
| Provider | ali.provider@marketplace.com    | password123 |
| Provider | sara.provider@marketplace.com   | password123 |
| Customer | bilal.customer@marketplace.com  | password123 |

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env   # set VITE_API_URL if backend isn't on localhost:5000
npm run dev            # starts on http://localhost:5173
```

## Environment Variables

### Backend (`backend/.env`)

```
PORT=5000
MONGO_URI=<your MongoDB Atlas connection string>
JWT_SECRET=<your secret>
JWT_EXPIRE=7d
CLOUDINARY_CLOUD_NAME=<your cloudinary cloud name>
CLOUDINARY_API_KEY=<your cloudinary api key>
CLOUDINARY_API_SECRET=<your cloudinary api secret>
CLIENT_URL=http://localhost:5173
```

### Frontend (`frontend/.env`)

```
VITE_API_URL=http://localhost:5000/api
```

## API Documentation

See [`backend/API_DOCS.md`](backend/API_DOCS.md) for the full list of endpoints.

## Database Schema

See [`backend/DATABASE_SCHEMA.md`](backend/DATABASE_SCHEMA.md) for collection structures and
relationships.

## Notes

- Bonus features (real-time chat, email notifications, Stripe payments, dark mode, activity
  logs) were not implemented to keep the core deliverable focused and complete; they can be
  added as future enhancements.
- This project is an original implementation built for the Teyzix Core Internship task FSWD-1.
