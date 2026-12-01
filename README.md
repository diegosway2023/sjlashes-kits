# SJ LASHES - cluster lash kit site

Static site generated from the 119 Alibaba product detail pages.
128 HTML pages, 181 WebP images (33 MB), no build step, no JavaScript framework.

## Structure
- index.html                 homepage
- products/index.html        all 119 kits
- products/<slug>.html       one page per kit
- collections/*.html         DIY / self-adhesive / pre-glued / colored
- oem-private-label.html     OEM landing page
- contact.html               404.html
- sitemap.xml  robots.txt

## Publish on GitHub Pages (5 minutes)
1. Create an empty repo on github.com, e.g. `sjlashes-kits` (public).
2. In this folder:
   git remote add origin https://github.com/<your-account>/sjlashes-kits.git
   git branch -M main
   git push -u origin main
3. Repo -> Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save.
4. Wait ~1 minute: https://<your-account>.github.io/sjlashes-kits/

## Bind a custom domain
Recommended: a SUBDOMAIN so the existing sjlashes.com site and the QQ enterprise
mail (MX) keep working untouched.

- Add DNS record at xincache (your current DNS host):
  Type CNAME | Host kits | Value <your-account>.github.io
- Repo -> Settings -> Pages -> Custom domain: kits.sjlashes.com -> Save
- Tick "Enforce HTTPS" after the certificate is issued (usually < 1 hour).

Do NOT point the root domain (A records) at GitHub Pages unless you intend to
replace the current website at 173.231.47.154.

Alternative without GitHub: Cloudflare Pages, free, faster in most countries,
same repo, same custom domain flow.

## Rebuild after editing product pages
python build_site.py
