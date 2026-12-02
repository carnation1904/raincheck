# Raincheck: handoff notes

Context for the next developer or coding agent picking this up.

## What exists
A complete, working single-page app in `index.html`: vanilla JavaScript, no framework, no build step, no backend.

**Screens (hash routes):** `#today`, `#shelf`, `#write`, `#journey`, `#flashbacks`, `#letters`. Overlays handle the book reader, flashback stories, "let it burn", letters, settings, the support/care card, night mode and the recovery key.

**Main features**
- Today: a sky that changes colour with the time of day (dawn, day, dusk, night), weather from recent moods, the mascot Chotu (a duckling in a raincoat and pink boots), a 10-second mood check-in (mood, strength, one optional line), recent pages, a daily prompt, a flashback card and a year-in-pixels grid
- Shelf: month books on year shelves, search, bulk "Add paper pages" (photos dated by the file's date)
- Write: lined paper, 3 handwriting fonts, 5 inks, 6 moods with intensity, photo attachments, autosaved draft, voice typing
- Journey: weather river chart, storms survived and how long each lasted, then-vs-now mood shares, year rings, word drift
- Monthly recap: "your month in weather" story (days written, mood mix, brightest and heaviest day and what came after, top words), shown on Today and in Flashbacks
- Home-screen shortcuts: `#checkin`, `#write`, `#night`
- Flashbacks: story-style playback (on this day, storm before the calm, brightest pages, per year)
- Letters: date-sealed letters and "open when…" letters (offered when someone writes a Storm or Rain page)
- Care: risk-phrase detection (English, Hinglish, Hindi) shows Tele-MANAS 14416 / 1-800-891-4416 and 112; heavy days get a sunny page from the past or an uplifting line; breathing exercise
- Night mode: dim brain-dump screen with timer, keep or burn, breathing exercise
- Settings: passcode, recovery key, auto-lock, calm mode (less motion), English/Hinglish voice for Chotu and prompts, backup download/restore, erase

## Data and encryption
- Storage: IndexedDB database `raincheck-journal`, object store `kv`
  - `vault`: the whole journal state (entries, letters, settings, draft) as one JSON object
  - `img:<id>`: each photo stored separately, so saving text never re-encrypts photos
- Encryption (WebCrypto):
  - A random AES-GCM-256 data key encrypts the vault and every photo
  - The data key is wrapped twice: with a key derived from the passcode (PBKDF2-SHA-256, 250k iterations) and with one derived from a 20-character recovery key
  - Changing the passcode only re-wraps the data key
  - `vault` record: `{enc:true, v:2, wp:{salt,iv,ct}, wr:{salt,iv,ct}, iv, ct}`; without a passcode: `{enc:false, data}`
- Entry shape: `{id, date:'YYYY-MM-DD', created, title, text, mood, intensity, font, ink, scans:['img:<id>'], night, quick, sample}`
- Backups are plain JSON with photos inlined as data URLs; restoring merges by id

## Known limits (fix before a public launch, in this order)
1. **Data lives in one browser.** Add accounts plus end-to-end encrypted sync. The server must only ever see ciphertext: reuse the existing data-key design and upload the `vault` and `img:*` records as encrypted blobs. Supabase, Firebase or Cloudflare R2/D1 all work.
2. **Safety net review.** Have a mental-health professional review the wording and the risk phrases (`RISK` array) and confirm the helpline numbers for each launch country. Never block writing.
3. **Privacy policy.** Finish `PRIVACY.md` and link it from the welcome screen and settings.
4. **Self-host the fonts** (Fredoka, Nunito, Caveat, Kalam, Patrick Hand) to drop the Google Fonts request.
5. **Biometric unlock** with WebAuthn, or by wrapping the app with Capacitor for the Play Store.
6. **Reminders** with web push or local notifications. Keep them gentle, and never guilt or streaks.
7. **Split `index.html`** into modules once a build step (Vite) is added. Keep the no-backend version working.
8. **Test on low-end Android**; calm mode exists for slower phones.

## Voice typing
Voice uses the browser's Web Speech API (`SpeechRecognition`, `en-IN` or `hi-IN`). It works in Chrome on Android and desktop. Safari support is limited, so the app shows a tip to use the phone keyboard's mic instead. Speech is processed by the browser vendor, which the privacy policy already says.

## Design system
- Background butter cream `#fff7dc`; primary buttons butter gradient `#ffe27a → #ffc94d` with text `#3a2a10`
- Ink navy `#14213d` / `#2b2f5e`; links periwinkle `#6a5cff`
- Moods: Storm `#7c7cff`, Rain `#3fa9ff`, Fog `#a9bbd6`, Calm `#2fd6a8`, Sun `#ffc857`, Bloom `#ff7eb6`
- Fonts: Fredoka (headings), Nunito (text), Caveat, Kalam and Patrick Hand (handwriting)
- Mascots are inline SVG generated in JS: `puff(state, {cap, wave, hold})` (draws Chotu; the function name is historical)
