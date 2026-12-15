# Portfolio Website (Bangla + English)

Static site, no build step.

- `index.html` : English version (home page)
- `bn.html` : Bangla version (opened with the round "বাংলা" button)
- `alpona.webp` : floral border used in header and footer

## Images

All images (logo, service icons, work samples) live in this same folder.

## Deploy: GitHub + Cloudflare Pages

1. Copy the images above into this folder, then push everything to a GitHub repository.
2. Cloudflare dashboard: Workers & Pages, Create, Pages, Connect to Git, choose the repository.
3. Framework preset: None. Build command: `exit 0`. Build output directory: `.` (a single dot = the repository root folder where `index.html` is). If `.` is rejected, try `/`.
4. Save and Deploy.

## Clean URLs

Menu links use paths like `/services` and `/bn-services` instead of `#services`.
`_redirects` serves the same page for these paths, and the script scrolls to the section.
Keep `_redirects` in the root folder when deploying.
