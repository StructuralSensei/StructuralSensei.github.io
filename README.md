# Structural Sensei | Engineering & Automation Hub

[Visit the site](https://www.structuralsensei.cc/)

## About

This repository hosts the official landing page for Structural Sensei.

I am a technical manager with 13+ years of experience and a background in civil engineering. This site connects academic engineering knowledge with practical automation, and it links to my consulting services, the Sensei Takeoff Chrome Extension, and my privacy policy.

## Features

- **Responsive design:** Mobile-first layout built with Tailwind CSS.
- **Python preview:** A short class-based snippet showing the style of automation I build.
- **Static and fast:** Plain HTML with no backend, served by GitHub Pages.
- **Search ready:** Canonical URL, Open Graph tags, JSON-LD structured data, `robots.txt` and `sitemap.xml`.
- **Security headers:** A Content-Security-Policy, strict referrer policy and `noopener` on external links.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Landing page with services and contact details |
| `privacy.html` | Privacy Policy for the website and Sensei Takeoff |
| `robots.txt` | Crawler rules and sitemap location |
| `sitemap.xml` | List of public URLs for search engines |
| `CNAME` | Custom domain (`www.structuralsensei.cc`) for GitHub Pages |

## Services

- Custom Python automation scripts
- Data architecture and SQL design
- Workflow streamlining (LIMS, ERP, CRM)

## Sensei Takeoff

Sensei Takeoff is a Chrome extension for linear, area and count quantity takeoffs with local Excel BOQ export. It stores measurements on the user's device and does not track personal data. See the [Privacy Policy](https://www.structuralsensei.cc/privacy.html) for details.

## Tech stack

- **Frontend:** HTML5, Tailwind CSS (CDN), Inter and Fira Code fonts
- **Scripts:** Python for automation examples
- **Hosting:** GitHub Pages with Cloudflare DNS

## Deployment

1. Push `index.html`, `privacy.html`, `robots.txt`, `sitemap.xml` and `CNAME` to the repository root.
2. In **Settings → Pages**, set the source to the `main` branch and enter `www.structuralsensei.cc` as the custom domain.
3. In Cloudflare DNS, add a CNAME record for `www` pointing to `YOUR_GITHUB_USERNAME.github.io`.
4. Once the certificate is issued, enable **Enforce HTTPS** on GitHub Pages.

## Contact & hire

I am available for remote work on:

- Custom Python automation scripts
- Data architecture and SQL design
- Workflow streamlining (LIMS, ERP, CRM)

- **Upwork:** [View my profile](https://www.upwork.com/freelancers/~018dd551fe9dd4aa2a)
- **Email:** wico.pydev@gmail.com

---

*Mastering the art of design, one system at a time.*
