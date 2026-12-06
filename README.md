# quieterops.com — basic static site (GitHub Pages)

Plain HTML and CSS, no build step, no cookies, no analytics. Copy matches the approved Home and Services design.

```
index.html        Home
services.html     Services and starting prices
privacy.html      Privacy page (matches this setup: GitHub Pages + Google Workspace email)
404.html          Not-found page
assets/           styles.css, favicon.svg, self-hosted fonts (Inter, Space Grotesk; SIL OFL)
CNAME             tells GitHub Pages the site lives at quieterops.com
robots.txt, sitemap.xml
```

Every "Book a call" button opens an email to hello@quieterops.com with a subject line filled in. When a booking link exists, search for `mailto:hello@quieterops.com?subject=` and swap in the link.

## 1. Put it on GitHub (about 5 minutes)

1. On github.com, create a new **public** repository (Pages on a free account needs public), e.g. `quieterops-site`. Don't add a README.
2. Unzip this folder. In the empty repo, click **uploading an existing file**, then drag in **the contents** of the folder (index.html, services.html, assets folder, CNAME, etc.), not the folder itself. Commit to `main`.
3. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. The Custom domain box should already show `quieterops.com` (from the CNAME file). If not, type it and save.

## 2. Point the domain at GitHub (Squarespace → Domains → quieterops.com → DNS)

**Leave every Google Workspace record alone** (MX, the SPF TXT, DKIM `google._domainkey`). Deleting them breaks hello@.

Remove the *Squarespace Defaults* web records (the apex A records and the `www` CNAME to `ext-sq.squarespace.com`), then add:

| Host | Type | Data |
|---|---|---|
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| @ | AAAA | 2606:50c0:8000::153 |
| @ | AAAA | 2606:50c0:8001::153 |
| @ | AAAA | 2606:50c0:8002::153 |
| @ | AAAA | 2606:50c0:8003::153 |
| www | CNAME | `<your-github-username>.github.io` |

DNS usually takes minutes to an hour. Back in **Settings → Pages**, wait for the DNS check to pass, then tick **Enforce HTTPS** (the certificate can take up to a day to appear).

Recommended: verify the domain under your GitHub **account** Settings → Pages → *Add a domain*. It gives you one TXT record to add at Squarespace and stops anyone else from claiming quieterops.com on GitHub.

## 3. Check before applying for AWS credits

- https://quieterops.com and https://www.quieterops.com both load, with the padlock.
- An email to hello@quieterops.com arrives.
- The LinkedIn page links back to https://quieterops.com (set it in the company page's Website field).
- Apply with the hello@quieterops.com address, so the email domain matches the site.

## Later

This is the interim site. The AWS version (S3 + CloudFront, chat and phone agent, booking) replaces it: when that goes live, change the DNS records above to the CloudFront ones and archive this repo.
