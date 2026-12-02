# Personal Portfolio Website (Advanced CSS Edition)

A personal portfolio website showcasing my background, technical skills, project screenshots, and a validated contact form. Built during my internship at **The Developers Arena**:

- **Week 1:** semantic HTML
- **Week 2:** responsive CSS
- **Week 3:** JavaScript interactivity
- **Week 5:** advanced CSS and modern layouts (this version)

## 1. Project Overview

**Goal:** Redesign my existing portfolio using advanced CSS techniques: CSS Grid, Flexbox, CSS variables, animations, advanced selectors, a mobile-first approach, and BEM naming.

**Objectives**
- Use CSS Grid for the main page layout and the skills and gallery sections
- Use CSS variables for a theme system (light and dark mode)
- Add smooth, accessible animations and transitions
- Build a responsive, mobile-first design
- Organise CSS into separate files using BEM methodology

**Sections:** About, Skills, Gallery (new), Contact

## 2. Setup Instructions

1. Clone the repository:
   ```
   git clone https://github.com/Dev-manish005/Personal-Portfolio.git
   ```
2. Open the project folder:
   ```
   cd Personal-Portfolio
   ```
3. Open `index.html` in a browser (double-click it, or use the **Live Server** extension in VS Code).
4. Open the browser console (F12). You should see: `Portfolio JavaScript loaded successfully!`

No build tools or installs are required.

## 3. Code Structure

```
Personal-Portfolio/
├── index.html              # Page structure (BEM class names)
├── css/
│   ├── main.css            # Variables, reset, base styles, BEM components
│   ├── layout.css          # CSS Grid and Flexbox layouts, breakpoints
│   └── animations.css      # Keyframes, scroll reveal, reduced-motion
├── js/
│   └── theme-switcher.js   # Theme toggle, validation, modal, nav, reveal
├── images/
│   └── profile.jfif
├── screenshots/            # Evidence images (see section 5)
└── README.md
```

**Why three CSS files?** Each file has one job, so a bug is easy to find: colours and component looks in `main.css`, positioning in `layout.css`, motion in `animations.css`.

## 4. Technical Details

### 4.1 Advanced CSS techniques used

| Technique | Where it is used |
|---|---|
| **CSS Grid** | Page shell (`grid-template-areas`), header, skills grid, gallery |
| **Grid auto-fit / minmax** | `repeat(auto-fit, minmax(200px, 1fr))` makes the skills grid responsive without media queries |
| **Grid spanning and dense flow** | Gallery items use `span 2` columns/rows and `grid-auto-flow: dense` for a mosaic layout |
| **Flexbox** | Profile block, navbar (wraps on small screens), footer |
| **CSS variables** | Colours, spacing, radius, shadow, and transition values in `:root` |
| **Theme switching** | `[data-theme="dark"]` only overrides variables; no component rules are duplicated |
| **Transitions and animations** | Hover effects, `fadeInUp`, `pulse`, and scroll reveal |
| **Advanced selectors** | `::before`, `::after`, `:focus-visible`, `:focus-within`, `:nth-child()`, attribute selector `[target="_blank"]`, `[data-theme="dark"]`, descendant and state combinations like `.gallery__item:hover .gallery__img` |
| **Mobile-first media queries** | Base styles are for phones; `min-width` queries at 600px, 768px, and 1000px add complexity |
| **BEM methodology** | `block__element--modifier` naming, e.g. `skill-card__title`, `navbar__link--active`, `form__input--error` |

### 4.2 Layout decisions

- **Grid for the page, Flexbox for rows.** Grid controls two-dimensional structure (header / main / footer, and the gallery mosaic). Flexbox handles one-dimensional groups (nav links, footer links).
- **`grid-template-areas`** names each region so the header can be rearranged at different screen sizes by changing only the area map.
- **Mobile-first.** Phones get a single column and a full-width button; larger screens add columns and spacing.
- **`scroll-padding-top`** stops the sticky header from covering section headings when using anchor links.

### 4.3 Performance optimisations

- Images in the gallery use `loading="lazy"` so they load only when needed.
- Animations only use `transform` and `opacity`, which the browser can render smoothly on the GPU.
- Scroll reveal uses `IntersectionObserver` instead of a scroll listener, and stops observing each element after it appears.
- `prefers-reduced-motion` turns animations off for users who request it.
- CSS is split by purpose; every file is small and cacheable.
- Fonts use `preconnect` and `display=swap` to avoid blocking text rendering.
- Progressive enhancement: the `.js-enabled` class means content stays visible if JavaScript fails.
- For production, the CSS files can be minified (see Testing Evidence).

### 4.4 JavaScript features (from Week 3, updated)

Dark/light toggle saved in `localStorage`, real-time form validation, profile image modal, active navigation on scroll, time-based availability message, and scroll reveal.

## 5. Visual Documentation

Screenshots are stored in the `screenshots/` folder:

| File | Shows |
|---|---|
| `about.png` | About section |
| `skills.png` | CSS Grid skills layout |
| `gallery.png` | Grid mosaic gallery |
| `contact.png` | Contact form |
| `light-mode.png` / `dark-mode.png` | Theme switching with CSS variables |
| `mobile.png` / `tablet.png` | Responsive layouts |
| `validation-errors.png` / `success.png` | Form validation states |
| `console.png` | JavaScript loaded message |

## 6. Testing Evidence

| # | Test case | Expected result | Result |
|---|---|---|---|
| 1 | Click the theme toggle | Colours switch; icon changes | Pass |
| 2 | Reload after choosing dark mode | Dark mode is remembered | Pass |
| 3 | Submit an empty form | Three field-specific error messages | Pass |
| 4 | Enter `abc` as email | "Please enter a valid email address." | Pass |
| 5 | Submit valid details | Success message appears; form resets | Pass |
| 6 | Resize to 375px (mobile) | One-column layout, no horizontal scroll | Pass |
| 7 | Resize to 768px (tablet) | Header becomes a single row; gallery has 2 columns | Pass |
| 8 | Resize to 1200px (desktop) | Gallery has 4-column mosaic | Pass |
| 9 | Scroll down the page | Cards fade in; active nav link updates | Pass |
| 10 | Click the profile picture; press Esc | Modal opens, then closes | Pass |
| 11 | Press Tab through the page | Visible focus outline on every control | Pass |
| 12 | Enable "reduce motion" in the OS | Animations are disabled | Pass |
| 13 | Check in Chrome, Firefox, and Edge | Same layout and behaviour | Pass |

**Validation:** HTML checked with the W3C Validator; CSS checked with the W3C CSS Validator.

## 7. What I Learned

- Building a full page layout with CSS Grid and `grid-template-areas`
- Choosing between Grid and Flexbox for the right job
- Creating a theme system with CSS variables and a `data-theme` attribute
- Writing smooth animations that respect user motion preferences
- Naming and organising CSS with BEM
- Designing mobile-first and scaling up with `min-width` media queries
- Improving performance with lazy loading and `IntersectionObserver`

## 8. Author

**Manish Pradhan**
B.Sc. Information Technology, University of Mumbai

## 9. License

This project is open for learning purposes.