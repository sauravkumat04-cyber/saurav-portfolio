# Finalized Optimized Prompt & SDLC Documentation

**Project:** Responsive Personal Portfolio Website — Saurav Kumar  
**Tech Stack:** Pure HTML5 & CSS3 (Zero JavaScript, Zero Frameworks)  
**Methodology:** Waterfall / Iterative SDLC (6 Phases)

---

## Part 1: Finalized Optimized Prompt
*(Built using Google's **Workspace with Gemini Prompting Guide** 4-part framework: **Persona · Task · Context · Format & Constraints**)*

> **Persona:** You are an experienced front-end web developer, UI/UX designer, and software engineering mentor who specializes in clean, beginner-friendly HTML5 & CSS3 websites and clear SDLC documentation.
>
> **Task:** Plan, design, build, test, prepare for deployment, and document a responsive personal portfolio website for me following all phases of the **SDLC (Software Development Life Cycle)**. After the website is verified, generate a complete 5-minute English presentation script and a structured PowerPoint (`.pptx`) deck covering the project, screenshots, code walkthrough, and SDLC phases.
>
> **Context:** I am **Saurav Kumar** (`SK`), a **B.Tech Final Year** student at **Poornima Institute of Engineering and Technology (PIET)** and an **Aspiring Web Developer**. My portfolio targets **recruiters and internship/job interviewers**, while also serving as my college project presentation for **faculty and classmates**. It will showcase:
> - **Languages & Web:** HTML, CSS, Python, C
> - **Developer Tools:** Git, GitHub, VS Code
> - **3 Live Mini-Projects (built in pure HTML & CSS and linked inside the portfolio):**
>   1. Bilingual Study Notes Showcase
>   2. Tech Event / Coaching Landing Page
>   3. Student Expense & Task Dashboard UI
> - **Editable starter placeholders:** Certifications & Achievements, `resume.pdf`, email (`saurav.kumar@example.com`), GitHub (`github.com/your-username`), and LinkedIn (`linkedin.com/in/your-profile`).
>
> **Format & Constraints:**
> - **Tech stack:** Pure **HTML5 and CSS3 only** (no JavaScript, no frameworks, no build tools, no external dependencies that break offline).
> - **Code quality:** Simple, readable, beginner-friendly structure with **clear comments** on every section and key CSS rule so I can understand and explain the code easily.
> - **Visual design:** **Apple.com/in-inspired** minimalist showcase design (`#ffffff`, `#f5f5f7`, `#000000`, `#0071e3`), SF Pro system font stack with tight negative tracking, translucent frosted glass 46px sticky nav bar, clean alternating full-bleed bands, Bento cards, and Apple-style promo project tiles.
> - **Responsiveness:** Fully responsive across desktop (`1440px`), tablet (`768px`), and mobile (`390px`) using Flexbox, CSS Grid, and `@media` queries. Simple wrapping top navigation bar.
> - **Deliverables:** Complete `saurav-portfolio/` project ready for **GitHub Pages** (`.nojekyll`, `README.md`, `index.html`, `style.css`, 3 live mini-projects, `assets/resume.pdf`), verified responsive screenshots, **SDLC documentation**, a **5-minute English presentation script**, and a **full `.pptx` slide deck**.

---

## Part 2: SDLC Model Applied (6 Phases)

### Phase 1: Requirement Gathering & Analysis
- Conducted structured interactive Q&A (Rounds 1 & 2 + personal details form).
- Locked target persona (recruiter-ready B.Tech CS fresher), aesthetic (dark navy + cyan), sections (all 7), pure HTML/CSS constraint, GitHub Pages target, and presentation scope.
- Verified that no personal credentials were accessed; safe editable placeholders (`<!-- EDIT HERE -->`) used for contact links and certifications.

### Phase 2: Planning & System Design
#### A. Folder & File Structure
```text
saurav-portfolio/
├── index.html                        # Main responsive portfolio page (commented)
├── style.css                         # Main dark-theme responsive stylesheet (commented)
├── .nojekyll                         # Tells GitHub Pages to serve files directly
├── README.md                         # Easy guide: how to edit placeholders & deploy
├── FINAL_PROMPT_AND_SDLC.md          # This file (optimized prompt + SDLC report)
├── PRESENTATION_SCRIPT.md            # ~5-minute English slide-by-slide speaker script
├── assets/
│   └── resume.pdf                    # Clean starter resume placeholder (replace anytime)
└── projects/
    ├── bilingual-notes/              # Live Mini-Project 1 (Pure HTML + CSS)
    │   ├── index.html
    │   └── style.css
    ├── tech-event/                   # Live Mini-Project 2 (Pure HTML + CSS)
    │   ├── index.html
    │   └── style.css
    └── student-dashboard/            # Live Mini-Project 3 (Pure HTML + CSS)
        ├── index.html
        └── style.css
```

#### B. Design System Tokens (CSS Variables)
| Token | Hex / Value | Purpose |
|---|---|---|
| `--bg-dark` | `#0b1120` | Primary page background (deep navy) |
| `--bg-surface` | `#111827` | Alternate section & subtle panel background |
| `--bg-card` | `#162033` | Elevated cards & form container |
| `--border` | `#24324b` | Crisp low-contrast card & divider borders |
| `--accent` | `#38bdf8` | Primary cyan-blue highlight & interactive links |
| `--accent-strong` | `#0ea5e9` | Primary button & active hover accent |
| `--text-main` | `#f1f5f9` | High-contrast body & heading text |
| `--text-muted` | `#94a3b8` | Secondary descriptions, labels & captions |
| Font stack | `'Segoe UI', system-ui, -apple-system, sans-serif` | Clean, zero-latency system fonts (works offline!) |

#### C. Responsive Breakpoints
- **Desktop (`> 900px`):** Max width `1100px`, 2-column Hero & Contact, 3-column Projects & Achievements grid.
- **Tablet (`≤ 900px`):** Hero stacks cleanly, Projects/Cards switch to 2 columns.
- **Mobile (`≤ 600px`):** Single-column layout, wrapping compact nav links, full-width touch-friendly buttons, tighter section padding.

### Phase 3: Development
- Semantic HTML5 tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- CSS Custom Properties (`:root`) for easy 1-line color edits.
- Clear section dividers and plain-English comments explaining *what* and *why*.
- Zero JavaScript: smooth scrolling via `scroll-behavior: smooth`, hover lift via `transform: translateY(-5px)`, subtle entrance animation via `@keyframes fadeUp`.
- 3 complete, standalone mini-projects linked via relative paths (`./projects/.../index.html`).

### Phase 4: Testing & Verification
- **HTML & CSS Validation:** Verify matching tags, semantic structure, alt/aria labels, no broken internal links or missing assets.
- **Cross-Viewport Testing:** Capture real screenshots using headless Chrome at Desktop (`1440×900`), Tablet (`768×1024`), and Mobile (`390×844`) plus all 3 mini-projects; inspect visually for overflow, contrast, spacing, and alignment.
- **Accessibility Checks:** Readable contrast (`>= 4.5:1` for primary body text), clear focus outlines, proper heading hierarchy (`h1` → `h2` → `h3`), labeled form fields.

### Phase 5: Deployment (GitHub Pages)
- Include `.nojekyll` and relative paths (`./assets/...`, `./projects/...`) so GitHub Pages serves everything with zero path errors.
- Initialize local Git repository inside `saurav-portfolio/` with initial clean commit.
- Document exact 3-step push & GitHub Pages enablement guide inside `README.md`.

### Phase 6: Maintenance & Presentation
- All editable items tagged with `<!-- EDIT HERE -->` comments so Saurav can update email, GitHub, LinkedIn, photo, resume PDF, and certificates in under 5 minutes.
- Complete **5-minute English presentation script** and **full `.pptx` slide deck** with real project screenshots and SDLC visuals.
