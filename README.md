<<<<<<< HEAD
# Adhya – AI-Powered Collaborative Workspace

<div align="center">


### An intelligent workspace for ideas, collaboration, and productivity.

Adhya brings AI assistance, an interactive canvas, and document creation together in one collaborative platform.

</div>

---

## Overview

Adhya is an AI-powered collaborative workspace designed to make planning, brainstorming, documentation, and teamwork more efficient.

It combines an intelligent AI agent with an interactive canvas and a collaborative document editor, allowing users to organize ideas, visualize concepts, and create structured documentation within a unified workspace.

The AI agent can interact with both the canvas and document editor, helping transform natural-language instructions into visual diagrams and written content.

## Key Features

- **AI-Powered Assistant:** Interact with an AI agent powered by Google Gemini to generate content, organize ideas, and assist with tasks.
- **Interactive Canvas:** Visualize ideas and create diagrams using tldraw.
- **Custom ERD Shapes:** Create database diagrams with editable tables, columns, primary keys, foreign keys, and connected relationships.
- **Collaborative Documents:** Create and edit documents with BlockNote, including real-time collaboration.
- **Real-Time Collaboration:** Work alongside other users with live cursors and synchronized updates.
- **Team Workspaces:** Organize collaboration through Clerk Organizations.
- **Smart Dashboard:** Create new workspaces using natural-language prompts or voice input.
- **Kanban Workspace Board:** Organize and manage workspaces with drag-and-drop functionality.
- **Workspace Sharing:** Share read-only workspace links with others.
- **PDF Export:** Export canvas and document content as PDF files.
- **Subscription Management:** Includes subscription plans, usage tracking, and workspace limits through Clerk Billing.

## Tech Stack

| Area | Technology |
|---|---|
| Framework | Next.js (App Router, Server Actions) |
| Authentication & Organizations | Clerk |
| Database & Realtime | Supabase (PostgreSQL and Realtime) |
| ORM | Prisma |
| AI Integration | Vercel AI SDK and Google Gemini |
| Interactive Canvas | tldraw |
| Canvas Collaboration | tldraw sync |
| Document Editor | BlockNote |
| Document Collaboration | Yjs |
| UI & Styling | Tailwind CSS and shadcn/ui |
| Deployment | Vercel |
| Canvas Sync Hosting | Cloudflare Workers |

## Getting Started

### Prerequisites

Before running Adhya locally, make sure you have:

- Node.js 22 or later
- npm
- A Clerk account
- A Supabase account
- A Google AI Studio account
- A tldraw account for production licensing

### 1. Clone the Repository

```bash
git clone <your-repository-url> Adhya
cd Adhya
```

### 2. Install Dependencies

```bash
npm install
```

This also generates the Prisma client.

### 3. Configure Environment Variables

Create a `.env` file using the example configuration:

```bash
cp .env.example .env
```

On Windows PowerShell, you can also use:

```powershell
Copy-Item .env.example .env
```

Add your credentials to the `.env` file.

| Environment Variable | Where to Get It |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk Dashboard → API Keys |
| `CLERK_SECRET_KEY` | Clerk Dashboard → API Keys |
| `DATABASE_URL` | Supabase → Connect → Pooled Connection (Port 6543) |
| `DIRECT_URL` | Supabase → Connect → Direct Connection (Port 5432) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Project Settings → API |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase → Project Settings → API |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Google AI Studio → API Keys |
| `NEXT_PUBLIC_TLDRAW_SYNC_URL` | Canvas sync server deployment URL |
| `NEXT_PUBLIC_TLDRAW_LICENSE_KEY` | tldraw license application |

**Important:** Never commit your `.env` file or expose secret API keys in your repository.

### 4. Set Up the Database

Run the following command to apply the Prisma migrations:

```bash
npx prisma migrate deploy
```

### 5. Configure Clerk

In the Clerk Dashboard:

1. Enable Organizations.
2. Configure membership settings to support personal accounts.
3. Configure authentication and sign-in options.
4. If using subscription functionality, configure Clerk Billing.
5. Set up the subscription plans and feature keys expected by the application.

The application uses the following feature keys:

| Feature Key | Purpose |
|---|---|
| `unlimited_workspaces` | Removes the default workspace limit |
| `public_sharing` | Enables public read-only sharing |
| `pdf_export` | Enables PDF export |
| `agent_prompts_500` | Allows 500 agent prompts per seat per month |
| `agent_prompts_2000` | Allows 2,000 agent prompts per seat per month |

The default free-plan limits are defined in `lib/plan-limits.ts`.

### 6. Configure Supabase Realtime

Document collaboration uses Supabase Realtime broadcast channels.

Make sure public (non-private) Realtime channels are enabled in your Supabase project settings if you are using the default configuration.

### 7. Start the Development Server

```bash
npm run dev
```

Open your browser and visit:

```text
http://localhost:3000
```

To test collaboration, sign in using two different accounts in separate browser sessions.

## Project Structure

```text
app/
  page.tsx                  Landing page
  (main)/dashboard/         Dashboard and workspace creation
  (main)/workspaces/        Workspace management board
  (main)/workspace/[id]/    Main collaborative workspace
  shared/[token]/           Public read-only workspace
  api/agent/                AI agent API

actions/                    Server actions
components/                 Reusable UI components
  EntityTable/              Custom ERD table shape
hooks/                      Custom React hooks

lib/
  agent-tools.ts            AI agent tool definitions
  agent-canvas.ts           Canvas interaction tools
  agent-doc.ts              Document interaction tools
  billing.ts                Billing and usage management
  plan-limits.ts             Subscription limits
  supabase-yjs-provider.ts  Document collaboration provider

prisma/                     Database schema and migrations
tldraw-sync/                Canvas synchronization server
```

## How the AI Agent Works

Adhya uses the Vercel AI SDK with Google Gemini to interpret user instructions and decide which workspace tools to use.

The agent can interact with the live canvas and document editor through browser-side tools.

For example, a user can request a database schema with documentation. The agent can generate a visual ER diagram on the canvas and prepare its corresponding written specification in the document editor.

This allows users to work with visual and written content together instead of switching between separate applications.

## Deployment

### 1. Deploy the Canvas Sync Server

The canvas synchronization server runs as a Cloudflare Worker.

```bash
cd tldraw-sync
npm install
npx wrangler login
npm run deploy
```

After deployment, copy the generated Worker URL and configure:

```env
NEXT_PUBLIC_TLDRAW_SYNC_URL=your_worker_url
```

### 2. Deploy Adhya on Vercel

1. Push your project to GitHub.
2. Import the repository into Vercel.
3. Configure all required environment variables.
4. Deploy the application.
5. Verify authentication, database connectivity, AI functionality, and collaboration.

### 3. Configure the tldraw License

A valid tldraw license is required for production use.

For eligible non-commercial projects, you can apply for a free Hobby License.

Once approved, add the license key to your Vercel environment variables:

```env
NEXT_PUBLIC_TLDRAW_LICENSE_KEY=your_license_key
```

Redeploy the application after updating the environment variable.

### 4. Configure Billing

For real payments, configure your payment provider and production billing settings in Clerk. The development billing gateway is intended for testing, not for collecting actual payments.

## Scaling and Future Improvements

Adhya is designed to start with free-tier services and can be extended as project requirements grow.

Potential improvements include:

- Private Supabase Realtime channels and stronger authorization.
- Improved workspace permissions and access control.
- More AI-powered canvas and document operations.
- Enhanced file management and sharing.
- Improved usage monitoring and subscription management.
- Additional collaboration and productivity tools.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run start` | Starts the production server |
| `npm run lint` | Runs ESLint |
| `npm run seed -- you@email.com [org_id]` | Adds demo workspaces |

After modifying `prisma/schema.prisma`, create and apply the appropriate migration, run `npx prisma generate`, and restart the development server.

## License

This project uses the **GNU General Public License v3.0 (GPL-3.0)**, as specified in the repository's `LICENSE` file.

You may use, modify, and distribute the project under the terms of GPL-3.0. Derivative distributions must comply with the license requirements.

The PDF export functionality uses BlockNote's `@blocknote/xl-pdf-exporter`, which is also GPL-3.0 licensed.

For additional details, refer to the [LICENSE](LICENSE) file.

---

<div align="center">

**Adhya – Bringing ideas, intelligence, and collaboration together.**

</div>
=======
# Adhya
Adhya – An AI-powered collaborative workspace that brings intelligent assistance, interactive canvas, and document creation together in one platform.
>>>>>>> d5c700099bc297f3652f9a169a1eb14685c07abb
