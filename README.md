# Sajid Hussain — Portfolio

Personal portfolio of Sajid Hussain, freelance web developer and QA tester based in Lahore, Pakistan.

## Live projects featured

- 4B Traders — ladies khussa wholesale e-commerce store
- SoftBazaar — PC and Android software directory
- MyPDF Tools — free browser-based PDF tools
- Nova AI — WhatsApp automation assistant

## Tech

- Static HTML, CSS and JavaScript (no build step)
- Hosted on Vercel
- CV served as a separate PDF asset (`assets/Sajid-Hussain-CV.pdf`)

## Structure

```
index.html                  Main portfolio page
404.html                    Not-found page
assets/Sajid-Hussain-CV.pdf Downloadable CV
assets/favicon.webp         Site favicon
robots.txt                  Crawler rules
sitemap.xml                 Sitemap (update domain before launch)
vercel.json                 Security headers
```

## Deploy

This is a static site. Import the repository into Vercel with no framework preset and no build command; the output is served as-is.

## Before domain launch

1. Replace `YOUR-DOMAIN.example` in `index.html` (canonical + Open Graph), `robots.txt` and `sitemap.xml` with the real domain, and uncomment the canonical/OG tags.
2. Add `assets/og-image.png` (1200×630) for social sharing.
3. Connect the domain in Vercel, then add the site to Google Search Console.

## Database note

The portfolio is static and needs no database today. If a contact form, admin panel or lead storage is added later, use Neon (free tier) — the existing Supabase free projects are already used by 4B Traders and SnipLink, and Supabase free tier allows two active projects. Environment variables go in Vercel project settings, never in this repo (see `.env.example`).

## Contact

- WhatsApp: 0332-6823688
- Email: sajidhussaingg25@gmail.com
- LinkedIn: https://www.linkedin.com/in/sajid-hussain-4a61b4249
- Fiverr: https://www.fiverr.com/sajidhussain520
