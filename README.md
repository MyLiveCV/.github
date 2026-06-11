# MyLiveCV

AI-Powered Resume, Cover Letter, and Portfolio Builder with a Strengths Test, Mock Interviews, ATS Checker, Resume Roast, Job Tracker, and an Employer Portal — all in one platform.

### [Go to App](https://mylivecv.com/)

## Description

MyLiveCV is a comprehensive career platform that goes beyond resume building. Create resumes, cover letters, and portfolios with AI assistance, then prepare for interviews with AI-powered mock sessions, check your ATS compatibility score, get brutally honest resume roasts, and apply to jobs with one-click bundles.

With zero user tracking or advertising, your privacy is a top priority. The platform is extremely user-friendly and can be self-hosted if you wish to own your data completely.

It's available in multiple languages and comes packed with features such as real-time editing, dozens of templates, drag-and-drop customisation, country-specific resume translation, and integration with OpenAI/Gemini for enhancing your writing.

## Features

### Core Builder

- **Free, forever**
- No telemetry, user tracking or advertising
- **Available in multiple languages** ([help add/improve your language here](https://translate.mylivecv.com/))
- Create as many resumes, cover letters, and portfolios as you like
- **110 resume templates**, 41 portfolio templates, 18 cover letter templates
- Real-time editing with drag-and-drop section customisation
- Single page or multi-page resumes
- Design with any font from [Google Fonts](https://fonts.google.com/)
- Supports A4 and Letter page formats
- Create custom sections specific to your industry
- Lock resumes to prevent edits (useful for master templates)
- **Email Signature Builder** — create professional email signatures with 5 templates
- Dark mode 🌓

### AI-Powered Tools

- **Resume Roast** — get a brutally honest AI critique of your resume with actionable feedback
- **ATS Checker** — score your resume against job descriptions for ATS compatibility
- **Strengths Test** — take a timed assessment that scores your core strengths, view results as interactive charts, unlock an AI-written narrative, and apply your top strengths back into your resume
- **Mock Interviews** — practice with AI-powered interview sessions tailored to your role, with detailed feedback and scoring
- **Resume Translator** — reshape your resume to any country's conventions (sections, dates, photo policy, template) with one click
- **AI Writing Assistant** — improve writing, fix grammar, change tone, or generate content using OpenAI/Gemini
- **Apply Bundle** — generate a tailored resume + cover letter for a specific job posting in one go
- **Bio Generator** — AI-generated professional bios from your resume data
- **LinkedIn Post Creator** — generate engaging LinkedIn posts from your career highlights
- **Email Writer** — AI-powered professional email drafting
- **Post Formatter** — format text for LinkedIn-style posts

### Job Search

- **Job Tracker** — track applications, statuses, and link resumes/cover letters to each application
- **Apply to Jobs** — apply directly to employer job postings on the platform
- **Public Profile** — share a personalised link with employers, track views and downloads
- **Inbox** — receive notifications and messages from employers

### Employer Portal

- **Company Pages** — create and customise your company profile with branding and theming
- **Job Postings** — publish job listings and receive applications directly
- **Application Management** — review, shortlist, and manage candidates
- **Employer Dashboard** — analytics on postings, applications, and engagement
- **Subscription Management** — manage employer plans and billing

### Try Without an Account

- **Guest Mode** — try the resume, cover letter, and portfolio builders without signing up
- Sign up later to save your work and unlock all features

### Platform

- Sign in with email, GitHub, Google, or LinkedIn
- Two-factor authentication for extra security
- **MCP Integration** — connect AI agents to manage your account programmatically
- **Multi-currency payments** — Stripe and Razorpay support

## Templates

### Resume Templates (110)

**Double-Column (80):** Anchor, Apex, Aura, Axis, Azurill, Badge, Baron, Blaze, Blueprint, Blueprint2, Broadside, Brute, Canvas, Cascade, Chikorita, Chronicle, Cipher, Circuit, Codex, Deck, Ditto, Dossier, Dubai, Duet, Epoch, Flux, Folio, Forte, Frost, Gengar, Glalie, Gradient, Grid, Horizon, Infograph, Ink, Jade, Lattice, Leafish, Ledger, Loft, Manor, Meridex, Meridian, Monolith, Mosaic, Mosaic2, Mural, Neon, Neural, Nocturne, Nova, Obsidian, Orbit, Phantom, Pikachu, Praxis, Prestige, Prism, Pulse, Regent, Ruled, Saffron, Scrapbook, Shadow, Signet, Silicon, Slash, Slate, Sovereign, Stamp, Sterling, Terminal, Vault, Vector, Vertex, Vogue, Volt, Zen

**Single-Column (30):** Aeon, Bronzor, Clarity, Crest, Dusk, Emblem, Fresco, Hover, Kakuna, Ledger2, Margin, Merit, Nosepass, Onyx, Parchment, Quill, Redux, Relic, Rhyhorn, Ribbon, Riyadh, Sakura, Scribe, Serif, Strata, Strike, Thesis, Thread, Tidal

### Portfolio Templates (41)

Accordion, Agency, Atelier, Aurora, Blanc, Brief, Cascade, Cyberpunk, Datasheet, Editorial, Flow, Folio, Glassmorphism, Horizon, Illustrated, Kinetic, Luxe, Luxury, Magazine, Minimal Studio, Modern, Momentum, Neon Dashboard, Nexus, Panda, Parallax, Prism, Pulse, Quantum, Retrowave, Showcase, Sidebar, Simple, Spectrum, Terminal Pro, 3D, Timeline, Velocity, Watercolor, Zenith

### Cover Letter Templates (18)

**Single-Column (11):** Bronzor, Craft, Ditto, Forge, Kakuna, Nosepass, Onyx, Opus, Ripple, Slate

**Double-Column (7):** Envoy, Gengar, Herald, Leafish, Metro, Pikachu

### Email Signature Templates (5)

Minimal, Two-Column, Social Row, Banner, CTA

## MCP Integration

MyLiveCV exposes a full [Model Context Protocol](https://modelcontextprotocol.io/) server, letting any MCP-compatible AI agent manage your account programmatically.

### Quick Start

1. Go to **Settings → API Keys** and generate a new key (requires 2FA). Copy it — it's only shown once.
2. Add the following to your AI agent's MCP config file:

```json
{
  "mcpServers": {
    "mylivecv": {
      "url": "https://mylivecv.com/api/mcp",
      "headers": { "Authorization": "Bearer mlcv_<your-api-key>" }
    }
  }
}
```

3. Config file locations per agent:
   - **Claude Desktop** → `claude_desktop_config.json`
   - **Cursor** → `.cursor/mcp.json`
   - **Kiro** → `.kiro/settings/mcp.json`
   - **Windsurf** → `.windsurf/mcp.json`
   - **VS Code** → `.vscode/mcp.json`

### Available Tools (82 total)

| Category      | Count | Key Tools                                                                                                  |
| ------------- | ----- | ---------------------------------------------------------------------------------------------------------- |
| Resumes       | 19    | list, get, create, patch, duplicate, delete, lock/unlock, import/export, PDF, parse from text, template, theme |
| Cover Letters | 16    | list, get, create, patch, duplicate, delete, lock/unlock, import, PDF, template, theme                     |
| Portfolios    | 17    | list, get, create, patch, duplicate, delete, lock/unlock, import, import from resume, PDF, template, theme |
| Job Tracker   | 9     | list, get, create, patch, delete, update status, link resume, link cover letter                            |
| Cross-Entity  | 5     | tailor resume to job, tailor cover letter to job, get job application bundle, list templates               |
| AI            | 5     | ATS score analysis, optimize resume for job, resume quality score, AI-powered resume generation            |
| Apply Bundle  | 5     | generate, get, regenerate, and export a tailored resume + cover letter bundle for a job                    |
| Company       | 4     | manage employer company profile, postings, and applications                                                |
| User          | 1     | get user profile                                                                                           |
| Quota         | 1     | get quota summary                                                                                          |

Resources: `resume://{id}`, `cover-letter://{id}`, `portfolio://{id}`, `job-tracker://{id}`, `resume://schema`

Prompt templates: `build`, `improve`, `tailor`, `review` for each entity type.

### Authentication

Two authentication methods are supported:

**API Key** (simple, recommended for personal use):

- `Authorization: Bearer mlcv_<key>` or `x-api-key: mlcv_<key>`
- Generate keys at Settings → API Keys

**OAuth 2.1** (for third-party apps and AI agent platforms):

- Full OAuth 2.1 with PKCE support
- Dynamic Client Registration (RFC 7591)
- Authorization Server Metadata at `/.well-known/oauth-authorization-server`
- Endpoints: `/api/mcp/oauth/register`, `/api/mcp/oauth/authorize`, `/api/mcp/oauth/token`, `/api/mcp/oauth/revoke`

Transport: Streamable HTTP · Rate limit: 60 req/min

## Built With

- **Frontend (Dashboard)** — React (Vite), TailwindCSS, React Query, Zustand, LinguiJS
- **Frontend (Marketing)** — Next.js with static export, SEO-optimised
- **Backend** — NestJS, PostgreSQL, Prisma ORM
- **Storage** — MinIO (object storage for avatars, PDFs, previews)
- **PDF Generation** — Browserless (headless Chromium)
- **AI** — OpenAI GPT-4o / Google Gemini via LangChain
- **Auth** — JWT + OAuth (GitHub, Google, LinkedIn), 2FA with TOTP
- **Email** — SMTP with custom templates
- **i18n** — LinguiJS + Crowdin (45 languages)
- **MCP** — Model Context Protocol SDK for AI agent integration
- **Payments** — Stripe + Razorpay (multi-currency)

## License

MyLiveCV is proprietary software. All rights reserved. The source code is not licensed for public distribution, modification, or redistribution. See [LICENSE.md](/LICENSE.md) for full terms.

_A passion project by [Anubhav Singh](https://www.MyLiveCV.com/)_
