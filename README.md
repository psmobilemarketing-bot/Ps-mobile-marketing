# PS Mobile Marketing — GitHub Pages rebuild

Built by Forge (AI web developer, supervised by Pax), Dec 16, 2026, at Patricia's direction after the live audit of psmobilemarketing.com. **Not published. No DNS changed. Base44 untouched.**

## Files
- `index.html` — complete single-page site (inline CSS, no build step)
- `assets/` — drop media here

## Preview locally
Open `index.html` in any browser, or serve the folder:
```
cd ~/workspace/projects/ps-mobile-marketing/website-github
python3 -m http.server 8000
```
Then visit http://localhost:8000

## VIDEO — action needed (one file swap)
The hero player is wired for the correct pre-sale video:
**"PSMobile Marketing — Put Your Growth on Autopilot"** (HeyGen, Oct 22, 2026, Patty avatar, 0:30).

No downloaded MP4 of Autopilot was found in the workspace (only the Audit Welcome / Discovery Sheet post-booking videos, which must NOT be used on the sales page).

To finish: in HeyGen, open "PSMobile Marketing — Put Your Growth on Autopilot", export/download the MP4, and save it as:

```
assets/ps-mobile-autopilot.mp4
```

No code change needed — the `<video>` player in `index.html` already points at that path. Note: HeyGen download may require a paid plan / watermark removal decision by Patricia.

## PatriciAnne widget
The "Meet PatriciAnne" section embeds the PatriciAnne Lovable widget iframe in `index.html`, with a direct Stripe $750 audit button beside it. PatriciAnne is labelled AI presenter, speaking avatar, not live chat.

## Funnel (gated, one path)
Hero → Autopilot video → $750 AI Readiness Audit (credited 100% toward first build within 30 days) →
Step 1 Pay first (Stripe) → Step 2 Book calendar (after payment) → Step 3 Discovery Sheet (after payment).
No mailto booking buttons, no free discovery call, no live demo, no live chat.
Contact: patricia@psmobilemarketing.com · (760) 595-9311 (footer).

## Publish to GitHub Pages (needs Patricia's approval)
1. Create a public GitHub repo, e.g. `ps-mobile-marketing`, under Patricia's GitHub account (psmobilemarketing-bot) and grant Muse access — same step as the Institute site.
2. Push `index.html` + `assets/` to the repo root (or `docs/` folder).
3. Repo Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
4. Verify the github.io URL loads, video plays, Stripe/calendar/Discovery links work, mobile header fits.
5. Only then consider the custom domain.

## Custom domain — DNS change needs Patricia's explicit approval
Pointing psmobilemarketing.com at GitHub Pages means changing DNS at IONOS (A/CNAME records) and adding a `CNAME` file with `psmobilemarketing.com` to the repo. **Do not do this without Patricia's word** — it takes the current Base44 site offline. Keep patricia@psmobilemarketing.com email forwards untouched when editing DNS.
