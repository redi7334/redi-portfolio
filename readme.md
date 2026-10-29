# Redi Mema — Portfolio

Live site: https://buildwithredi.netlify.app

Personal portfolio of Redi Mema, web developer (Python, Django, JavaScript).

## Featured work
- **Covim Orders** — ordering & customer-retention system for a coffee distributor (Django, GitHub Actions)
- **People Counter** — counting unique people in video with YOLOv8 + ByteTrack (bachelor thesis)
- **Expense Tracker API** — Django REST Framework API with analytics endpoints (Docker, PostgreSQL)

## How it's built
- Plain HTML, CSS and JavaScript, no framework or build step
- Self-hosted type: **Gloock** (display), **Schibsted Grotesk** (text), **Martian Mono** (labels), all under the SIL Open Font License
- Light and dark themes (follows the system, with a manual toggle)
- Contact form handled by **Netlify Forms**
- Accessible: semantic markup, skip link, visible focus, reduced-motion support

## Structure
```
index.html      Main page
thanks.html     Fallback confirmation page for the contact form
css/style.css   All styles (design tokens at the top)
js/main.js      Theme toggle, scroll reveal, active nav, form submit
fonts/          Self-hosted woff2 fonts
img/            Project screenshots and social preview image
netlify.toml    Security and caching headers
```

## Local setup
1. Clone the repo
2. Serve the folder, e.g. `python3 -m http.server`, and open http://localhost:8000
