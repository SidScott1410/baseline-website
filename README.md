# Baseline website

This repository is the source of truth for the public Baseline website at **https://www.baselineindex.org/**. GitHub Pages hosts the complete static site from the root of `main`; pushing approved changes to that branch triggers publication. No Manus project, storage gateway, build service or running server is required to serve the site.

The repository includes the finished HTML and embedded CSS, all website JavaScript, responsive photographs, logos, locally served fonts and their licenses, the Open Graph sharing image, browser and Apple touch icons, and the full 19-page *Measuring the AI Economy* briefing PDF. No private project history, drafts or credentials are included. `.nojekyll` keeps publishing as plain static files.

## Hosting and domains

`CNAME` specifies `www.baselineindex.org`. GitHub Pages has HTTPS enforcement enabled, and the apex domain redirects to the www address. The canonical URL, Open Graph/Twitter image URLs, copyable briefing citation, robots sitemap URL and sitemap entry use `https://www.baselineindex.org/`. Social images are served from this domain, not a temporary raw-content URL.

GoDaddy remains the DNS and domain-registration provider. The `www` CNAME points to `sidscott1410.github.io`; the root has the four GitHub Pages A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. These records are already configured. Keep all unrelated email, verification and nameserver records unchanged.

All images, fonts, icons, scripts and the briefing are first-party files in this repository. The former externally loaded analytics script has been removed so the site has no third-party runtime script dependency. Research citations remain ordinary outbound links; they are not hosting dependencies. GitHub still performs its normal hosting and request logging.

## Browser icons and sharing image

The sharing image is `assets/og-baseline-v3.png`, with matching Open Graph and Twitter metadata. Explicit, versioned icon links are supplemented by conventional root `favicon.ico`, `favicon.png`, `apple-touch-icon.png` and `apple-touch-icon-precomposed.png` files. The approved images and website design are unchanged.

## Forms and newsletter

Inquiry and newsletter forms remain intentionally unavailable until actual service endpoints are configured. Email contact fallbacks remain available. No submission backend, subscriber database or Substack publication was previously connected, so none has been transferred or represented as working. GitHub Pages does not execute server-side applications. Future form or newsletter services must be configured separately; do not store administrative credentials in this public repository.

## Legacy deployment

The former Manus-hosted copy is not used by the production domain and is not needed to render or publish the GitHub site. To take that duplicate offline, the owner must use the original Manus website panel: **Settings → General → Publish & Access → Unpublish**. Unpublishing the old copy does not affect this repository or GitHub Pages. Do not delete project data merely to change hosting.

## Reference

GitHub's official custom-domain guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
