# Freshify | Smoothie Bowl Landing Page 🍓🫐

A sleek, high-performance, single-page landing page for a fictional smoothie bowl brand called **Freshify**. Built entirely with vanilla web technologies, this project showcases advanced CSS animations, state-driven UI transitions, and precise DOM manipulation without relying on any external libraries or frameworks.

## 🚀 Features

* **Custom Animation System:** Complex slide transitions powered entirely by CSS class-swapping and matrix transformations (no standard keyframes).
* **State-Driven Rendering:** JavaScript handles slide states (`active`, `enter-right`, `exit-left`, etc.) combined with `requestAnimationFrame` for buttery-smooth 60fps animations.
* **Scroll Spy Navigation:** Dynamic fixed navigation that updates the active pill based on the user's scroll position using `IntersectionObserver` and offset logic.
* **Scroll-Reveal Effects:** Elements gracefully fade and slide into view as they enter the viewport.
* **Zero Dependencies:** 100% Vanilla HTML, CSS, and JavaScript. No React, Vue, Tailwind, or external build tools were used.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure and accessibility.
* **CSS3:** Advanced selectors, grid/flexbox layouts, CSS variables, backdrop-filters, and complex cubic-bezier transition timings.
* **JavaScript (ES6+):** DOM manipulation, event handling, and animation choreography.

## 📂 Project Structure

```text
📦 freshify-smoothie-bowl
 ┣ 📂 Images/                # High-resolution product & ingredient assets
 ┣ 📜 index.html             # The main single-file application (includes inline CSS & JS)
 ┗ 📜 README.md              # Project documentation
