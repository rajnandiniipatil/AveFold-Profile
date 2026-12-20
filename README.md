# AveFold Personal Profile Card

A responsive, accessible, single-page personal profile card built for the **AveFold Software Engineer Practical Assignment**. Designed with a clean dual-theme interface (Light Mode and Dark Mode), persistent theme preference, responsive mobile layout, and one-click email copying with live accessibility feedback.

---

## Project Overview

This project presents a personal developer profile card for **Rajnandini Patil**, a final-year B.Tech Computer Science student and aspiring software engineer from Kolhapur, Maharashtra, India. It is engineered as a lightweight, self-contained HTML/CSS/JavaScript webpage with zero external dependencies, ensuring fast loading, crisp typography, and reliable cross-device usability.

---

## Objectives

- Present personal profile details, bio, and core technical skills cleanly inside a focused card layout.
- Implement a smooth, persistent **Light / Dark Mode** theme switcher using `localStorage`.
- Ensure full **responsive behavior** across desktop and mobile viewports without horizontal overflow.
- Provide practical interactivity through a **Copy Email** button with clipboard fallback and accessible status feedback.
- Maintain semantic HTML5 structure, keyboard focus visibility, and ARIA support throughout the page.

---

## Technologies Used

| Category | Technology / Standard |
| :--- | :--- |
| **Markup** | HTML5 (Semantic Landmarks & ARIA Attributes) |
| **Styling** | CSS3 (Custom Properties, Flexbox, CSS Grid, Media Queries, `clamp()`, `prefers-reduced-motion`) |
| **Scripting** | Vanilla JavaScript (ES6+, `localStorage`, Clipboard API with `execCommand` fallback) |
| **Graphics** | Inline SVG Icons (Zero external asset dependencies) |
| **AI Tooling** | OpenAI Codex (Development & verification assistance) |

---

## Features

- **Personal Profile Card:** Displays circular initials avatar (`RP`), full name, role, location, concise biography, and footer attribution.
- **Technical Skills Showcase:** Highlights core skills (`Java`, `Spring Boot`, `React`) as styled pill badges.
- **Light & Dark Mode Toggle:** Switches seamlessly between light and dark color tokens, applies the saved theme before initial paint to prevent flicker, and persists the user's choice in `localStorage` (`profile-theme`).
- **One-Click Copy Email:** Copies `rajnandinipatil928@gmail.com` using the modern `navigator.clipboard.writeText` API, gracefully falling back to a temporary `<textarea>` and `document.execCommand('copy')` when opened via local `file://` URLs.
- **Live Accessibility Feedback:** Announces clipboard status updates via an `aria-live="polite"` status region (`"Email copied to clipboard."`) that auto-clears after 5 seconds.
- **External Connect Links:** Direct links to Email (`mailto:`), GitHub, and LinkedIn with secure `rel="noopener noreferrer"` attributes and hover elevation effects.
- **Responsive & Accessible Layout:** Adapts cleanly below `560px` viewport width, supports `:focus-visible` outlines, and respects `prefers-reduced-motion`.

---

## Screenshots

### Application Interface & Features

| Upper Card / Overview | Lower Card / Interactive Controls |
| :---: | :---: |
| ![Desktop Light Mode](screenshots/desktop-light-overview.jpeg)<br>**Desktop Light Mode** — Header, Cover, Avatar, Bio & Skills | ![Desktop Light Mode - Connect and Footer](screenshots/desktop-light-connect.jpeg)<br>**Desktop Light Mode** — Connect Links, Copy Email & Footer |
| ![Desktop Dark Mode](screenshots/desktop-dark-overview.jpeg)<br>**Desktop Dark Mode** — Header, Cover, Avatar, Bio & Skills | ![Desktop Dark Mode - Connect and Footer](screenshots/desktop-dark-connect.jpeg)<br>**Desktop Dark Mode** — Connect Links, Copy Email & Footer |
| ![Mobile Responsive View](screenshots/mobile-responsive-overview.jpeg)<br>**Mobile Responsive View (`400×554`)** — Header, Avatar & Bio | ![Mobile Responsive View - Connect and Footer](screenshots/mobile-responsive-connect.jpeg)<br>**Mobile Responsive View (`400×554`)** — Skills, Connect & Stacked Email |
| ![Additional Functional Feature - Copy Email](screenshots/additional-feature-copy-email.jpeg)<br>**Additional Functional Feature** — Copy Email Confirmation Notice | **Copy Email Feature Highlights**<br>• Copies `rajnandinipatil928@gmail.com` in one click<br>• Uses `navigator.clipboard` with `execCommand` fallback<br>• Displays `"Email copied to clipboard."` live notice (`aria-live="polite"`) |

### Final Test Verification

| Final Test Results (Part 1) | Final Test Results (Part 2) |
| :---: | :---: |
| ![Codex Final Test Results - Part 1](screenshots/testing-results-part-1.jpeg)<br>**Verification Summary (Part 1)** — Rendering, Profile, Theme & Links | ![Codex Final Test Results - Part 2](screenshots/testing-results-part-2.jpeg)<br>**Verification Summary (Part 2)** — Links, Responsiveness & JS |

---

## Project Structure

```text
AveFold-Profile/
├── index.html
├── README.md
└── screenshots/
    ├── additional-feature-copy-email.jpeg
    ├── desktop-dark-connect.jpeg
    ├── desktop-dark-overview.jpeg
    ├── desktop-light-connect.jpeg
    ├── desktop-light-overview.jpeg
    ├── mobile-responsive-connect.jpeg
    ├── mobile-responsive-overview.jpeg
    ├── testing-results-part-1.jpeg
    └── testing-results-part-2.jpeg
```

---

## Setup Instructions

No build tools, package managers, or external installations are required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rajnandiniipatil/AveFold-Profile.git
   cd AveFold-Profile
   ```

2. **Open the project:**
   - **Direct File Open:** Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari).
   - **Local Server (Recommended):** Serve the directory locally to test standard HTTP origin behavior:
     ```bash
     python -m http.server 8000
     ```
     Then navigate to `http://localhost:8000`.

---

## Testing Details

Manual browser verification (desktop & Chrome DevTools `400×554` responsive mode) and Codex-assisted checks validated all 14 functional and UI test cases:

| Test Case | Outcome | Details |
| :--- | :---: | :--- |
| Profile card rendering | PASS | Card, cover gradient, typography, and layout render cleanly |
| Name, role, and location display | PASS | Displays `Rajnandini Patil`, `Aspiring Software Engineer`, and `Kolhapur, Maharashtra, India` |
| RP circular avatar | PASS | Gradient circular avatar with centered `RP` initials renders without external images |
| Exactly three skill badges | PASS | Displays `Java`, `Spring Boot`, and `React` |
| Light / Dark mode toggle | PASS | Toggles theme tokens, icon (`moon`/`sun`), and button ARIA state |
| Theme persistence after refresh | PASS | Restores selected theme via `localStorage` (`profile-theme`) before paint |
| Copy Email functionality | PASS | Copies email via Clipboard API or fallback on local file origin |
| Success notification | PASS | Shows `"Email copied to clipboard."` and clears automatically after 5 seconds |
| Email link | PASS | Verified `mailto:rajnandinipatil928@gmail.com` link |
| GitHub link | PASS | Verified `https://github.com/rajnandiniipatil` (`target="_blank"`, `rel="noopener noreferrer"`) |
| LinkedIn link | PASS | Verified `https://www.linkedin.com/in/rajnandini-patil-/` (`target="_blank"`, `rel="noopener noreferrer"`) |
| Desktop responsiveness | PASS | Centered `840px` max-width container scales cleanly across desktop viewports |
| Mobile responsiveness | PASS | Verified at `400×554` in Chrome DevTools with zero horizontal overflow |
| JavaScript functionality | PASS | Event listeners, theme state, and clipboard notifications execute without errors |

---

## OpenAI Codex Acknowledgement

This project was developed and verified with assistance from **OpenAI Codex**, which helped generate the responsive single-file `index.html` architecture, accessible theme toggle with `localStorage` persistence, clipboard fallback logic, and final verification checklist. All UI states, responsive breakpoints, and interactive behaviors were manually inspected and confirmed in Google Chrome.

---

## Author

**Rajnandini Patil**
- GitHub: [@rajnandiniipatil](https://github.com/rajnandiniipatil)
- LinkedIn: [rajnandini-patil-](https://www.linkedin.com/in/rajnandini-patil-/)
- Email: [rajnandinipatil928@gmail.com](mailto:rajnandinipatil928@gmail.com)
