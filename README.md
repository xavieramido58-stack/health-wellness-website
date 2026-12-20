# VerdaWell website — Cloudflare Pages starter

## Files
- `index.html`: complete single-file site. Its styling and JavaScript are embedded in the HTML; it is not necessary to split them into separate files for deployment. Tailwind CSS, Google Fonts, and Lucide are loaded from CDNs.
- `_headers`, `_redirects`, `robots.txt`, `sitemap.xml`: basic static-hosting and SEO support files.

## Deploy
Upload the contents of this folder to Cloudflare Pages using **Workers & Pages → Create → Pages → Direct Upload**. No build command is needed; use `/` as the output directory if prompted.

## Before public launch
1. Replace the placeholder canonical URL `https://example.com/` in `index.html` with your real site URL.
2. In the JavaScript `DEFAULT_CONFIG`, replace the example domain and contact email with real values.
3. Update `robots.txt` and `sitemap.xml` to use the final domain.
4. Review all sample article/review content and replace placeholders with verified information.
5. Configure and test newsletter/contact endpoints; the current form handling may be demonstration/local behavior rather than a connected email service.
6. Test the site on mobile and desktop after deployment.

Note: the HTML currently references external CDN services and remote image URLs, so those require internet access.
