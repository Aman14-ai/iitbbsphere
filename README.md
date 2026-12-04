# IITBBSphere

IITBBSphere is a Next.js community platform for IIT Bhubaneswar students. It brings academic resources, branch communities, JEE preparation resources, semester information, birthday wishes, and role-based administration into a single responsive application.

**Live demo:** https://civil-sphere-iitbbs.vercel.app

## Features

- Google and credential-based authentication through Better Auth
- Branch-specific communities for Civil, Mechanical, Electrical, Computer Science, Electronics and Communication, and Metallurgical Engineering
- Academic content organized by branch, semester, subject, professor, and academic year
- Notes, tutorials, assignments, previous-year questions, and other study resources
- Google Drive integration for browsing and managing uploaded files
- JEE preparation section with curated learning content
- Birthday wishes for users in the community
- Student dashboard and branch directories
- Admin dashboard for managing platform content
- Demo content and premium-access areas
- Responsive interface with light and dark themes

## Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **UI:** React 19, Tailwind CSS 4, Radix UI, Lucide icons
- **Data fetching:** TanStack Query and tRPC
- **Database:** PostgreSQL through Neon
- **ORM:** Drizzle ORM
- **Authentication:** Better Auth
- **Forms:** React Hook Form and Zod
- **Google services:** Google APIs
- **Email:** Nodemailer
- **Deployment:** Vercel

## Project Structure

```text
src/
├── app/             # Next.js routes, layouts, API endpoints, and route groups
├── components/      # Reusable UI and application components
├── db/              # Drizzle database connection and schema
├── hooks/           # Shared React hooks
├── lib/             # Authentication and shared utilities
├── modules/         # Feature modules for auth, dashboard, community, and more
└── trpc/            # tRPC server and client configuration
```

Important route groups include:

- `(auth)` — authentication pages
- `(root)` — public-facing pages
- `(premium)` — premium or restricted content
- `(admin)` — administrative interface
- `(wishes)` — birthday-wish experiences
- `api` — API routes

## Prerequisites

- Node.js 20 or later
- npm
- A PostgreSQL-compatible database, such as Neon
- A Google OAuth application for authentication
- Google Drive API credentials if Drive integration is used
- An email account or SMTP provider if email delivery is enabled

## Environment Variables

Create a `.env.local` file in the project root and provide the variables required by the authentication, database, Google, and email integrations.

```env
# Database
DATABASE_URL=

# Better Auth
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Google Drive API
GOOGLE_DRIVE_CLIENT_ID=
GOOGLE_DRIVE_CLIENT_SECRET=
GOOGLE_DRIVE_REFRESH_TOKEN=

# Email / SMTP
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
EMAIL_FROM=
```

The exact variable names may differ depending on where they are accessed. Check the files under `src/lib`, `src/db`, and `src/app/api` before running the application.

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/Aman14-ai/iitbbsphere.git
cd iitbbsphere
```

2. Install dependencies:

```bash
npm install
```

3. Configure your environment variables in `.env.local`.

4. Push the Drizzle database schema:

```bash
npm run db:push
```

5. Start the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server on port 3000 |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run db:push` | Push Drizzle schema changes to the database |
| `npm run db:studio` | Open Drizzle Studio |

## Database

The database schema is defined in `src/db/schema.ts` using Drizzle ORM. It includes:

- Users, accounts, sessions, and verification records
- Birthday wishes
- Branch-based community posts
- Academic content metadata

Drizzle Kit configuration is located in `drizzle.config.ts`. Use `npm run db:push` to synchronize schema changes during development.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Commit your changes:

```bash
git commit -m "Add your feature"
```

4. Push the branch:

```bash
git push origin feature/your-feature
```

5. Open a pull request.

Please keep changes focused, run `npm run lint`, and test the application before submitting.

## Deployment

The project is configured for Vercel. Build the application with:

```bash
npm run build
```

Add all required environment variables in the Vercel project settings before deploying.

## License

No license has been specified for this repository. Contact the maintainers before using or distributing the project for purposes outside development or evaluation.
