# Target Organizations — GSoC 2027

Shortlisted organizations matching my core stack (**HTML, CSS, JavaScript, Python**) with calm, beginner-friendly communities.

---

## 1. Uramaki LAB (`RUXAILAB`) — Primary Pick

- **What they build:** Remote User Experience & Accessibility Evaluation Lab (`RUXAILAB`) — open-source testing dashboards using AI, usability testing, WCAG accessibility checks, eye-tracking, and sentiment analysis.
- **Origin / Team:** Brazil / international university research team.
- **Tech Stack:** JavaScript, **Vue.js**, HTML, CSS, **Python**, **Firebase** (Firestore, Auth, Cloud Functions), MongoDB, Flutter.
- **Key Links:**
  - Main Repo: https://github.com/ruxailab/RUXAILAB
  - GSoC Hub (Ideas, AI Policy, Proposal Template): https://github.com/ruxailab/gsoc
  - Contact: Discord, GitHub Discussions, `ruxailab@gmail.com`
- **Local Setup (Windows):** Node.js (v24), npm, Git, Firebase Emulator Suite
  ```bash
  npm install
  # configure .env
  npx firebase-tools emulators:start
  npm run seed
  npm run serve
  ```
- **Contribution & AI Policy:**
  - No need to wait for issue assignment; pick a `good-first-issue` and open a PR directly.
  - **Do NOT use AI to generate your proposal** (strictly discouraged). AI-assisted coding is allowed, but you are responsible for every line of code and quality.

---

## 2. Learning Unlimited (`ESP-Website`) — Backup Pick

- **What they build:** `ESP-Website` — manages *Splash* and *Spark* weekend classes for high schoolers at universities like MIT, Stanford, and University of Chicago (student sign-ups, class proposals, scheduling, lottery system, financial aid).
- **Origin / Team:** USA non-profit (volunteer-maintained for ~20 years).
- **Tech Stack:** **Python (Django)**, HTML, CSS, JavaScript, SQL/Database, Pytest.
- **Key Links:**
  - Main Repo: https://github.com/learning-unlimited/ESP-Website
  - Getting Started Wiki: https://github.com/learning-unlimited/ESP-Website/wiki#i-want-to-get-involved
  - Website: https://www.learningu.org
- **Local Setup (Windows):** Docker Desktop
  ```bash
  git clone https://github.com/learning-unlimited/ESP-Website.git
  docker compose up --build
  # open http://localhost:8000
  ```
- **Contribution Style:**
  - Mature Django codebase with clear tasks in documentation, regression testing (`pytest`), bug fixes, and web UI.

---

## Quick Side-by-Side Comparison

| Feature | Uramaki LAB (`RUXAILAB`) | Learning Unlimited (`ESP-Website`) |
| :--- | :--- | :--- |
| **Role** | Primary | Backup |
| **GSoC History** | 2024–2026 | 2026 (first-time org) |
| **Core Stack** | Vue.js, JS, HTML, CSS, Python, Firebase | Python (Django), HTML, CSS, JS, Pytest |
| **Local Setup** | Node.js v24 + Firebase Emulator | Docker (`docker compose up --build`) |
| **Focus** | UX + AI + Accessibility dashboards | EdTech + Testing + Backend |

*(Backup/Wildcard notes: Sugar Labs, AboutCode, OWASP, SageMath)*
