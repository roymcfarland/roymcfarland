# Roy McFarland

> I'm a lawyer who runs a law firm's operations and builds its software. It's a fun combination.

I'm Director of Operations at [Fusion Legal & Tax](https://fusiontaxlaw.com), a Denver firm where legal, tax, and bookkeeping live under one roof. I also run [Brightline Labs](https://brightline.io), my AI studio, which is merging with Fusion to become its consulting arm.

I spent 15 years buying software that was too big for the job. Then the tools got good enough for one person who knows the work to build the right-sized kind. So I do.

Top 0.25% of Vercel deployers in 2026. 9,316 deployments, 20 projects, 238 days shipped.

## What's running right now

Four months in at Fusion, inquiries are up 200%, we reply in one business day instead of three, and legal-services revenue is up 70%. Three things I built did a lot of that work:

- **[Margot](https://margot.tax)**, our AI intake assistant. No forms. People tell her what's going on in their own words, and she gets it to the right person at the firm. She was built around the professional-conduct rules on legal advertising, shares the prospective-client notice before the chat begins, and never gives legal advice. Behind the scenes she runs the firm's CRM. A 77-case adversarial test suite, scored by an independent judge, has to pass before she ships.
- **[fusiontaxlaw.com](https://fusiontaxlaw.com)**, rebuilt from scratch in English and Spanish.
- **[The Fine Print](https://fusiontaxlaw.com/blog)**, the firm's blog. It researches a topic and drafts an article every weekday. Then a second, independent AI checks every citation and claim against the original source. Anything that doesn't pass goes to a human editor, not to the website.

## Featured work

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[Margot](https://margot.tax)** | AI intake assistant and CRM for a law and tax firm, built around the legal advertising rules | TypeScript · Next.js 16 · Postgres (Neon) · Clerk · Resend · OpenRouter | Private · Live at margot.tax |
| **[Fusion site + The Fine Print](https://fusiontaxlaw.com)** | Bilingual firm website with a research, write, and verify publishing pipeline | TypeScript · Next.js 16 · Supabase · Claude and OpenAI APIs | Private · Live |
| **[LLM Workbench](https://llmworkbench.io)** | Receipts for AI agents. Every run becomes a signed, replayable record you can inspect, fork, and audit. Five packages on npm and a live demo with no sign-up | TypeScript monorepo · MCP · Vercel AI SDK · React | Public · MIT · [npm](https://www.npmjs.com/org/llm-workbench) |
| **[CPG Production Scheduler](https://cpgscheduler.com)** | Production planning for consumer goods makers. Runs daily on a manufacturing floor, where it cut weekly planning from about three hours to about fifteen minutes | TypeScript · Next.js 16 · PostgreSQL · MCP | Private |
| **[Builder & Verifier Agent Handoff](https://worksmithlabs.com)** | A playbook for shipping software with AI agents: one plans, one builds, one reviews before anything merges | Markdown · TypeScript · Python | Public · MIT |
| **[Atlas](https://jobfinder.guru)** | A job search assistant that learns what you like and scores every opening for you | TypeScript · React · Express · tRPC · OpenAI API | Private |
| **[Atlas Beta Bug Reporter](https://brightlinebugs.com)** | The feedback desk for Atlas, deliberately framework-free | Node.js · Postgres · Vercel Cron · Resend | Public · MIT |
| **[Workflow Blueprint](https://workflowblueprint.io)** | My task-planning workspace, with a key-protected API my other tools plug into | Next.js · Prisma · Postgres | Public · PolyForm Noncommercial |
| **[Agentic Daily Digest](https://roymcfarland.news)** | A morning briefing that writes itself from nine news beats | Next.js · Vercel Cron · Resend · Redis | Public · PolyForm Noncommercial |
| **[recollie](https://www.npmjs.com/package/recollie)** | A tiny, dependency-free library for searching US product recalls. First shipped in 2014, rebuilt in 2026 | Node 18+ · zero dependencies | Public · MIT · npm |

The pattern is deliberate. The products built for one firm or one factory stay private. The methods and infrastructure around them are open source.

## See Atlas in action

A 90-second walkthrough of how Atlas scores openings and learns from feedback:

https://github.com/user-attachments/assets/a6457689-59ed-4c00-849e-778c2701c39c

## How I build

- Start with how the work really happens, then design the screen
- Typed data contracts and validation at every boundary
- A second, independent check before anything an AI wrote goes live
- A human can always see what the model saw, what it did, and who approved it
- Small where it can be, framework-free where it should be
- Tools a busy professional can trust at 7 a.m. on a Monday

## The longer story

I've built and exited four companies, four different ways.

- Founded a law firm, grew it to 16 attorneys across three offices, and sold it to a national firm.
- Co-founded PLUS and helped take it public on the Canadian Securities Exchange (CSE:PLUS) at a ~$100M market cap. Named inventor on PCT/US2016/053346.
- Founded Flor Americas, a biotech consultancy, grew it across 7 countries, and sold it to private equity.
- Led the turnaround of Carbon Chemistry, a specialty chemicals business, and its sale to Linde.

I also published my first npm package in 2014. The new AI tools didn't teach me to code. They just made me a lot faster.

## Stack

- **Languages:** TypeScript · JavaScript · Python
- **Frontend:** Next.js (App Router) · React
- **Backend and data:** Node.js · Postgres (Neon, Supabase) · Prisma · Redis
- **AI and agents:** Claude and OpenAI APIs · OpenRouter · MCP · adversarial evals with an independent judge · writer and checker pipelines
- **Delivery:** Vercel · GitHub Actions · Resend · Clerk

## Say hello

If you help run a law, tax, or accounting firm and you're curious what AI can really do for a small practice, I love comparing notes.

- [Book a time](https://calendar.app.google/fRspVzZgqnoUEiAQA)
- [LinkedIn](https://www.linkedin.com/in/roymcfarland)
- [npm](https://www.npmjs.com/~roymcfarland)
- roy.mcfarland@gmail.com
