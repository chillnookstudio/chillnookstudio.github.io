# Chill Nook Studio — homepage

Track: project development

The studio homepage for https://chillnookstudio.github.io. It's one static page with a card for each project.

## 1. Files

`LICENSE`: all rights reserved (see Copyright).
`privacy/index.html`: the studio privacy page (no accounts, no cookies, anonymous visit counts, GitHub hosting, links to each project's privacy page). It's linked from the footer on every page.
| File | What it is |
|---|---|
| `index.html` | The homepage, with the project cards. It has no JavaScript and loads nothing from other sites. |
| `about/index.html` | The About page (chillnookstudio.github.io/about/). Edited by the student on 2026-11-28 and ready to deploy. The "note from me" is in the student's own words. |
| `css/style.css` | Styles shared by both pages, including light and dark mode. |
| `avatar.jpg` | The studio avatar, 480×480. It's a square crop of the student's own drawing (the girl plus the "I STAN U" lettering; the signature is outside the crop), with all hidden photo data (EXIF) removed. It's shown as a rounded square, because a circle would clip the "I". It matches the GitHub org picture. |
| `favicon.svg` | Small moonlit-window tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |
| `robots.txt` | Tells search engines they're welcome, and where the sitemap is. **It covers every site under chillnookstudio.github.io**, because Google only reads the robots.txt at the top of an address. |
| `sitemap.xml` | A list of every page on the homepage, Feeling Compass, Piano Practice Coach and Mood K-Pop Mix, for Google Search Console. **When you add a project or page, add it here.** |

The full-size avatar for GitHub uploads (`chillnook-avatar-1024.png`) lives **outside** this folder in `../chillnook-home-originals/`, so it never gets published by accident.

## 2. Projects listed

**Adding a new project?** Follow `../workflows/new-studio-project.md` (it lives outside this repo, in the main Desktop/claude folder). It lists every place that has to change: the card, sitemap, privacy links, counter, ©, LICENSE and READMEs.
Live projects are grouped by **category** under "projects" (layout A, chosen by the student 2026-11-28):
- **wellness:** exhale (exhalebetween.com, which stays in its own repo, not moved) and Feeling Compass (chillnookstudio.github.io/feeling-compass/)

**Featured card:** exhale is shown first in wellness as a full-width **featured** card (`<li class="featured">`, styles at the end of `css/style.css`). It has a soft sky tint, a bigger icon, and the badge "★ its own little home", because it's the one project with its own domain and in-person outreach. On purpose, the wording does **not** say "main" or "top": the student wants every project to feel equally important, with exhale as its own thing within the studio. Its link is `https://exhalebetween.com/?ref=studio`, so exhale's own GoatCounter (exhalebetween.goatcounter.com) can show visits that came from the studio. exhale's service worker uses `ignoreSearch`, so the tag also works offline. To feature a different project, move `class="featured"` and the badge to that card's `<li>`.
- **fitness:** corely (chillnookstudio.github.io/corely/, launched 2026-12-06). A new category, shown between wellness and music. The card uses the `card-tagline` class for "core workouts, made gentle".
- **music:** Piano Practice Coach (chillnookstudio.github.io/piano-practice-coach/) and Mood K-Pop Mix (chillnookstudio.github.io/mood-kpop-mix/, launched 2026-11-29)

**Brewing in the nook** (coming soon, no links), each with a category tag:
- Dear Elsewhere 여기: writing (a placeholder category; the student may rename it)
- petalog: wellness (added 2026-11-29). It's the only card with a tagline ("bloom within"), shown under the title as `<p class="card-tagline">` (small italic, style in `css/style.css`). Other cards can use the same class if they ever get a tagline.

How to edit `index.html`:
- **Add a live project:** copy an `<li>` card into the right category's `<ul class="grid">`. Card titles are `<h4>`.
- **New category** (for example, academics, once something launches): copy a whole category block, meaning the `<h3 class="cat">` heading plus its `<ul>`, and change the name and `id`. Only show a category once it has a live project.
- **Brewing cards** are `<div>`s with `<span class="badge">coming soon</span>` plus `<span class="badge tag">category</span>`. When a project launches, move it up into its category and turn it into an `<a class="card">` link.
- If there are ever about 8 or more live projects, consider switching to filter buttons (layout B).

## 3. Privacy facts
- No cookies, trackers, or fonts from other sites. The only script is the anonymous GoatCounter visit counter (self-hosted; see Visit counter).
- A CSP meta tag on both pages blocks all scripts, inline styles and outside resources. Only this site's own stylesheet and images are allowed.
- The avatar has no EXIF or location data. It was checked after export.
- The homepage shows no personal name. The About page signs the note "— Olivia" and says "high school student in California." Both details already appear on exhalebetween.com/about, so nothing new is shared.

## Visit counter (GoatCounter)
- Anonymous visit counts, with no cookies and no personal data. Dashboard: https://chillnookstudio.goatcounter.com (one counter for the homepage, Feeling Compass, Piano Coach and Mood K-Pop Mix; exhale has its own).
- Files: `js/count.js` (GoatCounter's script, self-hosted, ISC license) and `js/count-setup.js` (our settings: "/about/index.html" and "/about/" count as one page; anything after "?" is dropped).
- The security lock (CSP) allows only `https://chillnookstudio.goatcounter.com` for this.
- To stop counting your own visits on a device, open the site with `#toggle-goatcounter` at the end of the address. Do it again to undo.
- Counting is switched off automatically on your own computer (localhost).

## 4. Deploy (GitHub Pages)
> ✅ **Live since 2026-11-28** at https://chillnookstudio.github.io/ (repo chillnookstudio/chillnookstudio.github.io, Pages from `main`, HTTPS on). The commands below are what was run.
>
> **To publish an update:** `git add -A && git commit -m "…" && git push` from this folder. It's live in about a minute; GitHub can show the old version for up to 10 minutes.

```sh
cd chillnook-home
git init -b main && git add . && git commit -m "Studio homepage"
gh repo create chillnookstudio/chillnookstudio.github.io --public --source=. --push
gh api -X POST repos/chillnookstudio/chillnookstudio.github.io/pages -f "source[branch]=main" -f "source[path]=/"
```
The site goes live at https://chillnookstudio.github.io/ after about 1 minute. It doesn't affect `/feeling-compass/`, because project sites keep their own paths.

**Org avatar (done by hand):** github.com → Your organizations → Chill Nook Studio → Settings → Profile picture → upload `chillnook-avatar-1024.png`.

## 5. Google Search Console
One **URL-prefix** property for `https://chillnookstudio.github.io/` covers the homepage, `/feeling-compass/`, `/piano-practice-coach/`, `/mood-kpop-mix/` and `/corely/`. (exhale has its own property for exhalebetween.com.)
- **Status:** the verification meta tag (`google-site-verification`) has been in `index.html` since 2026-11-28. **Never remove it**, or Google will un-verify the property.
- **After verifying:** Sitemaps → submit `sitemap.xml`. Then, under URL Inspection, request indexing for the homepage and each project page.

## Copyright
© 2026 Olivia · Chill Nook Studio. **All rights reserved.** See `LICENSE`.
- Every page footer shows the © line, linked to the studio homepage.
- The student chose this on purpose: no "ask to reuse" note and no open license. Don't add either unless they ask.

## 6. History
- 2026-11-28: first build. Pastel cards, dark mode, the student's drawing as the avatar, 3 live projects and 3 coming-soon teasers. Checked in headless Chrome in both light and dark mode.
- 2026-11-28: at the student's request, the avatar now shows the full drawing with the "I STAN U" lettering (it had been cropped to just the girl), and the frame changed from a circle to a rounded square. The student uploaded the full drawing as the GitHub org picture by hand, so the site and GitHub now match.
- 2026-11-28: Piano Practice Coach moved into the org; its card now links to chillnookstudio.github.io/piano-practice-coach/.
- 2026-11-28: added an About page (`about/`), linked from the homepage hero and footer. The CSS moved into the shared `css/style.css`, and the CSP was tightened (inline styles are no longer allowed). Both pages were checked in light and dark mode over a local server, and all files returned 200.
- 2026-11-28: About page edits from the student: a new "note from me" in their own words, a broader nook line ("a little corner that's just yours"), and a corrected art section (drawn digitally in Procreate; the girl holds a moon-and-star K-pop light stick, not headphones). The avatar alt text was fixed on both pages. "What every project promises" is unchanged.
- 2026-11-28: Wording now centers students without excluding anyone (student's choice). About tagline: "…for students, and anyone who needs them." Promise: "Made by a student, for students, and open to everyone." The homepage tagline and the search/preview descriptions on both pages match.
- 2026-11-28: The art section's stan line is back to "to be a big fan of them", and the closing line is now "So think of it as me cheering you on." (student's request).
- 2026-11-28: **Published** at the student's go. Checked live: all pages and the avatar return 200, the 3 project links work, and the new About wording shows. Added a `.gitignore` (.DS_Store).
- 2026-11-28: Added a studio-wide `robots.txt` and `sitemap.xml` (10 pages as of the privacy page; 13 as of 2026-11-29) to prepare for Google Search Console.
- 2026-11-28: The footer now reads "© 2026 Olivia · Chill Nook Studio. All rights reserved." on both pages. Added an all-rights-reserved `LICENSE` (the student's choice; no reuse note). The same © line and LICENSE were added to exhale, Feeling Compass and Piano Coach, and exhale's homepage now has a "made by Olivia · Chill Nook Studio" credit linking here.
- 2026-11-28: Added the studio-wide anonymous visit counter (GoatCounter, code `chillnookstudio`) to both pages. The CSP now allows our own scripts and only that counter. The same counter was added to Feeling Compass and Piano Coach.
- 2026-11-28: Added a privacy page (`privacy/`) at the student's request, linked from every footer and added to `sitemap.xml` (now 10 pages).
- 2026-11-28: Added the Google Search Console verification meta tag to `index.html`.
- 2026-11-28: README now points to the new-project checklist (`workflows/new-studio-project.md`).
- 2026-11-28: Live projects are now grouped by category (wellness, music), with small uppercase labels. Brewing cards got category tags (music, writing, academics). Card titles changed from h3 to h4 so the category labels can be the h3s. Checked in light and dark mode.
- 2026-11-29: **Mood K-Pop Mix launched.** Its card moved from "brewing in the nook" into **music** (now a live link to chillnookstudio.github.io/mood-kpop-mix/), with an updated description. Added its privacy page to `privacy/index.html` and 2 pages to `sitemap.xml` (now 12). Brewing now shows Dear Elsewhere 여기 and Cornell Note-Taker (Cornell later removed, 2026-12-08).
- 2026-11-29: **exhale featured.** At the student's request, exhale is now the first card in wellness. It spans the full row with a sky tint, a bigger icon, the badge "★ its own little home" and "Visit exhalebetween.com →". The badge first said "main project"; the student changed it so no other project looks less important. The link now has `?ref=studio` for exhale's counter. Feeling Compass, music and brewing are unchanged. Checked at desktop width, in light and dark mode, and for console errors.
- 2026-11-29: added Mood K-Pop Mix's new About page (`/mood-kpop-mix/about/`, a flip-through album) to `sitemap.xml` (now 13 pages).
- 2026-11-29: **petalog added to "brewing in the nook"** (wellness, coming soon). Same card style as the others, with a line-drawn flower icon on a lilac circle, a small italic tagline "bloom within" (new `.card-tagline` class; needed because the CSP blocks inline styles), and the full description. No other cards changed. No link, sitemap or privacy changes, since it isn't live yet. Checked at desktop width and in light and dark mode.
- 2026-11-29: shortened petalog's description at the student's request: "A garden that grows from your days. Check in, get a flower that matches your mood, and learn its real history. Each season, a new garden begins." Dropped "no sign-ups, no streaks" because the homepage header already says it and other cards don't repeat it.
- 2026-12-06: **corely launched** (its own repo, chillnookstudio/corely). Added a new **fitness** category between wellness and music with corely's card (rose icon with a core ring and sparkle, tagline "core workouts, made gentle"). It was never in brewing, so nothing moved. Added corely's privacy page (`/corely/#/privacy`) to `privacy/index.html` and `/corely/` to `sitemap.xml` (now 14 pages). No other cards changed.
- 2026-12-08: **Cornell Note-Taker removed** from "brewing in the nook" (homepage reset). Brewing now shows Dear Elsewhere 여기 and petalog.
