# Millenium Computers website

A one-page static site for GitHub Pages. You don't need a build step or a framework.

## Files

| File | What it does |
|---|---|
| `index.html` | The landing page. CSS and JS are inside the file |
| `robots.txt`, `sitemap.xml` | Help Google and Bing find the page |
| `llms.txt` | Plain-text summary of the shop that AI assistants can read |
| `favicon.svg` | Browser tab icon |
| `404.html` | Page shown for broken links |

## 1. Details to confirm

Phone numbers, email, address, GSTIN and the IndiaMART link are filled in from the visiting card, Google Business Profile and IndiaMART. Three things are assumptions:

| Assumed | Where to change it (VS Code: Ctrl+Shift+H, replace across all files) |
|---|---|
| WhatsApp is on **9940148030** | Replace `wa.me/919940148030` with the right number |
| Hours are **Mon–Sat, 10:00 AM – 8:00 PM** | Replace `Mon–Sat, 10:00 AM – 8:00 PM` and `Mo-Sa 10:00-20:00` |
| Domain is **milleniumcomputers.in** | Replace `milleniumcomputers.in` in all files, including `CNAME` |

**Spelling:** GST, IndiaMART, the visiting card and the Gmail all say "Millenium" (one n). Google Business Profile says "Millennium". The site lists both spellings in its structured data so search engines connect them. Changing the Business Profile name to "Millenium Computers" is the cleaner long-term fix (a name edit may send the profile for review).

**Live now at:** https://simplycomplicated.github.io/millenium-computers-website/ (repo `SimplyComplicated/millenium-computers-website`, Pages deploys from `main` / root).

**The `CNAME` file is deliberately missing.** Add it back (one line: `milleniumcomputers.in`) only after the domain is bought and the DNS records below are in place. With it present and no working domain, GitHub sends visitors to a domain that doesn't resolve.

## 2. Put it on GitHub (already done)

1. Sign in at github.com and click **New repository**. Name it something like `millenium-website`, set it to **Public** and create it.
2. Click **uploading an existing file**, drag in every file from this folder, then click **Commit changes**.
3. Go to **Settings, Pages**. Under **Build and deployment, Source**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.
   - The video uses **GitHub Actions, Static HTML** instead. That works too. With Actions, GitHub ignores the `CNAME` file, so you must type the domain in step 5 (you do that anyway).
4. Wait about a minute. The site goes live at `https://<your-username>.github.io/millenium-website/`.

## 3. Point your domain at GitHub (in your registrar's DNS settings)

| Type | Host / Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<your-username>.github.io` |

Optional IPv6 (AAAA, host `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

- Delete any existing A records or "parking" records on `@` first, or they'll conflict.
- The video points `www` at the domain itself. GitHub's docs say to point it at `<your-username>.github.io`, as in the table above.

## 4. Verify the domain (recommended, stops domain takeover)

On GitHub, go to your **profile Settings** (not the repo's), then **Pages, Add a domain**. GitHub gives you a TXT record. Add it at your registrar and click Verify.

## 5. Connect the domain

1. In the repo, go to **Settings, Pages, Custom domain**, enter `milleniumcomputers.in` and save.
2. Wait for "DNS check successful". DNS can take from 30 minutes to a few hours. You can watch it at dnschecker.org.
3. Tick **Enforce HTTPS**. The tick box can take up to an hour to become clickable while GitHub issues the certificate.

## 6. After launch

- Submit `https://milleniumcomputers.in/sitemap.xml` in Google Search Console and Bing Webmaster Tools. Bing matters for ChatGPT visibility.
- Put the website URL on your Google Business Profile, IndiaMART, WhatsApp Business profile and Justdial.
- Test the stock enquiry form on your phone and check it opens WhatsApp with the message filled in.

## Updating the site

Edit the file on GitHub (pencil icon) or upload a new version. The live site updates within about a minute.
