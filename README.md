# Siddharth P P — Personal Portfolio

A single-page personal portfolio and print-ready resume website built for **Siddharth P P** using semantic HTML5, Tailwind CSS (CDN), Lucide Icons, and vanilla JavaScript.

**Repository:** [github.com/siddjr-05/Portfolio](https://github.com/siddjr-05/Portfolio)

---

## Tech Stack

- **Markup & Styling:** Semantic HTML5, [Tailwind CSS (CDN)](https://tailwindcss.com/), custom CSS (`glass-panel` glassmorphism, architectural grid canvas, `@media print` A4 stylesheet)
- **Typography:** Google Fonts — `Outfit`, `Inter`, `Fira Code`
- **Icons:** [Lucide Icons](https://lucide.dev/)
- **Interactivity:** Vanilla JavaScript (no build step required)

---

## Key Features

- **Split-Screen Architecture:**
  - **Left Sticky Identity Rail:** Animated multi-stop gradient header banner with geometric rings, `Open to Roles` live status indicator, portrait frame (`IMG-20260907-WA0153.jpg` with an inline SVG monogram fallback and interactive camera button for live local photo preview), key-value academic/contact details, one-click clipboard copy for email and phone, and **LinkedIn**, **GitHub**, and **Print / Export Resume PDF** actions.
  - **Right Interactive Workspace:** Accessible tabbed navigation across four views:
    1. **Overview:** Executive bio, 4-card highlight strip (`5,000+` SkillRack points, `CSBSA` Office Bearer, `3rd Year` B.Tech CSBS, `2+ Certs`), and academic & leadership timeline.
    2. **Projects:** Interactive category filters (`All`, `Web`, `Python`, `DSA`) for *Business Analytics Dashboard*, *Predictive Data Modeling Suite*, and *DSA & Placement Prep Repositories*.
    3. **Skills & Certs:** Animated proficiency bars, categorized technical skill pills, and verified certification cards (*GenAI Governance Certification* — Infosys Springboard; *Oracle Learning Explorer: Oracle Java* — Oracle MyLearn).
    4. **Message Me:** Contact form that formats inquiries into a `mailto:` redirect with a live-updated fallback link and toast notifications.
- **Print / PDF Export:** Dedicated `@media print` rules expand Overview, Projects, and Skills & Certs into a clean A4 resume layout while hiding interactive UI controls.

---

## Project Structure

```text
Portfolio/
├── index.html   # Complete single-page portfolio & print-ready resume
└── README.md    # Project documentation
```

> **Optional Portrait Image:** Place `IMG-20260907-WA0153.jpg` in the root folder alongside `index.html` to load it automatically on startup, or use the in-page camera button to preview any local image.

---

## Local Usage

No build tools or package installation are required:

1. Clone the repository:
   ```bash
   git clone https://github.com/siddjr-05/Portfolio.git
   cd Portfolio
   ```
2. Open `index.html` directly in your browser (or serve it with any static file server).

---

## Contact

- **Email:** `siddharth.pp05@gmail.com`
- **LinkedIn:** [linkedin.com/in/siddharth-p-p-0a2405350](https://www.linkedin.com/in/siddharth-p-p-0a2405350)
- **GitHub:** [github.com/siddjr-05](https://github.com/siddjr-05)
