# Nagrik Saathi · नागरिक साथी

A simple Hindi and English helper for citizens anywhere in India: find the right place to complain, write the complaint or RTI, and keep track of the deadlines.

**हिंदी:** सही पोर्टल चुनें, शिकायत या RTI लिखें, और समय-सीमा पर नज़र रखें — एक जगह।

## What it does

- **Complaint** — pick your state and the problem (road, electricity, water, cyber fraud, bank, police and more). It shows the official portals and helplines in the order to use them, and writes a formal complaint letter in Hindi or English.
- **Representatives** — step-by-step lookup for your MLA, MP, DM, SDM, BDO and sarpanch through official sites, plus a letter to them with your complaint number.
- **RTI** — ready question templates, a portal-safe text for rtionline.gov.in and state portals, and a PDF to print, sign and send by post.
- **Tracker** — every complaint and RTI with its due date, RTI first and second appeal dates, and a CSV export.
- **Helplines** — national helplines and state grievance portals for all 36 states and union territories, searchable.
- Light and dark mode (follows the phone, or set it with the button), works on phones and laptops.

## Deploy

The app is `index.html` plus the PDF library in `vendor/`. No build step and no server. Full steps, custom domain and a checklist are in [DEPLOY.md](DEPLOY.md).

**GitHub Pages**
1. Open the repository → **Settings** → **Pages**.
2. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/nagrik-saathi/`.

**Netlify** — *Add new site → Import an existing project*, choose this repository, leave the build command empty and the publish directory as `/`.

**Vercel** — *Add New → Project*, import this repository, framework preset **Other**, no build command.

To try it locally, open `index.html` in any browser.

## Privacy

- Everything you type stays in your own browser (`localStorage`). Nothing is sent to any server, and there is no tracking or analytics.
- Clearing the browser's site data removes your saved entries. Use **CSV** in the Tracker to keep a copy.
- No external services or CDNs: the PDF library (jsPDF 2.5.1) ships in `vendor/`, so the site works offline once loaded.

## Keeping the data current

Portal links, helpline numbers and timelines were checked in **December 2026**. Government sites change, so check the official site before relying on a number or a deadline. The data lives in `index.html`:

| What | Search for |
|---|---|
| State grievance portals | `const SG=` |
| Portal names, links and response times | `const CP=` |
| Helplines | `const HL=` |
| State RTI portals | `const RTIP=` |
| Complaint steps per problem | `const ST=` |
| Problem categories | `const CATS=` |

## Disclaimer

Nagrik Saathi is an independent helper. It is not a government app and has no link to any government department. It only points to official portals; complaints and RTIs are filed by you on those sites or by post. In an emergency, call **112**.
