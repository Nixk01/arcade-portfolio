# 🍄 Retro Arcade DevOps Portfolio

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Tech Stack](https://img.shields.io/badge/tech-HTML5%20|%20TailwindCSS%20|%20JS-blue)
![Role](https://img.shields.io/badge/Role-Associate%20DevOps%20Engineer-orange)
![Hosted on](https://img.shields.io/badge/Hosted%20on-Vercel-black?logo=vercel)

Welcome to the source code of my gamified, 8-bit arcade-style interactive portfolio!

This project transforms a standard DevOps/Cloud Engineering resume into a playable "World 1-1" retro experience. Instead of just reading bullet points, visitors can smash mystery blocks, collect power-ups, and warp through my professional timeline.

### 🌐 [**Play the Live Demo Here**](#) *(Replace with your Vercel deployment link)*

## 🎮 Features

* **Zero-Dependency Architecture:** The entire website—including styling, logic, and SVG graphics—is contained within a single `index.html` file.
* **Native 8-Bit Synthesizer:** All sound effects (coin collects, jumps, power-ups) are procedurally generated using the native JavaScript `Web Audio API`. No external `.mp3` or `.wav` files to load or break!
* **Interactive Mechanics:** * Smash golden `?` blocks to reveal technical skills (AWS, Docker, Kubernetes, etc.).
  * Explore "Stages Cleared" logs disguised as retro console interfaces.
* **Dynamic Companions:** Mario and Luigi sprites dynamically track your scroll position and run alongside you as you navigate the page.
* **Mobile Responsive:** Fully playable and readable on smartphones, tablets, and desktops thanks to Tailwind CSS utility classes.
* **CRT Scanline Aesthetics:** Custom CSS overlays simulate the look of an old-school CRT television screen.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure and custom inline SVGs.
* **Tailwind CSS:** Handled via CDN for rapid, responsive utility-class styling without needing a build step.
* **Vanilla JavaScript (ES6+):** Manages scroll events, click listeners, modal popups, and dynamic DOM manipulation.
* **Web Audio API:** For zero-latency retro sound synthesis.
* **FontAwesome:** For crisp, scalable official brand icons (AWS, Docker, Jenkins, etc.).
* **Google Fonts:** Utilizing `Press Start 2P` for the 8-bit text and `Plus Jakarta Sans` for readable body copy.

## 🚀 How to Deploy (Vercel)

Because this project is entirely self-contained in one file, deploying it on Vercel is incredibly fast and requires zero configuration.

### Method 1: Using the Vercel Dashboard (Recommended)

1. Push this code to a repository on your GitHub account.
2. Log in to [Vercel](https://vercel.com/) and go to your dashboard.
3. Click **Add New...** and select **Project**.
4. Import the GitHub repository you just created.
5. Vercel will automatically detect that it's a static site. Leave the *Framework Preset* as **Other**.
6. Click **Deploy**. Your arcade portfolio will be live globally in seconds!

### Method 2: Using the Vercel CLI

If you prefer the command line:

1. Install the Vercel CLI: `npm i -g vercel`
2. Open your terminal in the directory containing `index.html`.
3. Run the command: `vercel`
4. Follow the quick prompts to link to your Vercel account and deploy it instantly.

## 👨‍💻 About the Author

**Nikunj Arvind Jadhav** *Associate DevOps Engineer*

I craft reliable, automated AWS infrastructure and continuous delivery architectures. I design cloud castles (VPCs/IAM), deploy self-healing container landscapes (Kubernetes), and optimize automated delivery channels (Jenkins/GitHub Actions).

* 📧 Email: nikunjjadhav786@gmail.com
* 💼 LinkedIn: [linkedin.com/in/nikunj-jadhav-001](https://www.linkedin.com/in/nikunj-jadhav-001)
* 🔗 Links: [linktr.ee/Nixk07](https://linktr.ee/Nixk07)

---
*AWS World Platforms © 2026. Designed with ❤️*
