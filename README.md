# 🧠 ELI5 Explainer

> **VishwaNova 2026 · National Level Weboreel AI Hackathon**

A playful, interactive weboreel designed to strip the jargon away from the internet's most complicated topics. Ask it anything, and it will explain it to you like you're 5 years old. Still feeling smart? Flip the card to PhD mode.

## ✨ Features

- 🎒 **Interactive Hero Scene**: Features a purely CSS-drawn cartoon character who physically reacts (from confused to happy) when the CSS wipe-transition "erases" the frightening math off the blackboard! 
- 🧮 **CSS Blob Animation**: Continuous floating pastel blobs (`filter: blur(40px)`) create a calm, childlike atmosphere in the background using infinite keyframe animations.
- 🗂️ **Database / Procedural Backups**: Pre-populated with ELI5s for topics like Quantum Physics, Blockchain, Black Holes, and Inflation. Any unknown topic generates a procedural fallback template.
- 🔄 **3D Card Flip**: The core interaction is a dual-sided card. The front is a bright, friendly ELI5 explanation. Hitting "Try PhD Mode" executes a 3D `rotateY(180deg)` translation revealing a dark-mode, hacker-aesthetic terminal interface with complex jargon.
- 🎵 **Procedural Audio**: Xylophone stings and friendly "pop" sounds generated purely via the Web Audio API without needing external assets.
- 👥 **Community Grid**: A mockup of recent explanations that updates dynamically whenever you test an unknown topic.

## 🛠️ Tech Stack

- **HTML5** — Multi-page SPA, semantic structure.
- **Vanilla CSS3** — Pseudo-element drawing, infinite CSS animations, `preserve-3d`, backface visibility trickery.
- **Vanilla JavaScript** — Topic routing, dictionary lookup, DOM injection, Web Audio API synthesis.

## 📸 Try It Out

Simply double-click the `index.html` file to open it in any modern browser. No servers, build steps, or dependencies required.

---

*Built with ❤️ for VishwaNova 2026*
