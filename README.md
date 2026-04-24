# Nishant Garg — AR/VR Developer Portfolio

A fully responsive personal portfolio website for **Nishant Garg**, built with plain HTML, CSS, and JavaScript. The site showcases his profile, resume, projects, and contact details, with a focus on Augmented Reality (AR) and Virtual Reality (VR) development.

Built on top of the open-source [vCard Personal Portfolio](https://github.com/codewithsadee/vcard-personal-portfolio) template by [codewithsadee](https://github.com/codewithsadee) and customised with Nishant's resume content.

## Preview

![Portfolio preview](./website-demo-image/portfolio-preview.png)

---

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — custom properties, flexbox, grid, responsive breakpoints
- **Vanilla JavaScript** — sidebar toggle, page navigation, portfolio filter, form validation
- **Ionicons** — iconography (loaded via CDN)
- **Google Fonts** — Poppins typeface

No build step, no framework, no bundler. Just three static files.

---

## Project Structure

```
vcard-personal-portfolio/
├── index.html               # single-page app with all sections
├── assets/
│   ├── css/style.css        # full stylesheet
│   ├── js/script.js         # navigation, filters, sidebar, form
│   └── images/              # avatars, project thumbnails, icons, logos
├── website-demo-image/      # demo screenshots
├── README.md
└── LICENSE
```

---

## Prerequisites

You'll need **one** of the following to view the site:

- Any modern web browser (Chrome, Firefox, Safari, Edge) — for opening `index.html` directly
- [Python 3](https://www.python.org/downloads/) **or** [Node.js](https://nodejs.org/) — for running a local dev server (recommended)
- [Git](https://git-scm.com/downloads) — to clone the repo

---

## Running Locally

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd vcard-personal-portfolio
```

### 2. Serve the site

Opening `index.html` directly in a browser works, but some browsers block features like `iframe` maps and module scripts under the `file://` protocol. Running a tiny local server avoids all of that.

**Option A — Python (no install on macOS/Linux):**

```bash
python3 -m http.server 8765
```

Then open <http://localhost:8765> in your browser.

**Option B — Node.js:**

```bash
npx serve .
```

npx will print the local URL (usually <http://localhost:3000>).

**Option C — VS Code Live Server extension:**

Install the "Live Server" extension, right-click `index.html`, and choose **Open with Live Server**.

### 3. Stop the server

Press `Ctrl+C` in the terminal running the server.

---

## Editing the Content

All content lives in a **single file**: `index.html`. Common edits:

| What you want to change | Where to look in `index.html` |
|---|---|
| Name, title, profile photo | `<aside class="sidebar">` block near the top |
| Email, phone, location, social links | `<ul class="contacts-list">` and `<ul class="social-list">` |
| About-me paragraphs | `<section class="about-text">` |
| "What I'm doing" service cards | `<section class="service">` |
| Education, Projects, Certifications | `<article class="resume">` — three `<section class="timeline">` blocks |
| Skill percentages | `<section class="skill">` — update both the `<data value="">` and inline `width:` style |
| Portfolio projects | `<ul class="project-list">` — each `<li class="project-item">` |
| Portfolio filter categories | `<ul class="filter-list">` and the `data-category` attribute on each project |
| Contact map location | `<iframe>` inside `<section class="mapbox">` — edit the `q=` query param |
| Contact form recipient | `<form action="mailto:...">` |

Styles live in `assets/css/style.css` — CSS custom properties at the top of the file control the colour palette (look for `:root { ... }`).

JavaScript behaviour lives in `assets/js/script.js` — navigation, portfolio filtering, and form validation are wired up via `data-*` attributes, so avoid removing those when editing HTML.

---

## Deployment Guide

Because this is a pure static site, you can host it for free on almost any platform. The three easiest options are below — pick whichever you're most comfortable with.

### Option 1 — GitHub Pages (recommended, free, no account beyond GitHub)

1. Push the project to a GitHub repo (public or private — Pages works on both for personal accounts).

   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, select `main` and the `/ (root)` folder. Click **Save**.
5. Wait ~1–2 minutes. GitHub will publish the site at:

   ```
   https://<your-username>.github.io/<repo-name>/
   ```

6. Every `git push` to `main` auto-redeploys.

**Custom domain (optional):** In **Settings → Pages**, add your domain under "Custom domain", then add a `CNAME` DNS record pointing to `<your-username>.github.io`.

---

### Option 2 — Netlify (drag-and-drop, zero config)

1. Go to <https://app.netlify.com/drop>.
2. Drag the entire `vcard-personal-portfolio` folder onto the page.
3. Netlify assigns a random URL like `https://amazing-curie-abc123.netlify.app` — click **Site settings → Change site name** to pick something like `nishant-garg-portfolio`.
4. To auto-deploy from Git instead: connect a GitHub repo via **Add new site → Import from Git**, pick the repo, leave build settings empty, and deploy.

---

### Option 3 — Vercel (best DX for future upgrades)

1. Install the CLI once: `npm i -g vercel`.
2. From inside the project folder, run:

   ```bash
   vercel
   ```

3. Follow the prompts. First run links the project; subsequent `vercel --prod` calls ship to production.
4. Or connect a GitHub repo at <https://vercel.com/new> for auto-deploys on every push.

---

### Other options

- **Cloudflare Pages** — free, unlimited bandwidth. Connect a GitHub repo at <https://pages.cloudflare.com>; no build command needed.
- **Firebase Hosting** — `npm i -g firebase-tools && firebase init hosting && firebase deploy`.
- **Surge.sh** — `npm i -g surge && surge` from the project folder.
- **Your own server (Nginx/Apache)** — copy the entire folder to the web root (e.g. `/var/www/html/`).

---

## Post-Deployment Checklist

After deploying, open the live URL and verify:

- [ ] All four nav sections (About, Resume, Portfolio, Contact) switch correctly
- [ ] Sidebar "Show Contacts" toggle works on mobile
- [ ] Email and phone links open the right apps (`mailto:`, `tel:`)
- [ ] LinkedIn icon opens Nishant's profile in a new tab
- [ ] Google Maps iframe loads (Ambala, Haryana)
- [ ] Portfolio "All / VR / AR" filters work
- [ ] Contact form validation enables the submit button only when all fields are filled
- [ ] Page is responsive — test in Chrome DevTools device mode or on a real phone

---

## Credits

- Base template — [vCard Personal Portfolio](https://github.com/codewithsadee/vcard-personal-portfolio) by [codewithsadee](https://github.com/codewithsadee)
- Content — Nishant Garg
- Icons — [Ionicons](https://ionic.io/ionicons)
- Font — [Poppins](https://fonts.google.com/specimen/Poppins) via Google Fonts

---

## License

MIT — see [LICENSE](./LICENSE).

---

## Contact

- **Email** — [nishantgarg206@gmail.com](mailto:nishantgarg206@gmail.com)
- **Phone** — +91 70820 84303
- **LinkedIn** — <https://www.linkedin.com/in/nishant-garg-2b5a76291>
- **Location** — Ambala, Haryana, India
