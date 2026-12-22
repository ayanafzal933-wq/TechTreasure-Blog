# TechTreasure Blog – Design Guide

## Creative Theme: Cyberpunk Neon
The website uses a dark futuristic aesthetic inspired by cyberpunk interfaces, combining deep midnight backgrounds with high-contrast glowing neon accents.

---

## 1. Color Palette
* **Primary Background (`#0d0d1a`):** Deep space dark blue/black to reduce eye strain and make neon colors pop.
* **Card Surface (`#16162b`):** Slightly elevated dark indigo for content containers and blog posts.
* **Primary Accent (`#ff007f`):** Electric Neon Pink used for main headings (`h1`) and article borders.
* **Secondary Accent (`#00ffcc`):** Cyber Cyan used for subheadings (`h2`), dividers, and subtle box glows.
* **Body Text (`#e0e0ff`):** Soft icy white for clean readability against dark surfaces.

---

## 2. Typography
* **Font Family:** `'Courier New', monospace`
* **Rationale:** Monospace typography evokes terminal screens, source code editors, and hacker culture, reinforcing the tech-focused identity of the blog.
* **Hierarchy:** 
  * `h1` uses larger font sizing with a CSS `text-shadow` glow.
  * `h2` uses cyan highlights to clearly separate blog post titles.

---

## 3. Layout Strategy
* **Single-Column Flow:** Content is organized vertically in a clean, readable column with consistent `20px` padding.
* **Card-Based Containers:** Each section and article is wrapped in a bordered container (`border-radius: 8px` or left accent bars) to separate distinct pieces of information visually.
* **Responsive Viewport:** Uses the standard `<meta name="viewport">` tag so text and containers adapt smoothly across desktop and mobile screens.
