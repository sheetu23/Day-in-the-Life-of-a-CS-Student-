# 🎓 A Day in the Life of a CS Student

A fun, narrative-style webpage built as part of an internship task to learn and apply foundational **HTML**, **CSS**, and **JavaScript** concepts.

---

## 📌 Project Overview

Instead of a typical profile page, this project tells the story of a CS student's day — from the chaos of morning classes to the late-night coding grind — using scrolling sections, real photos, styled buttons, and an interactive mood checker.

---

## 🌟 Features

- **4 narrative sections** — Morning Classes, Afternoon Lab, Evening Break, and Night Study — each with its own colour theme and a real photo
- **Custom popup system** — replaces plain `alert()` with a styled in-page modal that works in all environments
- **"What's my mood right now?" button** — picks one of 12 random funny CS student moods on every click
- **Section buttons** — each time-of-day section has its own styled button that triggers a witty popup
- **Fake code snippets** — syntax-highlighted code blocks that match the narrative (and are actually funny)
- **Scroll reveal animations** — sections fade and slide in as you scroll, using `IntersectionObserver`
- **Fully responsive** — works on mobile, tablet, and desktop

---

## 🛠️ Built With

| Technology | What it does in this project |
|---|---|
| HTML5 | Page structure, sections, images, buttons, semantic elements |
| CSS3 | Custom properties, Grid & Flexbox layout, animations, responsive design |
| JavaScript (Vanilla) | Popup logic, random mood picker, scroll reveal with IntersectionObserver |
| Google Fonts | Caveat (headings), Inter (body), JetBrains Mono (code) |
| Unsplash | Free-to-use photos for each section |

---

## 📂 File Structure

```
project/
│
└── cs-student-day.html     # Single self-contained file (HTML + CSS + JS)
```

No frameworks. No build tools. No dependencies to install. Just open the file in a browser.

---

## 🚀 How to Run

1. Download `cs-student-day.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — no server or setup needed

---

## 🎨 Design Decisions

- **Zine / comic aesthetic** — ink-black hard drop shadows, Caveat handwritten font for headings, and colour-coded section strips give the page personality without relying on a UI library
- **Alternating image + text layout** — sections flip left/right using CSS `direction: rtl` trick on the grid
- **Custom popup instead of `alert()`** — browser `alert()` is blocked inside sandboxed iframes (like in preview tools), so a fully styled in-page popup was built from scratch
- **No frameworks** — everything is pure HTML, CSS, and JavaScript to demonstrate core fundamentals

---

## 💡 Concepts Demonstrated

**HTML**
- Semantic structure (`section`, `header`, `footer`, `h1`–`h2`, `p`, `button`)
- Images with `alt` text for accessibility
- Inline style overrides for per-section customisation

**CSS**
- CSS custom properties (variables) for theming
- CSS Grid and Flexbox for layout
- `clamp()` for fluid responsive typography
- `@keyframes` animations and `transition` for smooth interactions
- `aspect-ratio`, `object-fit`, `overflow: hidden` for image framing
- `IntersectionObserver`-triggered reveal classes
- Media queries for mobile responsiveness
- Pseudo-elements (`::before`) for decorative effects

**JavaScript**
- DOM manipulation (`getElementById`, `classList`, `textContent`)
- Event listeners (`onclick`, `addEventListener`)
- Arrays and random selection (`Math.random`, `Math.floor`)
- `IntersectionObserver` API for scroll-based animations
- Modular functions (`showPop`, `closePop`, `checkMood`)

---

## 📸 Screenshots

| Section | Theme |
|---|---|
| Hero | Dark ink background with ruled-line texture |
| Morning Classes | Cool blue (`#ddeeff`) |
| Afternoon Lab | Warm peach (`#fde8d4`) |
| Evening Break | Soft green (`#eaf3e0`) |
| Night Study | Deep indigo (`#1e1b3a`) |

---

## 🙋 Author

Built by a CS student (probably at 2 AM) for an internship HTML/CSS/JS fundamentals task.

> *"It works don't touch it."*  
> — every CS student, always
