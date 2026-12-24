# Schengen Nomad support website

Plain HTML and CSS, with no runtime JavaScript, tracking, cookies, build step, external fonts or third-party assets. This repository is separate from the private iOS app. The only copied app asset is the public-facing app icon.

## Pages

- `index.html`: homepage and feature overview
- `support/index.html`: contact and troubleshooting
- `faq/index.html`: frequently asked questions
- `privacy/index.html`: privacy policy and deletion guidance
- `guidance/index.html`: 90/180-day guidance and legal disclaimer
- `assets/style.css`: shared layout, colours and responsive styles
- `assets/app-icon.png`: existing app icon

## GitHub Pages

Repository: https://github.com/m9r9gpjptg-design/schengen-nomad

After contact confirmation and review, commit the website files to `main`. In Settings → Pages, choose **Deploy from a branch**, branch **main**, folder **/(root)** and save. `.nojekyll` keeps this a plain static site. Verify the Pages build succeeds, HTTPS works and all three submission URLs return HTTP 200:

- https://m9r9gpjptg-design.github.io/schengen-nomad/
- https://m9r9gpjptg-design.github.io/schengen-nomad/support/
- https://m9r9gpjptg-design.github.io/schengen-nomad/privacy/

## Local preview

From the parent directory, run `python3 -m http.server 8765 --bind 127.0.0.1` and open http://127.0.0.1:8765/schengen-nomad/. Serving the parent verifies the same project subpath used by GitHub Pages.

## Maintenance for each app release

1. Review the release source for new permissions, dependencies, network calls, analytics, storage, backups, imports and deletion changes.
2. Update features, FAQs and support instructions to match actual behaviour. Do not describe future features as available.
3. Update privacy policy version/date only after reviewing data flows. App Store privacy answers are separate from the website policy; reassess Apple-service diagnostics and support collection too.
4. Verify official Schengen guidance and refresh its checked date when reviewed.
5. Edit the static pages directly. Shared headers and footers are repeated deliberately to avoid a build dependency; update all five pages together.
6. Keep internal links relative (`../privacy/` from nested pages). Keep CSS/images local. Do not add tracking, cookie banners, remote fonts or embedded widgets.
7. Preview at mobile and desktop widths; check keyboard navigation, readable text, links and email action. Review `git diff` and explicit staged paths before pushing.
8. Check Pages deployment and all three URLs after every publication.

Never commit Swift source, Xcode projects, app archives, provisioning profiles, signing keys, credentials, device data or private audit notes. `.gitignore` is a safeguard, not a substitute for reviewing staged files.
