# Foreward — production landing page

A single self-contained static page. No build step, no framework, no
dependencies past Google Fonts. Drop the contents of this folder at the root
of any static host and you're live.

## Files

| File | Purpose |
|---|---|
| `index.html` | The landing page. All CSS is inlined; no JS framework. |
| `favicon.svg` | Vector favicon (modern browsers use this). |
| `apple-touch-icon.png` | 1024×1024 iOS / PWA home-screen icon. |
| `robots.txt` | Allows all crawlers, points at the sitemap. |
| `sitemap.xml` | Minimal one-page sitemap. |

## Before you ship

1. **Wire up the signup form.** In `index.html`, find:

   ```html
   <form class="notify" id="notify-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

   Replace the `action` URL with your real email-capture endpoint
   (Formspree, ConvertKit, Buttondown, Mailchimp, or your own). The included
   JS gracefully shows a "Thanks, you're on the list." message on success and
   falls back to a normal form POST if JS fails. If the action still contains
   `YOUR_FORM_ID`, the form just shows the thank-you state without sending
   anywhere — useful for previewing.

2. **Set the canonical domain.** Replace `https://forewardapp.com` in:
   - `index.html` (the `og:url` meta tag)
   - `sitemap.xml`
   - `robots.txt`

3. **Open Graph image (optional but recommended).** The HTML references
   `/og-image.png` — a 1200×630 PNG used as the link preview on Twitter,
   iMessage, Slack, etc. If you don't have one yet, either remove the
   `og:image` meta tag or generate one from the brand kit.

## Hosting

Any static host works. A few zero-config options:

- **Cloudflare Pages**: drop the `dist/` folder into the dashboard, or
  connect a Git repo with `dist/` as the build output dir.
- **Netlify**: drag-and-drop `dist/` onto the Netlify dashboard.
- **Vercel**: `vercel --prod` from inside `dist/`.
- **GitHub Pages**: push `dist/` to a `gh-pages` branch.
- **S3 + CloudFront**: `aws s3 sync dist/ s3://your-bucket/ --acl public-read`.

Custom domain setup is handled by your host's docs; just point your
domain's CNAME or A record at whatever the host gives you.

## Local preview

```bash
cd dist
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser — everything is static.

## Editing copy

All content is in `index.html` as plain HTML. Search for the text you want
to change, edit it, save, redeploy. No rebuild step.

## Updating the brand

If you change the brand kit later (color, logo glyph), update the inlined
SVGs and the CSS variables at the top of `<style>` in `index.html`:

```css
:root {
  --ink: #14171a;
  --accent: #c4f439;
  ...
}
```

The favicon and apple-touch-icon files are separate — regenerate those if
the mark changes.
