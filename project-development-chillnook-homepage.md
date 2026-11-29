# Chill Nook Studio homepage — build log
Track: project development · Verification tier: Full

## Summary
I built a one-page studio homepage for chillnookstudio.github.io. It has a pastel light theme and a dark theme, and the studio avatar is the student's own drawing. It links three live projects (Feeling Compass, exhale via its own domain, and Piano Practice Coach) and teases three coming-soon projects. Known gaps: the page isn't deployed yet (waiting on the student), I didn't take a phone-width screenshot (the layout is a responsive grid that stacks to one column), and the org avatar has to be uploaded by hand.

## Verification
- ✅ Rendered in headless Chrome in both light and dark mode. All cards, the avatar, and the footer look right.
- ✅ The avatar crop was checked by eye three times. The first pass left a blue sliver on the face edge and the second left yellow specks; the third is clean.
- ✅ EXIF check: 0 tags on both `avatar.jpg` and the 1024 PNG.
- ✅ Link targets match the live URLs in SESSION.md. exhale links to exhalebetween.com, and its repo was not touched.
- ✅ The CSP allows only inline styles and images from this site. The page has no scripts.
- ⬜ Phone test after deploy.

## Before → after
Before: chillnookstudio.github.io returned a 404 and the studio had no avatar. After: a homepage that's ready to deploy, plus a 1024px avatar ready to upload.
