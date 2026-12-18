# Ashith S Kapali — Personal Portfolio Website

A modern, minimal, and responsive single-page personal portfolio built using **only HTML5 and CSS3** — no JavaScript, React, Bootstrap, Tailwind CSS, or external frameworks.

## Features

- Dark navy theme with subtle blue accents powered by CSS `:root` variables
- Sticky navigation bar with smooth scrolling (`Home`, `About`, `Skills`, `Projects`, `Contact`)
- Responsive Flexbox layouts for desktop, tablet, and mobile screens
- Inline SVG profile image placeholder (no broken images offline)
- Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Clean skill cards, project cards with technology tags, contact cards, and footer

## Files Included

```text
portfolio/
├── index.html   # Page structure and content
├── style.css    # Styling, CSS variables, Flexbox layout, responsiveness
└── README.md    # Project overview and setup instructions
```

## How to Customize

1. **Profile Photo**: Save your photo as `profile.jpg` in this folder and change the `<img>` `src` in `index.html` to `profile.jpg`.
2. **Project Links**: Replace the placeholder `https://github.com/your-username/...` URLs in the **Projects** section with your real GitHub repositories or live demos.
3. **Contact & Social Links**: Update `ashith.kapali@example.com`, your LinkedIn profile URL, and your GitHub profile URL in both the **Contact** section and **Footer**.
4. **Colors & Fonts**: Edit the CSS custom properties inside `:root` at the top of `style.css`.

## How to Run Locally

1. Open the project folder in **VS Code**.
2. Right-click `index.html` and choose **Open with Live Server** (if installed), **or** double-click `index.html` to open it directly in your browser.

## Upload to GitHub

```bash
git init
git add .
git commit -m "Initial commit: personal portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

After pushing, you can host it for free using **GitHub Pages** (`Settings` → `Pages` → Deploy from branch `main` / `/ (root)`).
