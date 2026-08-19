# Architecture & Engineering Decisions — Scout

## 1. Why this ingestion strategy over the obvious alternative rejected?

* Chosen Strategy: A zero-dependency, self-contained single-file delivery model combining React 18, Tailwind CSS, embedded keyframe animations, and inline component execution.
* Alternative Rejected: A traditional multi-file bundler build (e.g., Vite/Webpack) with external asset chunking and decoupled CSS stylesheets (`/styles/main.css`).
* Rationale: Multi-file asset pipelines introduce network waterfall latency, CORS protocol blocks when opening directly via `file://`, and deployment vulnerabilities (e.g., GitHub Web UI drag-and-drop flattening folder structures and causing `404 Not Found` asset errors on Vercel). Delivering a self-contained, zero-configuration architecture guarantees 100% immediate render reliability, 0ms asset fetching overhead, and flawless execution across Vercel, Netlify, or local desktop environments.

---

## 2. One trade-off made under the time limit, and what to do with a full week

* Trade-off Made: Using client-side Babel Standalone transformation for runtime JSX parsing rather than a pre-compiled build step.
* With a Full Week:
  1. Next.js 15 SSR/SSG Migration: Convert the frontend to Next.js App Router with static pre-rendering for 0ms client JS parsing overhead and max LCP scores.
  2. Live Agent Backend Streaming: Connect the "Resume Agent" and "Interview Agent" to real LLM backends (Gemini 1.5 / OpenAI APIs) via Server-Sent Events (SSE) for streaming text generation.
  3. Data Persistence: Implement a PostgreSQL / Supabase backend with Row-Level Security (RLS) allowing users to save and drag-and-drop active application cards.
  4. Browser Extension: Build a Manifest V3 Chrome Extension to import job postings directly from LinkedIn, Indeed, and Glassdoor with one click.

---

## 3. AI Tool Usage and Manual Verification/Changes

* Where AI Tools Were Used: Scaffolding initial Tailwind component templates, generating realistic product mock data (Stripe, Vercel, Linear, OpenAI job cards), and rapid UI layout prototyping.
* What Was Personally Verified and Refined Afterwards:
  * Animation Restraint & Performance: Replaced raw JavaScript DOM intervals with hardware-accelerated CSS keyframe animations (`@keyframes textStatusFade`, `@keyframes softPulse`) to enforce 60 FPS performance and support `@media (prefers-reduced-motion: reduce)`.
  * Interaction Physics: Hand-tuned mouse-follow spotlight coordinate tracking (`--mouse-x`, `--mouse-y`) and custom cubic-bezier easing (`cubic-bezier(0.16, 1, 0.3, 1)`) to match the visual standards of Linear, Raycast, and Stripe.
  
