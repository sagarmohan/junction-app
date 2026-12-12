# Junction website

The public website for Junction, the free Mac app for the Creality Ender 3 V2 3D Printer.
Plain HTML and CSS: no build step, no scripts, no web fonts, no cookies, no tracking.
The app's code lives in a separate private repository.

| Page | File | Used for |
|---|---|---|
| Home | `index.html` | What Junction does |
| Tour | `tour.html` | The tour video |
| Support | `support.html` | App Store Support URL |
| Privacy | `privacy.html` | App Store Privacy Policy URL |
| Terms | `terms.html` | Licence and disclaimers |
| Not found | `404.html` | Shown by GitHub Pages for missing pages |

Shared styles are in `assets/site.css`. Each page repeats the same header and footer, so
change a link in every page when you change it in one.

## Publishing on GitHub Pages

1. The repository must be **public** (Pages on a private repo needs a paid plan).
2. In the repository, open **Settings › Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick
   **main** and **/ (root)**, then **Save**.
4. After a minute the site is live at `https://sagarmohan.github.io/junction-app/`.

`.nojekyll` tells GitHub to serve the files as they are.

## Adding the tour video

Open `tour.html` and find the comment marked `TOUR VIDEO`. Replace the placeholder block
under it with the player for wherever the video is hosted. The comment has ready-made
snippets for YouTube (privacy-enhanced, no cookies until play), Vimeo and a plain .mp4.

## When the app is on the App Store

In `index.html`, replace the "Coming soon to the Mac App Store" button with a link to the
store page, for example:

```html
<a class="btn btn-primary" href="https://apps.apple.com/app/idXXXXXXXXXX">Download on the Mac App Store</a>
```

## Using a custom domain (for example junctionprint.com)

1. Buy the domain from any registrar.
2. At the registrar, add DNS records:
   - For the bare domain (`junctionprint.com`), four **A** records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
     (and, optionally, four **AAAA** records: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
     `2606:50c0:8002::153`, `2606:50c0:8003::153`).
   - For `www`, a **CNAME** record pointing to `sagarmohan.github.io`.
3. Optional but recommended: verify the domain in your GitHub account
   (**Settings › Pages › Add a domain**) so no one else can claim it on GitHub Pages.
4. In this repository, open **Settings › Pages › Custom domain**, type
   `junctionprint.com` and **Save**. GitHub adds a `CNAME` file to the repository.
5. When the DNS check passes (minutes to a day), tick **Enforce HTTPS**.
6. Update the Support and Privacy Policy URLs in App Store Connect to the new address.
   Keep the old `github.io` address working until the new one is live; GitHub redirects
   it to the custom domain by itself.

All links on the site are relative, so nothing else needs to change.

If the support email moves to the new domain, search all pages for the old address and
replace it (it appears in the footer of every page and on Support, Privacy and Terms).

GitHub's guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
