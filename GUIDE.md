# Portfolio Website Documentation & Tech Stack Guide

## 🛠️ Technology Stack
This project uses a standard, industry-grade "Vanilla" stack, perfect for demonstrating core frontend skills.

1.  **HTML5**: The backbone of the application.
    *   **Usage**: Semantic structure (`<header>`, `<nav>`, `<section>`, `<footer>`), SEO friendliness, and accessibility.
2.  **CSS3 (Custom)**: The visual magic.
    *   **Usage**: Custom Variables (`:root`), Flexbox/Grid layouts, **Glassmorphism** (blur effects), Keyframe animations, and Dark Mode styling.
3.  **JavaScript (ES6+)**: The brains.
    *   **Usage**: DOM manipulation, ScrollSpy (active link highlighting), Sticky Navbar logic, Form validation simulation.
4.  **Bootstrap 5**: The framework.
    *   **Usage**: Responsive grid system (`row`, `col-md-6`), Components (Navbar, Buttons), and consistent spacing utilities (`py-5`, `mb-3`).
5.  **FontAwesome 6**: Icons.
    *   **Usage**: Social media icons, skill icons, and user interface elements.
6.  **Google Fonts**: Typography.
    *   **Usage**: 'Poppins' font for a modern, clean, and geometric aesthetic.

---

## 🎨 Design Philosophy: "Dark Glass"
We moved from a standard light theme to a **Premium Dark Theme** to stand out.

*   **Dark Mode**: Uses deep slate blues (`#0f172a`) instead of pure black for a softer, richer look. Dark backgrounds reduce eye strain and make colors pop.
*   **Glassmorphism**: The cards and navbar have a translucent background with `backdrop-filter: blur(12px)`. This creates a sense of depth and hierarchy, making the content feel like it's floating above the background.
*   **Neon Accents**: We used "Electric Cyan" (`#38bdf8`) to guide the user's eye to important elements like buttons and active links.

---

## 📂 Project Structure Explained

### 1. `index.html` (The Structure)
*   **Single Page Application (SPA)**: All content lives in one file. Navigation is done via "Anchor Links" (`#about`, `#contact`) that scroll smoothly to the specific section ID.
*   **Hero Section**: Features a CSS radial gradient background and floating animations.
*   **Skills Section**: Uses a 4-column grid that stacks on mobile.
*   **Contact Form**: Uses standard HTML input types (`email`, `text`) for basic browser-level validation.

### 2. `css/style.css` (The Look)
*   **Variables**: We defined colors in `:root` so changing the theme later is easy (just change the hex codes in one place).
*   **Keyframes**: The `float` and `move` animations are defined here to add subtle motion to the background and progress bars.
*   **Media Queries**: Specific rules ensure the layout breaks down gracefully for tablets and mobile phones.

### 3. `js/script.js` (The Interactivity)
*   **Event Listeners**: We listen for the `scroll` event to change the navbar transparency.
*   **Intersection Observer / Scroll Calculation**: The script calculates where the user is on the page and adds the `.active` class to the corresponding navbar link.

---

## 🚀 How to Explain This in an Interview
**Q: Why didn't you use React?**
**A:** "I wanted to demonstrate my strong mastery of the fundamentals first. Building a responsive SPA with vanilla JS validates that I understand the DOM, event propagation, and CSS layout models before abstracting them away with a framework."

**Q: How is the site responsive?**
**A:** "I utilized Bootstrap's grid system for the heavy lifting and wrote custom media queries for fine-tuning text sizes and padding on mobile devices."

**Q: What is Glassmorphism?**
**A:** "It's a design trend that simulates frosted glass. I achieved it using `backdrop-filter: blur()`, semi-transparent backgrounds, and white borders to simulate light reflection."
