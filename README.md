# Raincheck

A private journal for the days that are too heavy, or too bright, to hold on your own.

- A bookshelf of your diaries: every month is a book, every year a shelf
- Inner-weather check-ins (Storm, Rain, Fog, Calm, Sun, Bloom) and a living sky that follows the time of day
- Photos of paper diary pages, flashbacks, a "how far you've come" journey, letters to your future self
- Voice journaling, a "can't sleep" night mode, a gentle safety net with helplines for very dark pages
- Everything stays on the person's own device, encrypted with their passcode

It is a static web app: no server, no database, no build step. Any free static host works.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | Lets people install Raincheck on their phone's home screen |
| `sw.js` | Service worker, so the app opens and works offline |
| `icons/` | App icons, favicon and the link-preview image |
| `_headers` | Security headers for Netlify and Cloudflare Pages |
| `vercel.json` | The same security headers for Vercel |
| `PRIVACY.md` | A starting draft of the privacy policy |
| `HANDOFF.md` | Notes for whoever continues building it |

## Try it on your computer

The service worker and microphone need `http://`, not a double-clicked file.

```bash
cd raincheck
python3 -m http.server 8080
# open http://localhost:8080
```

## Publish it for free

Pick one. All four give you a free `https://` address, which installing and the microphone need.

### Option A: Netlify Drop (no GitHub, no account needed to start)
1. Go to app.netlify.com/drop
2. Drag the whole `raincheck` folder onto the page
3. You get a live link in seconds. Create a free account to keep it and rename it (for example `raincheck.netlify.app`)

### Option B: Cloudflare Pages (direct upload, no GitHub)
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Upload assets
2. Upload the `raincheck` folder
3. You get `your-project.pages.dev`

### Option C: Vercel
```bash
npm i -g vercel
cd raincheck
vercel        # then: vercel --prod
```

### Option D: GitHub Pages
Push the folder to a repository, then Settings → Pages → deploy from the main branch. On GitHub's free plan, Pages needs a public repository.

### Custom domain
All four let you connect your own domain for free (you only pay for the domain itself).

## After every update

Open `sw.js` and bump `VERSION` (for example `raincheck-v2`). Otherwise phones that installed the app keep the old copy for a while.

## Before inviting the public

Read `HANDOFF.md`. In short: add encrypted cloud backup, publish a privacy policy, and have someone with mental-health experience review the safety-net wording and helplines.
