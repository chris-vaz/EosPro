<div align="center">

<img src="./docs/brand/logo.svg" alt="EOSPro logo" width="88" height="88" />

# EOSPro

### Your career workspace for Kuwait, the GCC and beyond

Search jobs, track applications, build an ATS-ready CV and practise interviews, **all in one place**.<br/>
Built Kuwait-first and designed for the phone as much as the laptop.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-DD2C00?logo=firebase&logoColor=white)](https://firebase.google.com)
[![Vercel](https://img.shields.io/badge/API-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com)
[![AI](https://img.shields.io/badge/AI-Groq%20%C2%B7%20Gemini%20%C2%B7%20OpenRouter%20free%20tiers-6467F2)](docs/SETUP.md#3-ai-providers)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![CI](https://github.com/chris-vaz/EosPro-Web/actions/workflows/ci.yml/badge.svg)](https://github.com/chris-vaz/EosPro-Web/actions/workflows/ci.yml)

[Live app](https://eospro-app.web.app) · [Quick start](#-quick-start) · [Features](#-features) · [How it works](#-how-it-works) · [Setup guide](./docs/SETUP.md)

<br/>

<img src="./docs/screenshots/landing.webp" alt="EOSPro landing page" width="100%" />

</div>

---

## ✨ Features

| | |
| --- | --- |
| 🔎 **Kuwait & GCC job search** | Live listings from Google Jobs and company career boards (Greenhouse, Lever). Search any country down to the city, and filter by visa sponsorship and on-site, hybrid or remote. |
| 🔔 **Saved searches & weekly alerts** | Save a search and reopen it for free. EOSPro checks your saved searches every week and tells you about new jobs by push notification or email. |
| 🗂️ **Applications board** | Saved, Applied, Interviewing, Offer and Archived. Drag cards on a computer, swipe between stages on a phone, and undo any move. Follow-up reminders come with a ready-to-send email. |
| 📝 **CV Builder** | A full editor that shows your page at real A4 or Letter size, with 7 ATS-friendly templates. Import Word, PDF or a LinkedIn profile, and export PDF, Word, plain text, Markdown or LaTeX. Autosaves offline, with version history. |
| 🧮 **Advanced LaTeX editor** | Write your CV as LaTeX with the PDF beside it, like Overleaf. Compile errors are explained in plain English with one-click fixes, and *Fit to one page* tightens the layout for you. |
| 🎯 **ATS check & AI tailoring** | Reads your exported CV back the way applicant tracking systems do and gives a one-tap fix for each issue. *Tailor with AI* makes a copy for a job and suggests rewording, but never adds numbers or skills you didn't write. |
| ✍️ **On-device writing checks** | Spelling, grammar and resume checks (missing dates, mixed tenses, vague claims) run in the browser. No AI and no upload needed. |
| 📊 **CV Analyzer** | Upload a PDF or DOCX for an ATS score, missing keywords and formatting issues, scored against a specific job if you add one. |
| 🎤 **Interview Prep** | Mock interviews for any career with eight interviewer styles, from friendly to a full panel. Answer by typing or speaking, then get a scored report. Includes prep plans, STAR checks, a 140+ question bank and a phone interview room. |
| ✉️ **Cover letters & cold emails** | Tailored drafts for a tracked application in your chosen tone, saved to a searchable drafts library. |
| 🔗 **Share for feedback** | Send a view-only link to your CV or board. A coach can comment without an account, while notes, contacts and salaries stay private. Links can expire or be switched off. |
| 🧩 **Browser extension & phone share** | Save a job from LinkedIn, Bayt, Indeed, GulfTalent, Workday and most careers pages in one click. On Android, share a job straight into EOSPro, then pick it up on your computer. |
| 📱 **Installable, mobile-first PWA** | Works offline, installs to the home screen, and supports dark mode. Every flow is designed for touch first. |
| 🛡️ **Free to run, with guardrails** | Only free-tier AI models, with automatic fallback when one is busy. Responses are cached, and daily caps apply per user and site-wide. Access to each section is enforced in Firestore security rules. |

<!--
## 📸 Screenshots

Uncomment this section once the app screenshots are saved in docs/screenshots/.

<table>
  <tr>
    <td width="50%"><img src="./docs/screenshots/home.webp" alt="Home" /><p align="center"><b>Home</b>: search, numbers and your week at a glance</p></td>
    <td width="50%"><img src="./docs/screenshots/job-search.webp" alt="Job Search" /><p align="center"><b>Job Search</b>: Kuwait, GCC and global roles</p></td>
  </tr>
  <tr>
    <td><img src="./docs/screenshots/applications.webp" alt="Applications board" /><p align="center"><b>Applications</b>: drag from saved to offer</p></td>
    <td><img src="./docs/screenshots/cv-builder.webp" alt="CV Builder" /><p align="center"><b>CV Builder</b>: real page size, live checks</p></td>
  </tr>
  <tr>
    <td><img src="./docs/screenshots/latex-editor.webp" alt="LaTeX editor" /><p align="center"><b>Advanced editor</b>: LaTeX with a live PDF</p></td>
    <td><img src="./docs/screenshots/interview-prep.webp" alt="Interview Prep" /><p align="center"><b>Interview Prep</b>: mock interviews and reports</p></td>
  </tr>
  <tr>
    <td><img src="./docs/screenshots/cv-analyzer.webp" alt="CV Analyzer" /><p align="center"><b>CV Analyzer</b>: ATS score and keyword gaps</p></td>
    <td><img src="./docs/screenshots/home-dark.webp" alt="Dark theme" /><p align="center"><b>Dark theme</b></p></td>
  </tr>
</table>

<p align="center">
  <img src="./docs/screenshots/mobile-home.webp" alt="Mobile home" width="260" />
  &nbsp;&nbsp;
  <img src="./docs/screenshots/mobile-applications.webp" alt="Mobile applications board" width="260" />
</p>
-->

## 🔐 Access

EOSPro is invite-only for now. Every new account gets **Job Search** and the **CV Builder**, and an administrator unlocks the other sections per person. Locked tools stay visible, with a one-tap access request.

| | **Every account** | **Unlocked by admin** |
| --- | :---: | :---: |
| Job Search (5 searches a week; saved searches and location changes are free) | ✓ | |
| CV Builder, ATS check and LaTeX editor | ✓ | |
| Applications board and follow-up reminders | | ✓ |
| CV Analyzer (5 analyses a day) | | ✓ |
| Interview Prep | | ✓ |
| Cover letters and cold emails (8 of each a day) | | ✓ |

Per-feature daily AI limits are set in [`lib/ai-limits.ts`](./lib/ai-limits.ts), and section access in [`lib/features.ts`](./lib/features.ts).

## 🚀 Quick start

```bash
npm install
cp .env.local.example .env.local   # add your Firebase web app config
npm run dev                        # → http://localhost:3000
```

Requires **Node.js 20.9+** (CI runs on Node 24). AI runs on a local [Ollama](https://ollama.com) model by default, so you don't need any AI keys to start.
The [setup guide](./docs/SETUP.md) covers the Firebase project, each AI provider, job search keys, push and email, and deployment.

| Script | What it does |
| --- | --- |
| `npm run check` | Lint, typecheck and unit tests (the same checks CI runs) |
| `npm run test:rules` | Firestore security rules tests against the emulator |
| `npm run deploy` | Rules, then API, then web, with a smoke test after each step |
| `npm run pack:extension` | Builds the browser extension zip for the stores |

## 🧭 How it works

The web app is a static export on Firebase Hosting. It talks to Firestore directly, with security rules as the boundary, and calls a small API on Vercel for anything that needs a secret key.

```mermaid
flowchart LR
    U["Web app / PWA<br/>(Firebase Hosting)"] -->|"reads & writes,<br/>guarded by rules"| F[("Cloud Firestore")]
    X["Browser extension<br/>& Android share"] -->|"save a job"| U
    U -->|"Firebase ID token"| API{"API routes<br/>(Vercel)"}
    API -->|"free models, capped"| AI["Groq → Gemini → OpenRouter"]
    API --> J["Google Jobs (SerpApi)<br/>Greenhouse · Lever"]
    API --> L["LaTeX compile service"]
    API -->|"Admin SDK"| F
    C["Vercel Cron"] -->|"daily"| API
    API -->|"follow-ups & job alerts"| N["Web Push · Brevo email"]
```

## 🛠️ Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, Turbopack, static export), React 19 |
| Language | TypeScript |
| Auth & data | Firebase Auth and Cloud Firestore (free Spark plan), Firebase Admin SDK |
| API | Next.js route handlers on Vercel, with Vercel Cron |
| AI | Provider-agnostic client: free tiers of Groq, then Gemini, then OpenRouter, with automatic fallback (also Hugging Face or local Ollama) |
| Job data | SerpApi Google Jobs, Greenhouse and Lever public board APIs |
| UI | Tailwind CSS 4, shadcn/ui, Radix, lucide icons, next-themes |
| Editors | Tiptap (CV Builder), CodeMirror 6 (LaTeX editor), dnd-kit |
| Documents | jsPDF, docx, mammoth, pdf.js, unified/retext writing checks |
| Notifications | Web Push (VAPID), Brevo transactional email |
| Testing | Vitest, Firebase rules unit testing, GitHub Actions CI |

## 🗺️ Roadmap

- [ ] Browser extension in the Chrome Web Store and Edge Add-ons
- [ ] More Kuwait and GCC job sources
- [ ] Save CV downloads straight to Google Drive
- [ ] Open sign-ups to everyone

---

<div align="center">
  <img src="./docs/brand/logo.svg" alt="" width="28" height="28" /><br/>
  <sub><b>EOSPro</b>: from looking to applied, with a CV you're proud of.</sub><br/>
  <sub>MIT licensed · <a href="https://eospro-app.web.app/privacy">Privacy policy</a></sub>
</div>
