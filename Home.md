📖 Wiki for Sidharth's-Portfolio : https://sidharth-s-personal-portfolio.vercel.app/

## Home

Welcome to the **Sidharth's Portfolio** wiki!
This project is a personal portfolio website built with modern web technologies to showcase skills, projects, and professional experience as a software developer.

👉 Use the sidebar to explore setup guides, deployment instructions, customization tips, and contribution guidelines.

---

## 1. Overview

* **Project Name:** Sidharth's Portfolio
* **Purpose:** Showcase skills, projects, and experience
* **Tech Stack:** Vite, TypeScript, React, shadcn-ui, Tailwind CSS

---

## 2. Getting Started

### Prerequisites

* Node.js (>= 18 recommended)
* npm or yarn

### Installation

```bash
git clone https://github.com/[your-username]/[repository-name].git
cd [repository-name]
npm install
npm run dev
```

Visit `http://localhost:8080` in your browser.

---

## 3. Building & Deployment

### Production Build

```bash
npm run build
npm run preview
```

### GitHub Pages Deployment

* Automatic deployment via **GitHub Actions**
* Push to `main` → triggers CI/CD → builds & deploys to GitHub Pages
* Access at:

  ```
  https://[your-username].github.io/[repository-name]/
  ```

👉 For details: see [README\_CICD.md]([README_CICD.md](https://chatgpt.com/c/README_CICD.md)).

### Manual Deployment

```bash
npm run build
```

Then push the contents of the `dist/` folder to the `gh-pages` branch.

---

## 4. Customization

* **Content:** Edit files in `src/`
* **Images:** Replace placeholders in `assets/`
* **Contact Info:** Update in `Contact` section
* **Projects:** Add entries to the `Projects` section
* **Styling:** Adjust via `Tailwind CSS` configuration

---

## 5. Contributing

* Fork the repo
* Create a new branch for your changes
* Submit a pull request with details

Issues and feature requests are welcome in the **Issues** tab.

---

## 6. Roadmap (Optional)

Future enhancements might include:

* Blog section
* Dark/Light mode toggle
* Interactive project demos
* SEO optimization

---

## 7. License

This project is open source. You’re free to fork and adapt it for personal use.

---

⚡ This wiki ensures anyone—whether you or contributors—can easily understand, run, and extend the project.
