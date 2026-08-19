<div align="center">
  <br />
  <img src="https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/sparkles.svg" width="48" height="48" alt="Scout Logo" />
  <h1>Scout — AI Job Search Workspace</h1>
  <p><strong>Organize your job search, tailor resumes, and prepare for interviews—all in one workspace.</strong></p>

  <p>
    <a href="https://vercel.com"><img src="https://img.shields.io/badge/Vercel-Ready-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel Ready" /></a>
    <a href="https://reactjs.org"><img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18" /></a>
    <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind_CSS-3.0-38BDF8?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="License MIT" /></a>
  </p>
  <br />
</div>

---

## ⚡ Overview

**Scout** is a premium, minimal AI-powered workspace designed for engineers, product designers, and professionals to approach their job search with strategy. Inspired by the software design philosophy of **Linear, Vercel, Raycast, and JobSpire**, Scout replaces scattered spreadsheets and browser tabs with a unified command center.

> *"Every application deserves a strategy."*

---

## ✨ Key Features & Software Intelligence

### 1. 🤖 Hero Dashboard & Live AI Agents
- **Resume Agent**: Status updates continuously loop through background ATS optimization stages:
  `Uploading Resume...` → `Parsing Resume...` → `Optimizing ATS Keywords...` → `Matching Skills...` → `Complete ✓`
- **Interview Agent**: Status updates continuously loop through research & planning stages:
  `Reading Job Description...` → `Researching Company...` → `Generating Questions...` → `Building Interview Plan...` → `Ready ✓`
- **Live Status Pulsing**: Hardware-accelerated CSS indicators and smooth `@keyframes textStatusFade` transitions.

### 2. ⌨️ Raycast / Linear Command Palette (`⌘K` / `Ctrl + K`)
- Press `⌘K` or click the command hint bar to trigger a filterable action launcher.
- Instant keyboard navigation for resume tailoring, interview prep generation, and pipeline management.

### 3. 🎯 AI Resume Tailoring Engine
- Context-aware ATS keyword match scoring (`94% Match`).
- Recommended bullet point revisions showing real-time impact gains (e.g., `+18% Match`).

### 4. 📊 Application Kanban Tracker
- Unified pipeline stages: `Wishlist`, `Applied`, `Interviewing`, `Offer`.
- Realistic job application cards with company badges, salary bands, and match indicators.

### 5. 🎙️ Interview Preparation & Voice Equalizer
- Role-specific technical and behavioral flashcards.
- Interactive AI strategic answer framework with dynamic 4-bar audio equalizer waveform (`wave-bar-1` to `4`).

---

## 🎨 Visual Design Philosophy

- **Color Palette**: Obsidian dark mode (`#030305`), crisp white typography (`#FFFFFF` / `#94A3B8`), and vibrant Electric Blue (`#3B82F6`) accents.
- **Hero Cursor Spotlight**: Interactive mouse-follow spotlight tracking (`--mouse-x`, `--mouse-y`) strictly scoped inside the hero section.
- **Editorial Typography**: Heading font `Plus Jakarta Sans`, body font `Inter`, and monospace font `JetBrains Mono`.
- **Glassmorphism**: Backdrop blur containers (`backdrop-filter: blur(12px) bg-[#090B10]/85`) with 1px subtle dark borders.

---

## 📁 Repository Structure

```
fruntend/
├── index.html        # Main HTML5 entry point with inline React 18 & Babel parsing
├── styles/
│   └── main.css      # CSS design system, keyframe animations & spotlight rules
├── js/
│   └── app.js        # React component definitions & icons library
├── vercel.json       # Production Vercel deployment configuration
├── serve.ps1         # Native PowerShell HTTP server (port 8080)
├── README.md         # Full project documentation
└── .gitignore        # Repository ignore definitions
```

---

## 🚀 Quick Start (Local Setup)

### Option A: Double-Click (No Dependencies Required)
Simply double-click `index.html` in your file explorer to launch the application directly in your web browser.

### Option B: Local Web Server (PowerShell)
To serve the site over HTTP on port 8080, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\serve.ps1
```
Then navigate to **[http://localhost:8080](http://localhost:8080)** in your browser.

---

## ☁️ Deployment (Vercel)

This repository includes a pre-configured `vercel.json` for 1-click Vercel deployment:

1. Import this repository at **[vercel.com/new](https://vercel.com/new)**.
2. Click **Deploy**. Vercel will host the production application with SSL automatically.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
