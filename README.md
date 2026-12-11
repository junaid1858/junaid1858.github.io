# Junaid Ahmed — portfolio site

The source for **https://junaid1858.github.io**, Junaid Ahmed's one-page portfolio: an HR leader reimagining HR with technology and AI. The page leads with his AI builds (AskBLA, OUTSYT, Embarkyt, Khujo), then his expertise, recommendations, career snapshot and contact details.

| | |
|---|---|
| **Status** | Live |
| **Owner** | Junaid Ahmed (junaid1858) |
| **Hosting** | GitHub Pages, served from the `main` branch root |
| **Build step** | None. What is in the repo is what is served |
| **Repo visibility** | Public (required for free GitHub Pages hosting) |

---

## 1. Architecture

A static, hand-built, single-page site. No framework, no bundler, no package manager and no backend.

```
Browser
  │
  ├── index.html  (all markup + inline <style> + inline <script>)
  │       ├── assets/            photo, CV PDF, demo videos, posters, share image
  │       ├── Google Fonts       (fonts.googleapis.com / fonts.gstatic.com)
  │       ├── GoatCounter        (gc.zgo.at/count.js → junaidahmed.goatcounter.com)
  │       └── FormSubmit         (formsubmit.co/ajax/… — Khujo invite form only)
  │
  └── Outbound links: askbla.com, outsyt.vercel.app, LinkedIn
```

**Why this shape:** the site was first tried on a Framer template, which read like a standard résumé. A hand-built page gave full control over layout and positioning (AI builds first) at the cost of editing the code directly. One file keeps every change reviewable in a single diff.

## 2. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Markup | HTML5, semantic sections with `aria-labelledby` | Native `<details>` accordions and a native `<dialog>` |
| Styles | Plain CSS, inline in `<head>` (~280 lines) | CSS custom properties for colours and fonts; `clamp()` for fluid type |
| Scripts | Vanilla JavaScript (ES5 style), 4 inline `<script>` blocks | No dependencies |
| Fonts | Google Fonts: Bricolage Grotesque (display), DM Sans (body), JetBrains Mono (labels), Anek Bangla (Bengali "খুজো!") | `display=swap`, with system fallbacks |
| Analytics | GoatCounter (privacy-friendly, no cookies) | Page views plus custom events (see §5) |
| Form delivery | FormSubmit AJAX endpoint | Emails Khujo invite requests to Junaid |
| Hosting | GitHub Pages | `.nojekyll` turns off Jekyll processing so files are served as-is |

## 3. Code map

| Path | What it is |
|---|---|
| `index.html` | The whole site: `<head>` meta (SEO, Open Graph, Twitter card), inline CSS, page markup, the Khujo invite `<dialog>`, footer and inline scripts |
| `assets/junaid-ahmed.jpg` | Hero portrait |
| `assets/Junaid_Ahmed_Resume.pdf` | Public CV (3 pages). Must never include a populated References section |
| `assets/<product>-demo.mp4` | Demo videos for AskBLA, OUTSYT, Embarkyt and Khujo (all 1080×1080; 40–48 s) |
| `assets/<product>-poster.jpg` | Poster frame shown before each video plays |
| `assets/og-share-v3.jpg` | 1200×630 image shown when the link is shared. Versioned in the file name so social sites drop their cached copy when it changes |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |
| `README.md` | This file |

### Page structure (`index.html`)

| Anchor | Section | Notes |
|---|---|---|
| `#top` | Hero | Portrait, headline, intro ("17+ years…"), CV download, quick-access links |
| `#builds` | Reimagining HR with AI | One `<article class="build">` per product; alternate cards use `.flip` to mirror the layout |
| `#askbla` | AskBLA card | Status: Live. Shows user numbers (91 users, 569 questions, 71% return), which are typed in by hand |
| `#outsyt` | OUTSYT card | Status: Live |
| `#embarkyt` | Embarkyt card | Status: In development (mockup stage). Name written "Embarkyt"; all caps only in the card heading |
| `#khujo` | Khujo card | Status: Live · Invite only. "Ask for an invite" opens the `<dialog>` form |
| `#competencies` | Areas of Expertise | Three `<details name="comp">` domains (exclusive accordion). Wrapped in `<!--COMP-START-->` / `<!--COMP-END-->` markers |
| `#voices` | What Leaders Say | Four recommendations in a collapsible fold. Wrapped in `<!--VOICES-START-->` / `<!--VOICES-END-->` markers |
| `#about` | Career Snapshot | Short bio and career timeline |
| `#access` | Get In Touch | OUTSYT demo link, email and LinkedIn |
| `#certifications` | Certifications | Five certifications in a collapsible fold |

The `START`/`END` comment markers fence off blocks that are edited as a unit. Keep them in place when editing.

### Design tokens (`:root`)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#06140f` | Page background (dark green) |
| `--panel`, `--panel2` | `#0b2118`, `#0f2b20` | Cards and panels |
| `--line` | `#1c3b2d` | Borders |
| `--text`, `--muted` | `#e9f5ef`, `#93b3a3` | Body text and secondary text |
| `--cyan` | `#2ad4e8` | Accent, focus ring, ghost buttons |
| `--orange` | `#ff8a3d` | Primary buttons, highlights |

### Responsive breakpoints

`max-width: 480px` (phone), `720px`, `880px` (main tablet breakpoint), and `min-width: 881px` / `981px` for wider layouts. `prefers-reduced-motion` is respected. Safe-area insets are used for notched phones.

## 4. Scripts (bottom of `index.html`)

1. **Footer year:** sets `#yr` to the current year.
2. **Video analytics:** sends one GoatCounter event the first time each demo video plays (`video-play-askbla`, `-outsyt`, `-embarkyt`, `-khujo`). The product is worked out from the poster file name.
3. **Accordion scroll fix:** when a `<details>` panel opens and another panel above it closes, scrolls so the opened panel's heading stays in view (84 px offset for the sticky nav).
4. **Khujo invite form:**
   - Opens a modal `<dialog>`; falls back to the `open` attribute where `showModal()` isn't supported. Clicking the backdrop or Cancel closes it.
   - Validates the required fields on the page (name, invite email with a basic pattern check, role and company).
   - Spam control: a hidden honeypot field (`_honey`). If it's filled in, the dialog closes silently and nothing is sent.
   - Sends JSON to `https://formsubmit.co/ajax/junaid.1858@gmail.com`, with `_captcha: false`, `_template: table` and `_replyto` set to the invite email.
   - On success: shows a thank-you state and records `khujo-invite-sent`. On failure: shows an error with a pre-filled `mailto:` fallback and records `khujo-invite-error`. The fallback link is built with DOM methods and every value is URL-encoded, so visitor input is never parsed as HTML.

## 5. Data and integrations

- **No database and no stored user data on this site.** The only personal data collected is the Khujo invite form (name, email, role and company, optional reason). It goes straight to FormSubmit, which emails it to Junaid. Nothing is stored in the repo.
- **GoatCounter events.** Clicks are tagged with `data-goatcounter-click`:
  - CV downloads: `cv-download-nav`, `cv-download-hero`, `cv-download-footer`
  - OUTSYT demo links: `outsyt-try-demo-nav`, `outsyt-try-demo-button`, `outsyt-try-demo-contact`
  - Other links: `try-askbla`, `khujo-invite-open`, `linkedin-message-text`, `linkedin-message-contact`
  - Sent from script: `video-play-*`, `khujo-invite-sent`, `khujo-invite-error`

  Together these show how far visitors get, from page view to video play to demo click or invite request.
- **SEO and sharing:** canonical URL, meta description, Open Graph and Twitter `summary_large_image` tags, all pointing at `og-share-v3.jpg`.

## 6. Running it locally

No install needed.

```bash
git clone https://github.com/junaid1858/junaid1858.github.io
cd junaid1858.github.io
python3 -m http.server 8000      # then open http://localhost:8000
```

Opening `index.html` directly from disk also works, but serve it over HTTP to test video loading and the form's `fetch`. There are no environment variables or secrets.

## 7. Deployment and rollback

- **Deploy:** push to `main`. GitHub Pages republishes in about 1–3 minutes. There is no staging site.
- **Rollback:** `git revert <commit>` and push. Every live state is a commit on `main`.
- **Sign-off:** nothing is pushed without Junaid's approval.
- **Start from the latest:** always pull from GitHub before editing, because other sessions may have changed the site.
- **Share-image changes:** give the new image a new file name (`og-share-vN.jpg`), update both meta tags, then refresh the LinkedIn preview through LinkedIn's Post Inspector.

## 8. Security

Measured against Junaid's platform security baseline. Many items (databases, secrets, logins, AI endpoints) don't apply to a static site.

| Area | Status |
|---|---|
| Secrets in code | None. The only identifier in source is the public contact email |
| HTTPS | Served over HTTPS by GitHub Pages (`*.github.io` has HSTS) |
| Security headers | GitHub Pages doesn't allow custom response headers, so no CSP, X-Frame-Options or full header set. A `<meta http-equiv="Content-Security-Policy">` could be added (it can't set `frame-ancestors`) |
| External links | All `target="_blank"` links use `rel="noopener"` |
| Third-party scripts | GoatCounter only, loaded `async`. No Subresource Integrity (SRI), because the script is served unversioned |
| Form abuse | Honeypot only; FormSubmit's captcha is turned off for a smoother experience. The destination email is visible in the source |
| Personal data | Collected only through the invite form; not stored on this site |
| Account security | Turn on 2FA for the GitHub account (to confirm) |

## 9. Testing and QA

There is no automated test suite, linter or CI. Before each release, check manually:

- [ ] Layout on phone (390 px), tablet (820 px) and laptop (1366 px)
- [ ] All four videos play and show their posters
- [ ] Khujo invite form: validation messages, a successful send, and the error path
- [ ] All `#` links scroll to the right section, with the heading clear of the sticky nav
- [ ] CV link opens the current PDF
- [ ] Share preview, checked through LinkedIn Post Inspector
- [ ] Keyboard: visible focus ring, dialog opens and closes with the keyboard
- [ ] README updated with the change

## 10. Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| One hand-written HTML file | Full control, nothing to build or maintain, one diff per change | No components, so repeated card markup is copied by hand |
| Native `<details>` accordions with `name` | Accessible and works without JavaScript | Exclusive opening (`name`) needs a recent browser; older browsers allow several panels open at once |
| Native `<dialog>` for the invite form | Built-in focus handling and Esc to close | Basic fallback in very old browsers |
| FormSubmit, no account | Free, no backend to run | Depends on a third party; email visible in source; limited spam control |
| GoatCounter | Free, no cookies, no consent banner needed | Basic reporting only |
| Videos self-hosted in the repo | No YouTube branding or tracking; `preload="metadata"` avoids loading them early | About 14 MB of video in the repo; MP4 only, no WebM or smaller phone versions |
| Products first, CV second | Positions Junaid as an HR leader reimagining HR with AI, not a résumé | — |

## 11. Known issues and tech debt

1. **Hand-typed AskBLA numbers** (users, questions, return rate) go stale. They need a manual update or a live source.
2. **No CSP or security headers** because of a GitHub Pages limit (see §8).
3. **Large videos, MP4 only.** Compressing them or adding WebM would help on mobile data.
4. **Google Fonts loaded from Google's servers.** It's a render-blocking request and a privacy consideration; the fonts could be self-hosted.
5. **No automated checks.** An HTML validator or link checker in a GitHub Action would catch broken anchors and asset paths.
6. **Inline styles in two places** (`style="color:var(--orange)…"` on the About and Get In Touch labels) instead of a class.

## 12. Change log

- **11 Dec 2026:** Product tags updated: OUTSYT "Live demo" → "Live"; Khujo "Private testing" → "Live · Invite only" (dot now cyan like the other live products).
- **8 Dec 2026:** README expanded for code review: architecture, code map, scripts, integrations, security, QA, decisions and known issues. Khujo form's error fallback rebuilt with DOM methods and URL-encoding (it used to build HTML from visitor input via `innerHTML`); tested in a headless browser for both the success and failure paths. Old layout screenshots (`q_*.png`, `qa_*.png`) removed from the repo root; they remain in git history.
- **8 Dec 2026:** Experience updated from 15+ to 17+ years everywhere: page intro, search and share descriptions, the share image (now `og-share-v3.jpg`, renamed so LinkedIn and WhatsApp pick up the new one) and the CV PDF.
- **19 Nov 2026:** Khujo card added (4th product), with the "Ask for an invite" pop-up form.
