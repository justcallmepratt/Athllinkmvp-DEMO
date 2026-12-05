# Athlink

A clickable prototype of a recruiting platform linking international student athletes with college coaches.

**Live demo:** [athllinkmvp-demo.vercel.app](https://athllinkmvp-demo.vercel.app/)

![Athlink landing page in the live demo, with the sample-data banner at the top](docs/screenshot.png)

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

There is no CI workflow yet, so there is no build badge.

> [!IMPORTANT]
> **Data notice: everything in the app is sample data.** The athletes (names, photos, stats, highlight videos, AI scores), schools, scholarship offers, sponsors, prices and headline figures (for example "12,000+ Athletes", "500+ Partner Schools", "87 Countries") are made up for the prototype. The "AI" reports and match scores are hard-coded, not computed by a model. Brand names shown as sponsors (Nike, Red Bull, Under Armour and others) are placeholders, with no partnership implied. There is no backend: nothing you type, including the onboarding and sign-up forms, is saved or sent anywhere. A banner on every screen says the same.

## Contents

- [What and why](#what-and-why)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Key decisions](#key-decisions)
- [Tech stack](#tech-stack)
- [Run it locally](#run-it-locally)
- [Testing and quality](#testing-and-quality)
- [Data and services](#data-and-services)
- [Where to look](#where-to-look)
- [Limitations, what I learned, what's next](#limitations-what-i-learned-whats-next)
- [Licence](#licence)

## What and why

International student athletes find it hard to get seen by US college coaches, and coaches find it hard to judge players they can't watch in person. Athlink explores one product answer with two sides:

- **Athletes** onboard, build a profile, upload highlights, and track scholarship offers, academics (including GPA conversion), visits, camps and NIL deals.
- **Recruiters and coaches** sign up, then discover athletes (a swipe-style video feed), save and compare them, read an "AI-verified" scouting report, and message them.

The idea began as Rocket Portal, a Techstars Startup Weekend concept in November 2025. The UI was built in Figma Make and exported as this Vite + React code bundle (original Figma file: [Athlete Mobile App MVP](https://www.figma.com/design/gUHNIpdDg8VzkoiJFqkOND/Athlete-Mobile-App-MVP); it may not be public).

**Status: front-end prototype / demo.** Every screen can be clicked through, but there is no backend, authentication, payments, real AI or persistence. It exists to show the product idea and the UX, not to run a real recruiting service.

The brand, colour and component rules taken from this app are written up separately in [Athlink-Design-System-MVP](https://github.com/justcallmepratt/Athlink-Design-System-MVP), which also has a UI overhaul plan based on an audit of this repo.

## Quick start

```bash
git clone https://github.com/justcallmepratt/Athllinkmvp-DEMO.git
cd Athllinkmvp-DEMO
npm ci
npm run dev
```

Vite serves the app on <http://localhost:3000> and opens it in your browser. You should see the dark "Prototype demo: all figures, athletes, schools and payments are sample data" banner above the Athlink landing page. Click **For Coaches** or **Get Started Free** to go into the recruiter or athlete app.

## Architecture

It is a single-page app with no router and no server. `App.tsx` keeps the current view in React state and swaps whole screens; each side app keeps its own active tab in state. All data is in constants inside the components.

```mermaid
flowchart TD
    main["main.tsx"] --> banner["DemoBanner<br/>(sample-data notice)"]
    main --> app["App.tsx<br/>landing page + view state"]
    app -- "Get Started Free" --> onboard["AthleteOnboarding"]
    onboard -- "profile (in memory)" --> athlete["AthleteApp<br/>home, upload, offers, academics, NIL..."]
    app -- "For Coaches" --> signup["RecruiterSignup"]
    signup --> recruiter["RecruiterApp<br/>dashboard, discover, saved, compare..."]
    recruiter --> report["ai-reports/DetailedAIReportRefactored"]
    mock[("Hard-coded sample data<br/>mockAthletes, constants/aiReportData.ts")] -.-> athlete
    mock -.-> recruiter
    mock -.-> report
    ui["components/ui (shadcn/ui on Radix)"] -.-> app
```

There isn't enough behaviour beyond this to justify a separate `docs/architecture.md`.

## Key decisions

There is no `docs/decisions/` folder; in short:

1. **Prototype in Figma Make, then host the export as-is.** It was the fastest way to get a clickable demo in front of people. The cost is large generated files (`RecruiterApp.tsx` is about 3,300 lines) and Figma-specific import aliases in `vite.config.ts`.
2. **No backend; all data is hard-coded.** The demo can't leak or collect anything, and it costs nothing to host as a static site on Vercel. `DemoBanner.tsx` was added so no visitor mistakes the sample figures for real ones.
3. **Ship the precompiled Tailwind CSS instead of running Tailwind in the build.** `src/index.css` is Tailwind v4.1.3 output, so there is no Tailwind or PostCSS config. New utility classes won't appear unless they're already in that file, which is why `DemoBanner` uses inline styles.

## Tech stack

Versions are the ones resolved in `package-lock.json`.

| Choice | Version | Why |
| --- | --- | --- |
| React | 18.3.1 | Component model that Figma Make exports to. |
| Vite + `@vitejs/plugin-react-swc` | 6.3.5 / 3.11.0 | Fast dev server and static build; SWC transpiles the `.tsx` files. |
| TypeScript (`.tsx` source) | not installed | Files are typed, but there is no `typescript` dependency or `tsconfig.json`, so nothing type-checks them; SWC only strips the types. |
| Tailwind CSS (precompiled) | 4.1.3 | All styling is utility classes, shipped as a prebuilt `src/index.css`. |
| shadcn/ui on Radix UI primitives | Radix packages per `package.json` (e.g. dialog 1.3.1) | Accessible building blocks (dialogs, tabs, selects) in `src/components/ui`. |
| lucide-react | 0.487.0 | Consistent outline icon set. |
| Recharts | 2.15.4 | Charts in the dashboards and reports. |
| sonner | 2.0.8 | Toast notifications. |
| Vercel | n/a | Static hosting for the demo, configured in `vercel.json`. |

## Run it locally

**Prerequisites:** Node.js 18, 20 or 22+ (Vite 6.3.5's supported range; an LTS release is recommended) and npm. Checked with Node 25.9 and npm 11.12.

**Environment variables:** none. There is no `.env.example` because the app reads no configuration or secrets.

**Scripts** (from `package.json`):

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite dev server on port 3000 and opens the browser. |
| `npm run build` | Builds the static site into `build/` (the folder Vercel serves). |

**Deployment:** `vercel.json` sets the framework to Vite, the build command to `npm run build`, the output folder to `build`, and adds security headers (`X-Frame-Options: DENY`, HSTS, `nosniff`, a strict referrer policy and a permissions policy that blocks camera, microphone and geolocation). `index.html` sets `noindex` so the demo stays out of search results.

## Testing and quality

There are no automated tests, no linter or formatter config, no type-checking step and no CI workflow. The only check is that `npm run build` succeeds. See [Limitations](#limitations-what-i-learned-whats-next).

## Data and services

There is no database, API or authentication. The app loads these third-party resources in the browser:

- **Unsplash** photos, hot-linked from `images.unsplash.com`, used under the [Unsplash License](https://unsplash.com/license) (see `src/Attributions.md`).
- **YouTube** embeds (`youtube.com/embed/...`) for sample highlight videos, under [YouTube's Terms of Service](https://www.youtube.com/t/terms).
- **shadcn/ui** components, copied into `src/components/ui`, used under the [MIT licence](https://github.com/shadcn-ui/ui/blob/main/LICENSE.md).

The demo is hosted on **Vercel** under [Vercel's terms](https://vercel.com/legal/terms).

## Where to look

| Feature | Source |
| --- | --- |
| Landing page and switching between views | [`src/App.tsx`](src/App.tsx) |
| Sample-data banner | [`src/DemoBanner.tsx`](src/DemoBanner.tsx), mounted in [`src/main.tsx`](src/main.tsx) |
| Athlete onboarding form | [`src/components/AthleteOnboarding.tsx`](src/components/AthleteOnboarding.tsx) |
| Athlete app (home, upload, offers, academics, NIL, visits, camps) | [`src/components/AthleteApp.tsx`](src/components/AthleteApp.tsx) |
| Recruiter sign-up | [`src/components/RecruiterSignup.tsx`](src/components/RecruiterSignup.tsx) |
| Recruiter app and the sample athletes (`mockAthletes`) | [`src/components/RecruiterApp.tsx`](src/components/RecruiterApp.tsx) |
| AI scouting report | [`src/components/ai-reports/`](src/components/ai-reports/), data in [`src/constants/aiReportData.ts`](src/constants/aiReportData.ts), notes in [`src/docs/AI_REPORTS_REFACTORING.md`](src/docs/AI_REPORTS_REFACTORING.md) |
| Types and helpers | [`src/types/`](src/types/), [`src/utils/athleteHelpers.ts`](src/utils/athleteHelpers.ts) |
| Brand colours | [`src/constants/colors.ts`](src/constants/colors.ts), [`src/COLOR_UPDATE_SUMMARY.md`](src/COLOR_UPDATE_SUMMARY.md) |
| UI primitives (shadcn/ui) | [`src/components/ui/`](src/components/ui/) |
| Build and hosting config | [`vite.config.ts`](vite.config.ts), [`vercel.json`](vercel.json) |

## Limitations, what I learned, what's next

**Limitations**

- No tests, no CI, no type-checking (no `typescript` dependency or `tsconfig.json`) and no linting.
- No backend, auth or persistence: refreshing the page resets everything, and the forms go nowhere.
- Some code is unused: `AthletePayment.tsx` has a view in `App.tsx` that nothing navigates to, `AthletePDFReport.tsx` is not imported, and `RecruiterApp.tsx` imports the old `DetailedAIReport` but only renders the refactored one.
- Very large generated components (`RecruiterApp.tsx` about 3,300 lines, `AthleteApp.tsx` about 2,000, `App.tsx` about 1,700) and many `any` types.
- The JavaScript bundle is one 624 kB chunk (154 kB gzipped) in a local `npm run build`, which triggers Vite's large-chunk warning.
- Recharts 2.x is no longer maintained (npm marks it deprecated in favour of v3).
- Images depend on hot-linked Unsplash URLs, which can break.

**What I learned**

- Figma Make gets a clickable, believable prototype out very quickly, but the export is a starting point: the code needs splitting, typing and tidying before real features go in.
- In a demo full of convincing numbers, a plain "this is sample data" banner matters.

**What's next**

- Add a type-check step (`typescript` + `tsconfig.json`), a linter and a GitHub Actions workflow that builds on every PR.
- Remove the dead code and split the large components, starting with `RecruiterApp.tsx`.
- Apply the overhaul plan in [Athlink-Design-System-MVP](https://github.com/justcallmepratt/Athlink-Design-System-MVP).
- Code-split the recruiter and athlete apps to shrink the first load.

## Licence

MIT for the code in this repo. See [LICENSE](LICENSE). Third-party parts keep their own licences: shadcn/ui (MIT) and Unsplash photos (Unsplash License), as listed in [`src/Attributions.md`](src/Attributions.md).
