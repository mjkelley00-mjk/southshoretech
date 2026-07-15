# South Shore Tech Space — registration page

Single file. No build step. Open `index.html` in a browser to preview.

## Status

- ✅ **Form is connected** — posting to `https://formspree.io/f/xvzeglpe`
- ✅ **Logos** — all five in and verified
- ⬜ **Contact email** — confirm `mjkelley00@gmail.com` is the right one
- ⬜ **Open it in a browser once** before pushing
- ⬜ **Send a test registration** after it's live

Free Formspree tier = 50 submissions/month. Worth watching if this takes off —
you'll want to know before submission 51 silently bounces.

**Send yourself a test registration once it's live.** Formspree requires you to
confirm the destination email before it delivers anything.

## Logos — ✅ done

All five partner marks are in and verified. Nothing left to do here.

| Partner | File | Card |
|---|---|---|
| Lost Boyz Inc. | `logos/lost-boyz.png` (560×337) | white |
| Lawrence Hall | `logos/lawrence-hall.png` (3760×675) | dark |
| Desmon Yancy / 5th Ward | `logos/desmon-yancy.png` (437×100) | white |
| Solana Foundation | `logos/solana-foundation.png` (682×111) | dark |
| Oddities R Us | *no file* — live text, Bagel Fat One | dark |

Each card background was chosen by measuring the artwork's luminance: light marks
(Lawrence Hall, Solana) sit on dark cards, dark marks (Lost Boyz, Yancy) on white.
Total logo weight: 56 KB.

**Oddities R Us needs no file.** Their site has no logo image — the header wordmark is
live text in the Google Font **Bagel Fat One**. The page loads that font and renders it
the same way, so it's a faithful reproduction that stays crisp at any size. If they
ever send a real file, replace the `.logo-oddities` div with an `<img>` like the others.

### If you swap a logo later

- **Renaming a file does not convert it.** A `.png` renamed to `.svg` is still PNG
  data with a lying extension — and it's worse than leaving it alone, because GitHub
  Pages will serve it as `image/svg+xml`, the browser will try to parse pixels as XML,
  and you'll get a blank card. Converting formats takes a real tool. (Only Solana
  publishes a true vector: https://solana.com/src/img/branding/solanaFoundationLogo.svg)
- **Wrong background?** Flip the `dark` class on that card:
  ```html
  <div class="logo-card dark">   ← dark background, for white/light logos
  <div class="logo-card">        ← white background, for dark logos
  ```
- **Missing file?** The card falls back to the partner's name in Space Grotesk, so the
  page degrades gracefully rather than showing a broken image.
- **Solana has real brand guidelines** — no shadows, outlines, stretching, or
  low-contrast backgrounds. The dark card satisfies the contrast rule.
  Full kit: https://solana.com/branding

### Sources (if you need to re-download)
- Lost Boyz: https://cdn.prod.website-files.com/5d8a254714a699f0c3fba8b2/5dba334f03e4c04e1d4d1bf4_LB-Logo-white-outline2.png
- Lawrence Hall: https://lawrencehall.org/wp-content/uploads/2025/03/Secondary-Logo-RGB_Color-Icon-White-Text.png
- Yancy: http://5thwardchicago.org/wp-content/uploads/2024/02/5th-Ward-Desmon-Yancy-Chicago-Gov-logo-V5.png
- Solana: https://solana.com/src/img/branding/solanaFoundationLogo.png

## Change the contact email
`mjkelley00@gmail.com` appears 3× (form footer, page footer, error message).
Swap it if there's a better address.

## Hosting on GitHub Pages

```
southshore-tech-space/
├── index.html
├── README.md
└── logos/
    ├── lost-boyz.png
    ├── lawrence-hall.png
    ├── desmon-yancy.png
    └── solana-foundation.png
```

1. Push to a repo (public — Pages needs it public on the free tier).
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `root` → Save.
3. Live in ~1 min at `https://<you>.github.io/<repo>/`.

Notes:
- **Relative paths only** — `logos/lost-boyz.png`, not `/logos/lost-boyz.png`. Pages
  serves from a subpath, so a leading slash breaks every image. The page already
  uses relative paths; just don't "fix" them.
- No Jekyll processing needed here, but if you ever see build weirdness, add an
  empty `.nojekyll` file at the root.
- Formspree works fine from a Pages origin — no CORS setup required.
- A custom domain (e.g. `southshoretech.org`) is worth it if this sticks around.
  Settings → Pages → Custom domain, then a CNAME at your registrar.

## Notes on the content

**The calendar deliberately has no per-week syllabus.** It's six date cards, then a
"Things we might get into" list framed as possibilities rather than a schedule. This
was a correction — an earlier draft assigned a topic to each week, which implied more
structure than actually exists. If you do lock in a week's topic later, add it to that
card; but the loose framing is doing real work right now, and "miss a week and you
haven't fallen behind" is probably the most important sentence on the page for a kid
deciding whether to show up.

The form branches on the "I'm registering as" dropdown:
- Youth / Parent → shows young person's name + age
- Partner org / Volunteer / Supporter → shows organization, role, and how they want to help

Everything else (contact, sessions, interests, notes) shows for everyone.

## The thank-you screen

Submitting does **not** leave the page. The form posts in the background via `fetch()`
and swaps in a success panel with what-happens-next, an **Add all 6 to calendar**
button (generates a 6-event `.ics` in the browser — no library, no server), and a
**Register someone else** button that resets the form.

The headline and message change based on the role selected — a parent sees "They're
registered," a partner org sees "Thank you — let's talk." Edit the `MSG` object in
the script at the bottom of `index.html`.

If the POST fails, it says so and tells people to email you, rather than pretending
it worked. Worth caring about: a silent failure on a kid's registration is the one
bug here with a real-world cost.

**One edge case:** with JavaScript disabled, the form falls back to a native POST and
lands on Formspree's own thank-you page. Affects a fraction of a percent of visitors.
If you want to close it, add this inside the `<form>` once you know your live URL:

```html
<input type="hidden" name="_next" value="https://<you>.github.io/<repo>/?ok=1">
```

## Editing the dates

The six Fridays appear in **three** places. Change one, change all three:
1. The `.week` cards in the `#calendar` section
2. The session checkboxes in the form
3. `var DATES` in the `.ics` generator at the bottom of the script

Times in the `.ics` are UTC. July/August in Chicago is CDT (UTC-5), so 12–2pm local
is `T170000Z`–`T190000Z`. **If you ever move a session past Nov 1, the offset becomes
UTC-6** and those literals need to change, or the calendar invite will be an hour off.
