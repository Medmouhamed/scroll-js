# ✨ Cinematic Parallax Scrolling Landing Page

An immersive, multi-layered landing page that utilizes advanced CSS and JavaScript to create a dynamic "Parallax Scrolling" effect. As the user scrolls, different elements move at varying speeds, creating a 3-depth cinematic experience.

## 🚀 Key Features
* **Dynamic Parallax Engine**: Custom JavaScript logic that translates scroll depth (`scrollY`) into multi-directional movement for stars, moon, mountains, and more.
* **Interactive Typography**: The main title ("Med") features dynamic font-sizing and positioning that reacts to the user's scroll position.
* **Smart Navigation**: A fixed, glassmorphism-style header that remains accessible while blending perfectly with the dark theme.
* **Smooth Environment Transitions**: Real-time CSS background updates (linear-gradient shifts) based on scroll milestones to simulate lighting changes.

## 🎨 Design Aesthetic
* **Midnight Theme**: A carefully selected color palette transitioning from deep purple to night blue.
* **Layered Assets**: Utilizes multiple transparent images to simulate distance and perspective.
* **Modern UI Elements**: Clean, minimalist navigation with smooth hover states and active indicators.

## 🛠️ Technologies Used
* **HTML5**: For semantic layout and image layering.
* **CSS3**: 
    * Advanced Positioning (`absolute`, `fixed`).
    * Transitions and Linear Gradients.
    * Overflow management for a seamless scroll experience.
* **JavaScript (Vanilla)**: 
    * **Scroll Event Handling**: Real-time tracking of `window.scrollY`.
    * **DOM Manipulation**: Directly injecting styles into the CSS to synchronize animations with user input.

## 📂 File Structure
* `js.html`: The core structure and image containers.
* `js.css`: Environment styling and initial layout.
* `js.js`: The "Engine" that controls the parallax movement and background shifts.

## 📥 Installation
1. Clone the repository.
2. Ensure you have the corresponding image assets in an `img/` folder.
3. Open `js.html` to experience the animation.
