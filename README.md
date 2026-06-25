# FreelancePro Platform

A complete freelance platform system built with **Vue 3** + **Rust (Axum)**, designed for tech professionals in security, development, and consulting.

## Architecture

```
freelance-platform/
├── backend/          # Rust (Axum) API server
├── apps/
│   ├── public-website/    # Marketing + SEO site (Vue 3)
│   ├── client-portal/     # Client interaction portal (Vue 3)
│   └── admin-dashboard/   # Internal workspace (Vue 3)
```

## Tech Stack

- **Backend**: Rust, Axum, SQLite, JWT authentication
- **Frontend**: Vue 3, TypeScript, Tailwind CSS, Pinia, Vue Router
- **Icons**: Lucide Vue Next
- **HTTP Client**: Axios with auth interceptors

## Quick Start

### Backend
```bash
cd backend
cp .env.example .env  # Configure your environment
cargo run
# Server starts at http://localhost:8000
```

Default admin credentials: `admin@freelance.local` / `admin123`

### Frontends
```bash
# Public Website
cd apps/public-website && npm install && npm run dev
# → http://localhost:5173

# Client Portal
cd apps/client-portal && npm install && npm run dev
# → http://localhost:5174

# Admin Dashboard
cd apps/admin-dashboard && npm install && npm run dev
# → http://localhost:5175
```

## API Modules

| Module | Description |
|--------|-------------|
| Auth | JWT login, role-based access (admin/client) |
| Clients | CRUD client management |
| Projects | Portfolio with public/private visibility |
| Blog | Post management with publish/draft states |
| Services | Service catalog with rate types |
| Invoices | Invoice generation with line items |
| Messages | Conversation-based messaging |
| Contact | Public contact form submissions |
| Analytics | Dashboard stats for admin and clients |

## Security Features

- JWT-based authentication with role separation
- CORS configuration for cross-origin requests
- Password hashing with bcrypt
- SQL injection prevention via parameterized queries
- Admin-only route protection
- Audit-ready database schema

## Environment Variables

### Backend (.env)
```
DATABASE_URL=data.db
JWT_SECRET=your-secret-key
SERVER_PORT=8000
```

### Frontends (.env)
```
VITE_API_URL=http://localhost:8000
```

## License

MIT
# freelance-platform-postgres
