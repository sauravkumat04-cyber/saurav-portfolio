# 5-Minute Presentation Script — Responsive Portfolio Website (SDLC)

**Presenter:** Saurav Kumar (B.Tech Final Year, PIET)  
**Audience:** College Faculty & Classmates  
**Total Duration:** ~5 minutes (13 slides — calm, clear, conversational pace)  
**Tip:** Speak naturally, pause briefly when changing slides, and point to the screen during the screenshot slides.

---

### Slide 1 — Title Slide *(0:00 – 0:20)*
> "Good morning/afternoon respected teachers and my dear friends. My name is **Saurav Kumar**, a final-year B.Tech student at **Poornima Institute of Engineering and Technology**. Today I am presenting my project: a **Responsive Personal Portfolio Website** built using **pure HTML5 and CSS3**, following the complete **Software Development Life Cycle (SDLC)**."

### Slide 2 — Agenda *(0:20 – 0:35)*
> "In the next five minutes, I will walk you through: why I built this project, the structured prompt framework I used, all six phases of the SDLC model, a visual preview of the website and three live mini-projects, a quick code walkthrough, how we deploy it on GitHub Pages, and finally future improvements."

### Slide 3 — Problem Statement & Goals *(0:35 – 0:55)*
> "As engineering students applying for internships and jobs, a plain PDF resume often isn't enough to stand out. Recruiters want to *see* your work quickly on both laptop and phone. Many beginners also jump straight into heavy frameworks they can't easily explain. So my goal was simple: build a fast, recruiter-ready, responsive portfolio using **only HTML and CSS** — with zero JavaScript and clean comments so I understand every single line."

### Slide 4 — Prompt Framework Used *(0:55 – 1:15)*
> "Before starting development, I also applied Google's **Workspace with Gemini 4-Part Prompting Framework**: **Persona, Task, Context, and Format**. Instead of writing a vague one-line request, I clearly defined the developer role, the SDLC steps, my real academic details, and strict constraints like pure HTML/CSS and beginner-friendly comments. That gave me much cleaner, structured results."

### Slide 5 — SDLC Model Overview *(1:15 – 1:35)*
> "To keep the project organized like real software engineering, I followed the **6-phase SDLC model**:
> 1. Requirement Gathering & Analysis
> 2. Planning & Design
> 3. Development
> 4. Testing & Verification
> 5. Deployment on GitHub Pages
> 6. Maintenance & Future Scope."

### Slide 6 — Phases 1 & 2: Requirements & Design *(1:35 – 2:00)*
> "In Phase 1, I finalized my target audience — recruiters and interviewers — along with my skills, education, and required sections. In Phase 2, I designed a minimalist **Apple.com/in-inspired** design system using soft studio gray (`#f5f5f7`), crisp white (`#ffffff`), dramatic black (`#000000`), and Apple blue (`#0071e3`) with tight-tracked SF Pro system typography and a frosted glass top bar. I also planned three responsive breakpoints: desktop above 960 pixels, tablet up to 960 pixels, and mobile below 640 pixels, plus a neat folder structure with a separate `projects/` folder."

### Slide 7 — Phase 3: Features & Portfolio Sections *(2:00 – 2:20)*
> "In Phase 3, I developed **seven core sections**: a sticky navigation bar, Hero banner with my styled `SK` initials avatar, About & Education, grouped Skills pills, three live Project cards, editable Certifications & Achievements, and a Contact section with both direct links and a pure-HTML `mailto:` form. Everything works with zero JavaScript."

### Slide 8 — Live Portfolio Preview (Desktop) *(2:20 – 2:40)*
> "Here is the real rendered desktop view of my portfolio. Notice the strong visual hierarchy, balanced spacing, glowing cyan accent ring around the initials avatar, and consistent card design. Every button gives a subtle lift on hover for smooth user feedback."

### Slide 9 — Phase 4: Responsive Design & Testing *(2:40 – 3:10)*
> "In Phase 4, I tested the website across multiple screen sizes using headless Chrome screenshots. On the right you can see both **Tablet** and **Mobile** views — the grids collapse smoothly from 3 columns to 2 columns to 1 column, the avatar moves cleanly above the text, and there is zero horizontal overflow. I also verified every local link, balanced CSS braces, and confirmed zero JavaScript tags."

### Slide 10 — Three Live Mini-Projects *(3:10 – 3:40)*
> "To make the portfolio genuinely useful for recruiters, I built **three standalone, clickable HTML & CSS mini-projects** right inside the site:
> - **First:** a **Bilingual Study Notes Showcase** with side-by-side English and Hindi notes plus a CSS-only revision checklist.
> - **Second:** **TechNova 2026**, a campus tech-event landing page with a schedule timeline and registration form.
> - **Third:** a **Student Expense & Task Dashboard UI** featuring KPI cards, a pure-CSS bar chart, and interactive strikethrough tasks."

### Slide 11 — Clean Code Walkthrough *(3:40 – 4:10)*
> "Here is a quick look at why the code is easy to maintain and explain. First, I used **CSS Custom Properties** inside `:root`, so changing a theme color once updates the entire site. Second, I used **CSS Grid and `@media` queries** for clean responsiveness. And third, I added clear **HTML section comments** and `EDIT HERE` markers so anyone can customize my email, links, photo, or resume in minutes."

### Slide 12 — Phase 5 & 6: Deployment & Future Scope *(4:10 – 4:40)*
> "For Phase 5, the project is **100% ready for GitHub Pages** — it includes a `.nojekyll` file, relative links, and a clean Git repository. Pushing to GitHub and enabling Pages takes under two minutes and gives a free public HTTPS URL. Under Phase 6, Maintenance & Future Scope, I plan to replace the starter resume and certificate placeholders, add a real profile photo, and later extend the site with JavaScript dark/light mode and a live form backend."

### Slide 13 — Conclusion & Q&A *(4:40 – 5:00)*
> "To conclude, this project helped me combine core HTML and CSS mastery with structured SDLC engineering, responsive design testing, and deployment readiness. Thank you so much for your time and attention! I am happy to take your questions."

---

## Quick Viva / Q&A Prep Cheat Sheet
- **Q: Why didn't you use JavaScript or React?**  
  *A:* For a static portfolio, pure HTML5 & CSS3 load instantly, have zero dependencies, are easier to host on GitHub Pages, and prove strong fundamentals before adding frameworks.
- **Q: How does the contact form work without a backend?**  
  *A:* It uses `action="mailto:..."`, which opens the visitor's default email app pre-filled with their message.
- **Q: How does the dashboard checklist or bar chart work without JavaScript?**  
  *A:* The checklist uses the CSS `:checked + span` sibling selector, and the bar chart uses inline CSS custom properties (`--w: 72%`) to set bar widths.
- **Q: Why did you include `.nojekyll`?**  
  *A:* It tells GitHub Pages to serve all static HTML/CSS files directly without running Jekyll processing.
- **Q: What happens when you change `--accent` in `style.css`?**  
  *A:* Because every button, badge, border highlight, and link references `var(--accent)`, the entire color theme updates in one line.
