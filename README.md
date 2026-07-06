# StreamVerse Pro

A premium enterprise OTT streaming platform with a powerful super admin panel.

## Features

### User Features
- Browse movies, TV shows, anime, live TV
- Watch with HLS video player
- Search with voice support
- User profiles with PIN protection
- Watch history and watchlist
- Download manager
- Subscription plans with multiple payment gateways
- Multi-language support

### Admin Features
- Real-time analytics dashboard
- User management (CRUD, suspend, ban, login-as-user)
- Content management (movies, series, anime, live TV)
- Media library with upload management
- Subscription & billing management
- Payment dashboard (Razorpay, Stripe, PayPal)
- Advanced analytics and reports
- Notification center
- CMS (homepage, blog, FAQ, pages)
- Role-based access control
- Security & audit logs
- System settings

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend (User) | React 19, TypeScript, Vite, Tailwind CSS v4, Zustand, React Query |
| Frontend (Admin) | React 19, TypeScript, Vite, Tailwind CSS v4, Recharts |
| Backend | Express 5, TypeScript, Prisma ORM, PostgreSQL |
| Cache | Redis |
| Auth | JWT, OAuth 2.0 (Google), 2FA |
| Payments | Razorpay, Stripe, PayPal |
| Streaming | HLS.js |
| Email | Nodemailer |

## Quick Start

### Prerequisites
- Node.js 22+
- PostgreSQL 16+
- Redis 7+

### Setup

```bash
# Install dependencies
npm install

# Generate Prisma client
npm run db:generate

# Push database schema
npm run db:push

# Seed database
npm run db:seed

# Start development
npm run dev
```

### Access
- **User Frontend**: http://localhost:3000
- **Admin Panel**: http://localhost:5173
- **API Server**: http://localhost:5000

## Project Structure

```
streamverse/
├── server/          # Express API server
│   ├── src/
│   │   ├── controllers/  # Route handlers
│   │   ├── routes/       # Express routes
│   │   ├── middleware/   # Auth, validation, rate limiting
│   │   ├── services/     # Business logic
│   │   ├── utils/        # Helpers
│   │   └── types/        # Type definitions
│   └── prisma/           # Database schema
├── client/          # User-facing React app
│   └── src/
│       ├── components/   # Reusable UI components
│       ├── pages/        # Page components
│       ├── hooks/        # Custom hooks
│       ├── stores/       # Zustand stores
│       └── lib/          # Utilities
├── admin/           # Admin panel React app
│   └── src/
│       ├── components/   # Admin UI components
│       ├── pages/        # Admin pages
│       ├── hooks/        # Custom hooks
│       ├── stores/       # Zustand stores
│       └── lib/          # Utilities
├── docker/          # Docker configs
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── render.yaml
```

## Deployment

### Docker
```bash
docker compose up -d
```

### Render
1. Connect repository to Render
2. Use `render.yaml` for automatic configuration
3. Set environment variables

### VPS
```bash
npm install && npm run build
NODE_ENV=production node server/dist/index.js
```

## API Documentation

The API is available at `/api/v1` with the following endpoints:

### Auth
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `POST /api/auth/refresh` - Refresh token
- `POST /api/auth/forgot-password` - Forgot password
- `POST /api/auth/reset-password` - Reset password

### Content
- `GET /api/movies` - List movies
- `GET /api/movies/:id` - Movie details
- `GET /api/series` - List series
- `GET /api/series/:id` - Series details
- `GET /api/search` - Search content
- `GET /api/categories` - List categories
- `GET /api/genres` - List genres

### User
- `GET /api/user/profile` - Get profile
- `PUT /api/user/profile` - Update profile
- `GET /api/user/watchlist` - Get watchlist
- `POST /api/user/watchlist` - Add to watchlist
- `GET /api/user/history` - Get watch history

### Admin
- `GET /api/admin/dashboard` - Dashboard stats
- `GET /api/admin/users` - List users
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user
- `POST /api/admin/movies` - Create movie
- `PUT /api/admin/movies/:id` - Update movie
- `DELETE /api/admin/movies/:id` - Delete movie

## License
MIT
