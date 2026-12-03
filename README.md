# Rise and Roll

A five-page HTML/CSS website for Rise and Roll, an after-school enrichment program that brings a 6–8 week skating and STEM cohort to existing after-school sites.

- **Live site:** https://nrandal8-ui.github.io/Rise-and-Roll/
- **Repository:** https://github.com/nrandal8-ui/Rise-and-Roll
- **Release date:** December 2026

## Pages

- `index.html` (Home): what the program is, and paths to host or volunteer
- `about.html` (About): how a cohort runs
- `partners.html` (For Partners): what a site needs to host a cohort, plus FAQ
- `get-involved.html` (Get Involved): volunteer roles, sponsoring, and gear donations
- `contact.html` (Contact): email and links to the right page for each question

Files: the 5 HTML pages, one stylesheet (`styles.css`), an `images/` folder, and a `docs/` folder for evidence. No JavaScript.

## Evidence package

All evidence is in the [`docs/`](docs/) folder:

- **Planning:** planning package, content architecture, responsive wireframes and annotations, acceptance criteria
- **Build (Modules 2–6):** CSS architecture and responsive layout (`styles.css`, with comments explaining each decision), media accessibility checklist, accessibility audit and remediation log, metadata inventory
- **Release:** release plan, release sprint checklist

## Release evidence

- **Validation:** W3C Markup Validator on index.html and partners.html returned 0 errors. The warnings say `role="list"` is unnecessary; it's kept on purpose because Safari/VoiceOver drops list semantics when `list-style: none` is set. The W3C CSS Validator flags `container`, `@container`, and `container-type`. These are valid container queries the validator doesn't support yet.
- **Links:** all 5 nav links on every page and 5 content links work.
- **Responsive regression:** For Partners checked at 375, 768, and 1280 px and at 200% zoom. Cards go from 1 to 2 to 4 columns with no overlap or sideways scrolling.
- **Accessibility spot checks:** WAVE shows 0 errors on Home. Keyboard: skip link, visible focus, and FAQ open and close with Enter. Contrast checked with the WebAIM checker. Narrator sample on Home.
- **Performance:** PageSpeed Insights (mobile) scored Performance 87, Accessibility 100, Best Practices 96, and SEO 100. LCP 2.4 s, CLS 0.002.
- **Metadata:** opengraph.xyz shows the title, description, image, site name, and card type all present.
- **Compatibility:** tested in Microsoft Edge and Chrome on Windows. [Add Firefox and a phone if tested.] Container queries and subgrid are supported in all current major browsers. Browsers without subgrid get uneven but readable cards.

## Known limitations

- Total Blocking Time is 420 ms, caused by the third-party YouTube embed. The fix (a click-to-load thumbnail) is a new feature, so it's deferred.
- The social preview image is 1200×800 instead of the preferred 1200×630, so some platforms may crop it slightly.
- The video is a labeled practice example from wikiHow, not a Rise and Roll lesson.
- The volunteer and cohort request forms are on external sites and weren't audited.
- The logo and Home link are both links to Home (a standard pattern, kept by choice).
- Screen reader testing covered Narrator on one page only.

## Technical defense

**What I built.** A five-page static site for a mobile skating and STEM program, written in semantic HTML and one layered stylesheet with no JavaScript. The CSS uses design tokens, cascade layers, fluid spacing with `clamp()`, intrinsic grids, a container query, subgrid, responsive WebP images with `srcset`, and user-preference queries for reduced motion, higher contrast, and print.

**Why it fits the audience.** There are two audiences with one task each. Program directors need to decide whether to host, so For Partners puts space, group size, equipment, and an FAQ on one page that prints cleanly. Volunteers need to choose a role, so Get Involved lists roles, time commitment, and background-check and training details. Every page ends with the same two calls to action: host or volunteer.

**What I tested.** HTML and CSS validation, every nav link plus content links, responsive layouts at three widths plus 200% zoom, keyboard and focus, WAVE, color contrast, a screen reader sample, Lighthouse performance, and social metadata on the live URL.

**What I fixed.** I built the missing About and Contact pages that the nav already linked to. I raised the focus outline contrast (amber was 2.2:1 on white; I switched to navy on light backgrounds). I shortened the hero alt text, fixed the YouTube embed error with `referrerpolicy`, replaced placeholder text, made the site name consistent, and corrected the social metadata (the og:image URL, plus og:site_name and twitter:card).

**What remains limited.** The items listed under Known limitations above. None of them blocks a user from understanding the program or contacting it.
