# Deployment Guide · डिप्लॉय गाइड

Nagrik Saathi ek **static website** hai: koi server, database, build ya API key nahi chahiye. Poori site in files se chalti hai:

```
index.html              ← main file (poori app yahin hai)
vendor/jspdf.umd.min.js ← PDF banane ki library (local copy, internet nahi chahiye)
README.md, DEPLOY.md    ← docs (site ke liye zaroori nahi)
.nojekyll               ← GitHub Pages ke liye
```

Koi bhi Claude / AI / third-party service par dependency nahi hai. Sab kuch user ke browser me chalta hai; data sirf uske apne browser (`localStorage`) me rehta hai.

## Option 1 — GitHub Pages (free, recommended)

1. github.com/new par jaakar repo banayein: name `nagrik-saathi`, **Public**, README/.gitignore/license **untick** rakhein.
2. Repo page par **uploading an existing file** par click karein, ye saari files (aur `vendor` folder) drag karein, **Commit changes**.
   *(Git se push karna ho to:)*
   ```bash
   git remote add origin https://github.com/<username>/nagrik-saathi.git
   git push -u origin main
   ```
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)` → **Save**.
4. 1–2 minute baad site live: `https://<username>.github.io/nagrik-saathi/`

## Option 2 — Netlify (sabse tez)

1. app.netlify.com/drop kholein.
2. Poora folder (`index.html` + `vendor/`) drag-and-drop karein. Link turant mil jaata hai.
3. Ya GitHub repo se: *Add new site → Import an existing project* → repo chunein → build command khali, publish directory `.` → Deploy.

## Option 3 — Vercel

1. vercel.com → **Add New → Project** → GitHub repo import karein.
2. Framework Preset: **Other**. Build Command aur Output Directory khali chhodein → **Deploy**.

## Apna domain lagana (optional)

- **GitHub Pages:** Settings → Pages → *Custom domain* me domain likhein, aur domain provider par DNS record banayein: subdomain ke liye `CNAME → <username>.github.io`; root domain ke liye GitHub ke 4 `A` records (docs.github.com/pages me "custom domain" dekhein). Phir **Enforce HTTPS** tick karein.
- **Netlify / Vercel:** *Domain settings → Add domain*, wo jo DNS record bataye wahi domain provider par daalein.

## Update karna

`index.html` edit karke commit/push karein (ya Netlify par dobara drag-drop). Site apne aap update ho jaati hai.
Data (portal links, helpline, timelines) `index.html` ke andar hai; README me bataya hai kaunsa naam search karna hai.

## Local me chalana

`index.html` ko browser me double-click se khol sakte hain. PDF/CSV download bhi chalte hain. Behtar testing ke liye:
```bash
python3 -m http.server 8000   # phir http://localhost:8000
```

## Deploy ke baad check karein

- [ ] Site khulti hai aur हिंदी / English badalti hai
- [ ] Light / dark button kaam karta hai
- [ ] Complaint ya RTI ka **PDF** download hota hai
- [ ] Tracker me entry add karke page reload karne par bhi bani rehti hai
- [ ] Phone par bhi kholkar dekhein

## Dhyan rakhein

- Portal links aur helpline numbers December 2026 me jaanche gaye the; sarkari sites badalti rehti hain, kabhi-kabhi verify karein.
- Ye ek independent helper hai, sarkari app nahi.
