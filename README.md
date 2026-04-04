# UserHub — User Management System

A full-stack user management application built with **Next.js 14**, **Prisma ORM**, **TypeScript**, and **Tailwind CSS**.

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Frontend    | Next.js 14 (App Router), React 18   |
| Styling     | Tailwind CSS, Custom CSS            |
| Language    | TypeScript                          |
| Backend     | Next.js API Routes (Node.js)        |
| ORM         | Prisma 5                            |
| Database    | PostgreSQL (or MySQL)               |
| Auth        | JWT via `jose`, HTTP-only cookies   |
| Icons       | React Icons (Feather set)           |
| Toast       | react-hot-toast                     |
| Fonts       | Syne (display), DM Sans (body), JetBrains Mono |

---

## Features

- **Authentication** — Hardcoded login (`admin@company.com` / `admin123`), JWT stored in HTTP-only cookie
- **Dashboard** — Stats cards, paginated user table with search, filter (role/status), sort
- **User Detail** — Full profile page per user with role-based privilege display
- **CRUD** — Create, view, edit, delete users with validation and toast notifications
- **Responsive** — Works on mobile, tablet and desktop
- **Loading states** — Skeleton loaders and spinner states throughout

---

## Setup Instructions

### 1. Clone & Install

```bash
git clone <repo>
cd user-mgmt
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
# PostgreSQL
DATABASE_URL="postgresql://postgres:password@localhost:5432/user_management"

# Generate with: openssl rand -base64 32
NEXTAUTH_SECRET="your-super-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# Hardcoded admin credentials
ADMIN_EMAIL="admin@company.com"
ADMIN_PASSWORD="admin123"
```

### 3. Database Setup

```bash
# Generate Prisma client
npm run db:generate

# Push schema to database
npm run db:push

# (Optional) Seed with sample users
npm run db:seed
```

### 4. Run Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

---

## API Endpoints

| Method   | Endpoint          | Description          | Auth |
|----------|-------------------|----------------------|------|
| `POST`   | `/api/auth/login` | Login, sets cookie   | No   |
| `POST`   | `/api/auth/logout`| Clears cookie        | No   |
| `GET`    | `/api/users`      | Paginated user list  | Yes  |
| `POST`   | `/api/users`      | Create a user        | Yes  |
| `GET`    | `/api/users/:id`  | Get user by ID       | Yes  |
| `PUT`    | `/api/users/:id`  | Update user          | Yes  |
| `DELETE` | `/api/users/:id`  | Delete user          | Yes  |

### GET /api/users Query Parameters

| Param       | Type   | Description                              |
|-------------|--------|------------------------------------------|
| `page`      | number | Page number (default: 1)                 |
| `pageSize`  | number | Results per page (default: 10, max: 100) |
| `search`    | string | Search name, email, department           |
| `role`      | string | Filter by `Admin` or `User`              |
| `status`    | string | Filter by `Active` or `Inactive`         |
| `sortBy`    | string | `name`, `email`, `role`, `createdAt`     |
| `sortOrder` | string | `asc` or `desc`                          |

---

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── login/route.ts
│   │   │   └── logout/route.ts
│   │   └── users/
│   │       ├── route.ts              # GET all, POST
│   │       └── [id]/route.ts         # GET one, PUT, DELETE
│   ├── dashboard/
│   │   ├── layout.tsx                # Auth-protected layout
│   │   ├── page.tsx                  # Main dashboard
│   │   └── users/
│   │       ├── new/page.tsx          # Create user
│   │       └── [id]/
│   │           ├── page.tsx          # User detail
│   │           └── edit/page.tsx     # Edit user
│   ├── login/page.tsx
│   ├── layout.tsx
│   ├── globals.css
│   └── page.tsx                      # Root redirect
├── components/
│   ├── Sidebar.tsx
│   ├── TopBar.tsx
│   ├── UserForm.tsx
│   └── DeleteModal.tsx
├── lib/
│   ├── prisma.ts
│   ├── auth.ts
│   ├── api-client.ts
│   └── utils.ts
├── types/index.ts
└── middleware.ts
prisma/
├── schema.prisma
└── seed.ts
```

---

## Login Credentials

| Field    | Value                  |
|----------|------------------------|
| Email    | `admin@company.com`    |
| Password | `admin123`             |

---

## Database Schema

```prisma
model User {
  id         Int      @id @default(autoincrement())
  name       String
  email      String   @unique
  role       String   @default("User")      // "Admin" | "User"
  phone      String?
  department String?
  status     String   @default("Active")    // "Active" | "Inactive"
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}
```

---

## Scripts

```bash
npm run dev          # Start dev server
npm run build        # Production build
npm run db:generate  # Generate Prisma client
npm run db:push      # Sync schema to DB (no migration)
npm run db:migrate   # Create and run migration
npm run db:studio    # Open Prisma Studio GUI
npm run db:seed      # Seed sample data
```
