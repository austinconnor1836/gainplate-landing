# gainplate-landing

The public marketing one-pager at [gainplate.app](https://gainplate.app).

Zero-framework, zero-build static site. Vanilla HTML + CSS + a couple of lines
of JS. Deploys as-is to Cloudflare Pages (recommended) or GitHub Pages.

Distinct from:

- `github.com/austinconnor1836/gainplate-ios` (private) — the iOS app
- `github.com/austinconnor1836/gainplate-photos` (public) — image CDN

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. That's it — no `npm install`, no watcher,
no bundler. Edit an `.html` / `.css` file, hard-refresh, done.

Pages:

- `/` — landing (`index.html`)
- `/enterprise.html` — B2B stub, filled out in Phase 3 per
  [gainplate-roadmap](https://github.com/austinconnor1836/gainplate-landing).

## Deploy

### Cloudflare Pages (recommended)

The AASA file at `/.well-known/apple-app-site-association` must be served with
`Content-Type: application/json`. Cloudflare Pages picks that up from the
committed `_headers` file automatically. GitHub Pages does NOT — it needs
either a workaround (see below) or Cloudflare in front.

1. Log into Cloudflare → **Workers & Pages** → **Create** → **Pages** →
   **Connect to Git**.
2. Pick `austinconnor1836/gainplate-landing`. Framework preset: **None**.
   Build command: leave empty. Build output directory: `/`.
3. Deploy. Cloudflare hands back a `*.pages.dev` URL — verify the site loads.
4. In **Custom domains**, add `gainplate.app` and `www.gainplate.app`.
   Cloudflare will show you the exact DNS records to add at your registrar
   (typically a `CNAME` on the apex flattened by Cloudflare, plus a `CNAME`
   on `www`).
5. Once DNS propagates, hit
   <https://gainplate.app/.well-known/apple-app-site-association> and confirm
   the `Content-Type` response header is `application/json`. If it's
   `application/octet-stream`, the `_headers` file didn't apply — recheck
   the file path is exactly `/_headers` at repo root and redeploy.

### GitHub Pages (fallback)

Works for the HTML/CSS but is fiddly for the AASA file — Pages doesn't
respect `_headers` and serves extensionless files as `application/octet-stream`,
which iOS rejects. Options:

1. Put Cloudflare in front of Pages (recommended if you're set on Pages).
2. Or use `apple-app-site-association.json` + an `_config.yml` MIME override
   (Jekyll-only, fragile).

Just use Cloudflare Pages. It's free and it Just Works.

### DNS at your registrar

Point `gainplate.app` (and `www.gainplate.app`) at whatever Cloudflare Pages
shows in the **Custom domains** panel — usually a flattened CNAME on the apex
and a CNAME on `www`. Cloudflare handles the HTTPS cert automatically.

## Universal Links

`/.well-known/apple-app-site-association` is the load-bearing file behind
the iOS app's share-a-recipe deep link (ADR-0013). Structure:

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appID": "L6AS5GG2MB.com.gainplate.app",
        "paths": ["/r/*"]
      }
    ]
  }
}
```

- `L6AS5GG2MB` is the Apple Team ID.
- `com.gainplate.app` is the bundle ID.
- `/r/*` matches every shared-recipe URL (`gainplate.app/r/{recipe-id}`).

**Verify after deploy:**

```bash
curl -sI https://gainplate.app/.well-known/apple-app-site-association \
  | grep -i content-type
# expect: content-type: application/json
```

And Apple's own validator:
<https://search.developer.apple.com/appsearch-validation-tool/>

## What Austin needs to swap post-launch

1. **App Store URL.** The `href` on the App Store badge in `index.html`
   (currently `.../id0000000000`) needs the real App Store ID once Apple
   approves the app.
2. **Real iPhone screenshots.** The three "phone frame" placeholders in the
   Screenshots section are inline SVG-styled divs. Drop real screenshots
   (PNGs, 3x res, transparent-corner ideal) into `/img/screens/` and swap
   the placeholder markup for `<img>` tags.
3. **PostHog snippet.** Add the analytics snippet into `<head>` in both
   HTML files once Phase 1 instrumentation lands (comment placeholder is
   in `index.html`).
4. **Privacy / Terms pages.** Footer links currently point to `#privacy` /
   `#terms` anchors — replace with real `privacy.html` / `terms.html`
   pages before pointing paid traffic here.

## Design notes

- Matte black (`#0a0a0a`) + orange accent (`#FF6A00`) — matches the iOS
  app's `GPColor` palette.
- Font stack: `ui-rounded` → `SF Pro Rounded` → system-ui fallback. No web
  fonts loaded (keeps first paint fast, zero third-party CSS).
- Mobile-first responsive. Verified layout at 390 x 844 (iPhone 15/16 Pro).
- No analytics, no cookies, no trackers at MVP. PostHog goes in behind a
  consent banner once we're ready to instrument.
