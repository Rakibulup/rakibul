# Portfolio Website (Bangla + English)

Static site, no build step.

- `index.html` : English version (home page)
- `bn.html` : Bangla version (opened with the round "বাংলা" button)
- `alpona.webp` : floral border used in header and footer

## Images to add (same folder as index.html)

- `branding1.jpg`
- `card1.jpg`
- `catalog1.jpg`
- `icons-business.png`
- `icons-catalog.png`
- `icons-label.png`
- `icons-logo.png`
- `icons-paint.png`
- `icons-product.png`
- `label1.jpg`
- `logo.png`
- `packaging1.jpeg`
- `pouch1.jpg`

## Deploy: GitHub + Cloudflare Pages

1. Copy the images above into this folder, then push everything to a GitHub repository.
2. Cloudflare dashboard: Workers & Pages, Create, Pages, Connect to Git, choose the repository.
3. Framework preset: None. Build command: `exit 0`. Build output directory: `.` (a single dot = the repository root folder where `index.html` is). If `.` is rejected, try `/`.
4. Save and Deploy.
