# Code Monitor

Code Monitor is a web app for bringing software projects into one place and preparing them for codebase health analysis. Sign in, connect a GitHub account to choose a repository, or upload a ZIP archive. The app imports supported source files, detects the project framework, and tracks each project from the dashboard.

> **Work in progress:** Repository import and project tracking are available. The deeper code analysis and health report experience is still being built.

## Features

- Sign in with Google, GitHub, or email and password.
- Connect GitHub and import a repository you can access.
- Upload a project as a ZIP archive.
- Filter out ignored and non-source files, and detect common JavaScript and TypeScript frameworks.
- Track imported projects and their processing status from the dashboard.
- Switch between light and dark themes.

## Tech stack

- Next.js 16 with the App Router and React 19
- TypeScript and Tailwind CSS 4
- Auth.js (NextAuth) with Google, GitHub, and credentials providers
- PostgreSQL with Prisma ORM 7
- Vercel Analytics

## Get started

### Requirements

- Node.js and npm
- A PostgreSQL database
- OAuth credentials for the providers you want to enable

### 1. Install dependencies

```bash
git clone https://github.com/shashank-chaubey/code-monitor.git
cd code-monitor
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=require"
AUTH_SECRET="replace-with-a-long-random-secret"

# Optional for local development; production can use Auth.js URL detection.
AUTH_URL="http://localhost:3000"

GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
```

Keep `.env` private; environment files are ignored by Git. Set up only the OAuth providers you plan to use. For local OAuth apps, use `http://localhost:3000` as the authorized web origin and these callback URLs:

- Google: `http://localhost:3000/api/auth/callback/google`
- GitHub: `http://localhost:3000/api/auth/callback/github`

### 3. Set up the database

Generate the Prisma client and sync the schema to your development database:

```bash
npm run db:generate
npm run db:push
```

`db:push` applies the current Prisma schema directly to the configured database. Use a development database when running it.

### 4. Start the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the production app |
| `npm run start` | Run the production build locally |
| `npm run lint` | Run ESLint |
| `npm run db:generate` | Generate the Prisma client |
| `npm run db:push` | Sync the Prisma schema to the database |
| `npm run db:migrate` | Create and apply a development migration |
| `npm run db:studio` | Open Prisma Studio |

## Deployment

The production site is hosted on Vercel at [code-monitor.vercel.app](https://code-monitor.vercel.app). Configure the same database and Auth.js provider variables in the Vercel project settings. Add the production callback URLs to each OAuth app, using your deployed domain:

- Google: `https://YOUR_DOMAIN/api/auth/callback/google`
- GitHub: `https://YOUR_DOMAIN/api/auth/callback/github`

Do not commit credentials or production environment files.

## Contributing

Issues and pull requests are welcome. For a change, create a branch, make the update, and open a pull request with a short description of what changed.
