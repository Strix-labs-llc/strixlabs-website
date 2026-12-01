# Strix Labs website

A lightweight, responsive static website for GitHub Pages. It uses plain HTML and CSS with no build step, framework, database, or contact form.

## Files

- `index.html` — page content and metadata
- `styles.css` — responsive visual styling

## Publish with GitHub Pages

1. In your `strixlabs-website` repository, upload `index.html` and `styles.css` to the repository root.
2. Commit the files to the `main` branch.
3. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Keep `strixlabs.io` configured as the custom domain in Pages.
5. Visit `https://strixlabs.io` after deployment completes.

## Customize company identifiers

In `index.html`, search for `To be added` and replace the placeholder values with the company's verified UEI and CAGE Code. The DUNS field is labeled as legacy/optional.

## Notes

- No contact form or email address is included.
- The site makes no claims of certifications, contract awards, or compliance status.
- The font is loaded from Google Fonts; system font fallbacks are included.
- The copyright year updates automatically using a tiny inline script.
- Keep the repository's existing GitHub Pages custom-domain configuration (`CNAME` file, if present) intact.
