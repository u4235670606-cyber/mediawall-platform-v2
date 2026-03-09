# MediaWall Pro Starter

A full-stack Next.js starter for a branded media wall platform with:
- Public media wall
- Admin dashboard
- JWT cookie authentication
- Prisma + PostgreSQL
- CRUD post management API
- Protected admin routes

## Quick start

1. Copy envs

```bash
cp .env.example .env
```

2. Install dependencies

```bash
npm install
```

3. Create the database and run Prisma

```bash
npx prisma migrate dev --name init
npm run seed
```

4. Run the app

```bash
npm run dev
```

Open `http://localhost:3000`

## Demo login

Use the credentials from `.env`:
- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`

## Production notes

This starter is strong, but you should still add these before real production launch:
- CSRF protection for auth-sensitive actions
- Rate limiting
- Audit logs
- Cloud object storage for uploads
- Image optimization and moderation
- Stronger RBAC rules
- E2E tests
- Email/password reset flow
- Observability and alerts
