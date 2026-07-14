# Ridwan Ahmed

Second-year Electrical Engineering student at Ontario Tech. I run a registered tutoring business, and I build the software it runs on.

Most of my work is private — it's either a live business, a client's property, or serving real users. Short descriptions below. Happy to walk through any of it.

## Production work

**R² Academy** · [r2academytutoring.com](https://r2academytutoring.com) — *PHP, MySQL, Stripe · live*

My tutoring business, and the platform behind it. The interesting part is the billing. A daily job charges saved cards off-session five days after an invoice goes out, using deterministic Stripe idempotency keys so a retry can't double-charge, and separating transient network failures from real declines so a blip doesn't burn a retry attempt. A Healthchecks.io dead-man's-switch alerts me if the cron ever stops running silently.

Tutor matching is a deterministic scorer that hard-gates eligibility on subject, grade, and availability; an LLM then ranks only the tutors that survive the gate. The model can't invent an unqualified match, because it never sees one.

**Lumenboard** · [lumenboard.net](https://lumenboard.net) — *Next.js, TypeScript, Supabase, LiveKit · live*

A live online-classroom platform: real-time video, collaborative whiteboard, session recording. When a recording finalizes, the pipeline transcribes it and generates structured lesson notes through an LLM, with model fallback and backoff when the provider throttles. No human step anywhere in that chain. Four user roles, row-level security, append-only audit log.

**MEVA** — *Next.js, TypeScript, MySQL, Drizzle · delivered under contract*

A learning management system built and delivered for an Ontario online private high-school math program. Role-based dashboards, TOTP two-factor for administrators, quizzes that grade themselves and automatically notify the student, their parents, and the teacher, and a self-scheduling encrypted backup job (AES-256, uploaded to Cloudflare R2, old copies pruned to a retention limit).

## Public

**[claude-skills](https://github.com/ridwanahmed06/claude-skills)** — three skills I wrote for Claude Code and use daily: keeping Windows awake through long agent runs, driving a local diffusion model, and filing YouTube transcripts into an Obsidian vault.

**[text-to-image-local](https://github.com/ridwanahmed06/text-to-image-local)** — SDXL and FLUX.1-schnell running entirely on my own GPU. CLI and web UI, no paid APIs.

## Tools

Python · TypeScript · React / Next.js · PHP · MySQL / PostgreSQL · Stripe · Java · C · NI Multisim · SolidWorks

Automation is most of what I do: billing, backups, content pipelines, and a job-search engine that writes its own applications.

📫 [LinkedIn](https://linkedin.com/in/ridwan-ahmed-91409932b)
