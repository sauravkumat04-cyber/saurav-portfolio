# Portfolio Code Study Guide & Trainer Viva Prep
**For:** Saurav Kumar — **AU Ignite Future Skills Academy**  
**Files covered:** `index.html` & `style.css` (inside `f:\COACHING\saurav-portfolio\`)

---

## 1. How to Open & Run in VS Code (60 Seconds)
1. Open **VS Code** → **File → Open Folder** → choose `f:\COACHING\saurav-portfolio` (or unzip `saurav-portfolio-html-css.zip` into a new folder).
2. You only need **`index.html`** and **`style.css`** in the same folder (plus `assets/` if you want your photo & resume PDF to show).
3. **To preview:**
   - Install the **Live Server** extension in VS Code → right-click `index.html` → **Open with Live Server**.
   - *(Or simply double-click `index.html` to open it in Chrome.)*
4. **To test mobile view:** Press **`F12`** (or `Ctrl + Shift + I`) → click the **phone/tablet icon** (`Ctrl + Shift + M`) → switch between `390px` (iPhone), `768px` (iPad), and `1440px` (Desktop).

---

## 2. How `index.html` Is Organized (Top to Bottom)

| Block | Tags Used | Why It's Written This Way |
|---|---|---|
| **Document Header** | `<!DOCTYPE html>`, `<html lang="en">` | Tells the browser to render modern HTML5 standards and sets language to English for screen readers & SEO. |
| **`<head>` (Invisible Metadata)** | `<meta charset="UTF-8">`, `<meta name="viewport">`, `<title>`, `<meta name="description">`, `<link rel="canonical">`, Open Graph, `JSON-LD` | Controls character encoding, mobile scaling, Google search snippet, social preview card, favicon, and stylesheet link. |
| **1. Sticky Global Nav** | `<header class="global-nav">`, `<nav aria-label="Primary Navigation">` | Holds your wordmark (`Saurav.`) and section anchor links (`#about`, `#skills`, `#projects`, `#achievements`, `#contact`). |
| **Announcement Ribbon** | `<div class="ribbon">` | Thin highlight bar right under the header linking to your downloadable `assets/resume.pdf`. |
| **2. Hero Section** | `<section class="hero band-light">`, `<h1>` | Only **one `<h1>`** per page (best for SEO & accessibility). Holds your role kicker, name, two pill CTAs, and browser-frame profile photo card. |
| **3. About & Education** | `<section id="about" class="band band-dark">`, `<article class="glass-card">` | Full-bleed dark contrast band with 3 Bento cards (`Who I Am`, `Education`, `Training`). |
| **4. Skills & Tools** | `<section id="skills">`, `<ul class="tag-list">` | Semantic unordered list `<ul>/<li>` styled as clean horizontal pill tags across 3 groups. |
| **5. Projects Grid** | `<section id="projects">`, `.promo-wide`, `.promo-pair` | Showcase layout: wide tile for Project 01, 2-column split for Projects 02 & 03, wide dark tile for Project 04 (`MERN LMS Platform`). |
| **6. Training & Academic Work** | `<section id="achievements">` | Highlights AU Ignite Future Skills Academy, interactive academic study tools, and SDLC/CI workflow. |
| **7. FAQ Accordion** | `<details>` + `<summary>` | Native HTML expandable Q&A widget (also matches the `FAQPage` JSON-LD schema for Google). |
| **8. Contact & Form** | `<section id="contact">`, `<form action="mailto:..." enctype="text/plain">` | 3 clickable contact cards + accessible `<label for="...">` form connected to inputs via matching `id`s. |
| **9. Footer** | `<footer class="site-footer">` | Summary line, copyright, quick section links, and `#top` back-to-top anchor. |

---

## 3. How `style.css` Works (Key Concepts to Know Cold)

1. **CSS Custom Properties (`:root` variables):**
   ```css
   :root {
     --bg-light: #f5f5f7;
     --bg-dark: #000000;
     --ink: #1d1d1f;
     --blue: #0071e3;
   }
   ```
   Variables defined on `:root` are global. Changing `--blue` in **one place** updates every button, link, and accent across the entire site.

2. **Universal Reset + `box-sizing: border-box`:**
   ```css
   *, *::before, *::after {
     box-sizing: border-box;
     margin: 0;
     padding: 0;
   }
   ```
   With `border-box`, padding and borders stay **inside** an element's declared width, so cards never unexpectedly expand and break the grid.

3. **Fluid Typography with `clamp()`:**
   ```css
   .display-xl {
     font-size: clamp(2.8rem, 6.2vw, 4.5rem);
   }
   ```
   `clamp(min, preferred, max)` smoothly scales the heading between `2.8rem` (mobile) and `4.5rem` (desktop) based on `6.2%` of viewport width.

4. **Frosted-Glass Sticky Header:**
   ```css
   .global-nav {
     position: sticky;
     top: 0;
     background-color: rgba(251, 251, 253, 0.84);
     backdrop-filter: saturate(180%) blur(20px);
   }
   ```
   `sticky` keeps the header pinned at `top: 0` while scrolling, and `backdrop-filter: blur(20px)` blurs whatever passes behind it.

5. **CSS Grid vs Flexbox (Used Together!):**
   - **Grid** (`display: grid; grid-template-columns: repeat(3, 1fr);`) is **2-dimensional** — ideal for the 3-column Bento cards, `.promo-wide`, and `.promo-pair`.
   - **Flexbox** (`display: flex; justify-content: space-between; flex-wrap: wrap;`) is **1-dimensional** — ideal for navigation bars, button rows, tag lists, and footer alignment.

6. **Preventing Grid Overflow (`min-width: 0`):**
   By default, CSS Grid items resist shrinking smaller than their longest child content. Adding `min-width: 0;` to `.glass-card`, `.white-card`, `.promo-tile`, and `.contact-tile` prevents horizontal scrolling on narrow phones.

7. **Responsive Breakpoints (`@media`):**
   - **Desktop (`> 960px`):** 3-column Bento cards, wide horizontal Project 01/04 tiles, 2-column Project 02/03 pair.
   - **Tablet (`max-width: 960px`):** Bento & Contact become 2 columns; wide & paired promo tiles stack vertically.
   - **Mobile (`max-width: 640px`):** Everything becomes 1 clean column, centered nav links, stacked hero card, full-width buttons.

8. **Accessibility Rules:**
   - `:focus-visible` shows clear blue outlines for keyboard (`Tab`) users.
   - `@media (prefers-reduced-motion: reduce)` turns off animations/transitions for users sensitive to motion.

---

## 4. 20 Cross-Questions Trainers Ask (With Crisp Answers)

1. **Why did you use `<header>`, `<main>`, `<section>`, `<article>`, and `<footer>` instead of `<div>`?**  
   *Answer:* Those are **semantic HTML5 tags**. They tell browsers, screen readers, and Google exactly what role each part plays, which improves accessibility and SEO.

2. **What happens if you remove `<meta name="viewport" content="width=device-width, initial-scale=1.0">`?**  
   *Answer:* Phones zoom out to render a tiny ~980px desktop page instead of triggering mobile `@media` queries cleanly.

3. **How many `<h1>` tags should a page have and why?**  
   *Answer:* One main `<h1>` (`Saurav Kumar`) for clear document hierarchy, screen-reader navigation, and SEO relevance, followed by `<h2>` for sections and `<h3>` for cards.

4. **What is the difference between `id` and `class` in HTML/CSS?**  
   *Answer:* An `id` must be **unique** per page (used for anchor links like `#projects` or `<label for="email">`). A `class` is **reusable** across many elements (like `.white-card` or `.btn`).

5. **What is the difference between `display: flex` and `display: grid`?**  
   *Answer:* Flexbox aligns items along **one axis** (row *or* column), great for navbars and buttons. Grid handles **two axes** (rows *and* columns), great for Bento card layouts and promo grids.

6. **What does `1fr` mean in `grid-template-columns: repeat(3, 1fr)`?**  
   *Answer:* `fr` stands for **fractional unit**. `repeat(3, 1fr)` divides available horizontal space (after `gap`) into **3 equal fractions**.

7. **Why do you use `box-sizing: border-box`?**  
   *Answer:* Default `content-box` adds padding and border *outside* the width, causing layout overflow. `border-box` keeps padding and border *inside* the declared width.

8. **What is the difference between `position: sticky` and `position: fixed`?**  
   *Answer:* `fixed` removes the element from normal flow and floats over content immediately. `sticky` behaves normally until scrolled to `top: 0`, then sticks — so it keeps its natural space and doesn't hide the announcement ribbon.

9. **Why did you set `scroll-margin-top: 48px` on `.band`?**  
   *Answer:* Because the sticky navbar is ~46px tall. Without `scroll-margin-top`, jumping to `#about` or `#projects` would hide the section title under the header.

10. **What does `clamp(2.8rem, 6.2vw, 4.5rem)` do?**  
    *Answer:* It sets a responsive font size with a minimum (`2.8rem`), ideal viewport-based value (`6.2vw`), and maximum (`4.5rem`) — avoiding extra media queries for headings.

11. **Why use `rem` instead of `px` for font sizes?**  
    *Answer:* `rem` scales relative to the root `<html>` font size, so if a user increases browser font size for readability, the layout respects their preference.

12. **How does `object-fit: cover; object-position: center top;` help your profile photo?**  
    *Answer:* `cover` fills the circular frame completely without stretching or squishing, and `center top` ensures your face/head isn't cropped off.

13. **What is the difference between `margin` and `padding`?**  
    *Answer:* `padding` is space **inside** the border (between text and card edge). `margin` is space **outside** the border (separating neighboring elements).

14. **How do `<details>` and `<summary>` expand/collapse?**  
    *Answer:* They are **native HTML5 disclosure elements**. Clicking `<summary>` toggles the `open` attribute automatically in the browser, and our CSS swaps `+` for `−` using `.faq-item[open] summary::after`.

15. **What does `target="_blank" rel="noopener noreferrer"` do on external links?**  
    *Answer:* `target="_blank"` opens in a new tab. `rel="noopener noreferrer"` prevents the new page from accessing `window.opener` (security protection against reverse tabnabbing).

16. **How does your `mailto:` contact form work?**  
    *Answer:* Setting `action="mailto:sauravkumat04@gmail.com"` with `enctype="text/plain"` asks the browser to open the visitor's default email app with Name, Email, and Message pre-filled. *(Next upgrade in MERN: connect it to an Express + Nodemailer API!)*

17. **What does `border-radius: 980px` do on buttons?**  
    *Answer:* Any value larger than half the button's height creates a perfectly rounded **pill shape**, regardless of button width.

18. **What is a `canonical` link tag and why add it?**  
    *Answer:* Since the site is hosted on both Netlify and GitHub Pages, `<link rel="canonical" href="https://sauravkumar-portfolio-c27c.netlify.app/">` tells Google which URL is the official primary version to prevent duplicate-content splitting.

19. **What is `JSON-LD` structured data in `<head>`?**  
    *Answer:* A standardized Schema.org JSON block (`Person`, `WebSite`, `FAQPage`) that helps search engines understand entities (your name, college, location, links, FAQ) instead of guessing from raw text.

20. **How did you keep `index.html` and `style.css` fast and maintainable?**  
    *Answer:* External stylesheet (browser-cached via `_headers`), system font stack (zero external font latency), clean `:root` variables, modular reusable classes (`.band`, `.bento-3`, `.white-card`, `.promo-tile`), and descriptive section comments.
