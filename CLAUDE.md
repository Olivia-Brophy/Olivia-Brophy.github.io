# Portfolio site – rules for Claude

Personal portfolio for Olivia Brophy (junior full-stack developer), hosted on GitHub Pages from `main` (repo `Olivia-Brophy.github.io`).

## Tech
- Plain semantic HTML and CSS. No framework, no build step.
- Minimal JavaScript only if strictly needed (currently only `script.js`: screenshot carousel, active menu link, fade-in on scroll).
- English content.
- Files: `index.html` (home: intro, experience, projects, contact), `about.html` (personal about page), `how-i-built-this.html` (build write-up, reached via a quiet text link under the hero buttons, not the menu), `styles.css` (tokens + all styles), `script.js` (carousel, menu highlight, fade-in), `assets/` (icons: `favicon.png` cream and `favicon2.png` periwinkle are Olivia's originals; the pages link `favicon-square.png`, a padded square copy of the light one, and `apple-touch-icon.png`, 180px on cream; `logo.png` is the brackets-and-squiggle mark cut out of `favicon2.png`, shown alone top left in the header instead of the name (alt text "Olivia Brophy, home"), a little taller than the menu text (1.5rem); plus `media/`).

## Quality
- WCAG 2.2 AA: proper landmarks, logical heading order (one h1 → h2 per section → h3), skip link, visible `:focus-visible` states, AA contrast, meaningful alt text.
- Fast: no unnecessary dependencies, optimized images (WebP/AVIF, explicit width/height, `loading="lazy"` below the fold). Target 100 in Lighthouse for Performance and Accessibility.
- Responsive and comfortable on mobile.
- Respect `prefers-reduced-motion`.

## Design: modern, upbeat and lively
Confident and playful without being cute. Uses the full width of the screen.
- Typography: Instrument Sans (Google Fonts, `display=swap`, weights 400–700) for everything. Big, bold, tightly tracked headings; hierarchy from weight and size. Paragraphs capped at about 65ch (`--measure`).
- Colours only through the CSS custom properties in `styles.css`:
  - `--bg` near white (not sandy), `--surface` white cards, `--surface-alt` mint tint (lightbox and hover backgrounds), `--text` ink.
  - `--accent-bright` is the fresh mint Olivia likes (primary button fill, Contact band, outline button hover fill, and the underline on the nav Contact link, nav hover and "View code on GitHub"). It's too light for text on white, so those links and the outline button use ink text with the mint as underline or fill; `--on-accent-bright` is ink text on it. `--accent` is a darker green kept only where text must be green (field labels, regular text links, focus rings). Avoid earthy, muted greens.
  - `--pop-coral`, `--pop-sun`, `--pop-mint` are bright, almost neon decorative pops (progress bar, the coral line above each experience entry, photo offsets). Text on them uses `--on-pop`.
  - `--neon-green` is the big tech stack words, shown at 70% so they look soft and see-through. Olivia chose this knowing it drops them below the 3:1 large-text contrast minimum (the only deliberate exception on the site); don't make them fainter, and never use this green for body-size text. No box or panel around the tech stack. A navy/cream/pastel palette and a navy tech stack panel were tried and rejected.
- No pill labels or chips around text (degree, tech stack, status): keep those as plain text. No section numbers, no boxes around the experience entries.
  - Dark mode via `prefers-color-scheme`: deep green-ink background, lighter green accent.
  - Check contrast ratios whenever a colour changes.
- Shapes: generous radii (`--radius`, pill buttons), subtle borders, flat colour shapes. No gradients.
- Layout: full-width container (`--page-max` 90rem, fluid `--gutter`), neutral sections split by a hairline aligned with the content, with a bright green `.band-accent` for Contact. Projects are wide cards in two equal columns from 960px: the left `.project-side` holds the fanned screenshot stack with `dl.project-facts` below it (no box: the tech stack as a `ul.tech-list` of big `--neon-green` words, no chips or separators, and GitHub links as a big `a.project-link` "View code on GitHub ↗"); the title (ink, like other headings; an orange title was tried and dropped), meta and story fields sit on the right. On mobile it's one column: title, meta, screenshots, story fields, then tech stack and link. The Contact band lists its links as plain text, no boxes.
- The photo sits on a soft coral offset disc (`--pop-coral-soft`) that glides slowly on hover (`--duration-soft`, `--ease-soft`).
- Motion: hover lifts, hero entrance, fade-in on scroll (IntersectionObserver in `script.js`, `.reveal`/`.is-visible`; the project tech stack and link fade in more slowly), progress bar. All motion sits inside `prefers-reduced-motion: no-preference`; scroll effects are `@supports`-guarded.
- Header is sticky with a translucent blurred background; the menu highlights the section in view.

## Content conventions
- Unfilled text is written as plain `[bracketed]` text, no highlight (the yellow boxes were hard to read). Unfilled media uses `div.ph`, which renders a "TO FILL" box.
- Project fields, in order: Problem, My role, Technical decision, Result, Tech stack, Media, Link.
- About page (menu label "About me"; text is Olivia's own wording, change only typos): arch portrait on a tilted coral block beside three large intro paragraphs, a tilted film photo pair plus a coding photo beside "How I got here", a big statement line in "What I care about in my work", and "What I get up to, outside of work" with its text on the left and a scattered photo collage on the right (tilted tiles on pop-colour offsets that straighten on hover; the big group photo sits behind the others and stays there on hover). Photos are `assets/media/about-*.webp`, converted from the originals in `assets/media/about-me-photos/`.
- Project order: Kanalvælger, Refugee Camp Management (Netlight + UNHCR), Chirp, X9 Traffic Reports, Interactive Map of Denmark, Markerless Pose Estimation.
- Project media: a `.gallery` stack (best screenshot first; `*-sm.webp` 960px for the first three, full 1920px `*.webp` in the `<dialog>` carousel). Each stack sets its front image's ratio as an inline `--ratio` and stays a fanned stack at that ratio on every screen size (phone screenshots in a narrower stack); it fans out further on hover and opens the carousel. No "See all screenshots" button or screenshot-count label: the stack itself is the button (its `aria-label` names it). Source screenshots live in `../PROJECTS/<repo>/SCREENSHOTS`.

## Rules
- Don't add features, sections or libraries that weren't asked for.
- Briefly explain each file you create or change.
