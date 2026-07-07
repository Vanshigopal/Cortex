# Audit report — The AI Masterclass landing page

Automated responsiveness + accessibility audit via Playwright (Chromium), light color scheme.

**Result: ALL CHECKS PASS ✅**

## Contrast ratios (measured from actual rendered colors)

| Text element | Size/Weight | Ratio | Threshold | Status |
|---|---|---|---|---|
| hero body (ink-soft) on cream | 19.5px / 400 | 9.04:1 | 4.5:1 (body) | PASS |
| section body (ink-soft) on cream | 19.5px / 400 | 9.04:1 | 4.5:1 (body) | PASS |
| mono stat caption on white card | 10px / 400 | 9.73:1 | 4.5:1 (body) | PASS |
| mono path meta (ink-soft) | 11px / 400 | 9.73:1 | 4.5:1 (body) | PASS |
| mono footnote (ink-soft) on cream | 11px / 400 | 9.04:1 | 4.5:1 (body) | PASS |
| mono microtrust (ink-soft) on cream | 12px / 400 | 9.04:1 | 4.5:1 (body) | PASS |
| mono eyebrow (ink-soft) on cream-2 | 12px / 700 | 8.29:1 | 4.5:1 (body) | PASS |
| enroll card paragraph on violet | 15px / 400 | 4.57:1 | 4.5:1 (body) | PASS |
| enroll card heading on violet | 40px / 900 | 5.15:1 | 3:1 (large) | PASS |
| pill: All ages on amber | 11px / 700 | 10.22:1 | 4.5:1 (body) | PASS |
| pill: No experience on sky | 11px / 700 | 6.16:1 | 4.5:1 (body) | PASS |
| pill: 5 paths on violet | 11px / 700 | 5.15:1 | 4.5:1 (body) | PASS |
| pill: 10 projects on rose | 11px / 700 | 5.91:1 | 4.5:1 (body) | PASS |
| label: most courses on rose | 11px / 700 | 5.91:1 | 4.5:1 (body) | PASS |
| label: get here on emerald | 11px / 700 | 5.49:1 | 4.5:1 (body) | PASS |
| FAQ question on white card | 16px / 700 | 18.47:1 | 4.5:1 (body) | PASS |
| outcome title on white card | 14.5px / 700 | 18.47:1 | 4.5:1 (body) | PASS |
| outcome body (ink-soft) on white | 13px / 400 | 9.73:1 | 4.5:1 (body) | PASS |
| trio body (ink-soft) on white | 13.5px / 400 | 9.73:1 | 4.5:1 (body) | PASS |
| contrast row text on tinted card | 14px / 400 | 15.72:1 | 4.5:1 (body) | PASS |
| form error text (rose) on white | 10.5px / 400 | 4.67:1 | 4.5:1 (body) | PASS |
| form subtitle (ink-soft) on white | 13.5px / 400 | 9.73:1 | 4.5:1 (body) | PASS |
| form note (ink-soft) on white | 11px / 400 | 9.73:1 | 4.5:1 (body) | PASS |

## Live re-run status

_No automated defects at any of the six viewports — every check below passed on this run._

## Screenshots

- 320x720 (small Android): ![320](./320.png)
- 360x800 (common Android): ![360](./360.png)
- 390x844 (iPhone): ![390](./390.png)
- 768x1024 (tablet portrait): ![768](./768.png)
- 1024x768 (tablet landscape / small laptop): ![1024](./1024.png)
- 1440x900 (desktop): ![1440](./1440.png)

## Defects found & fixed

The first audit run against the original file surfaced 29 failures across the six viewports. Every fix below is additive (new media queries, `:focus-visible`, `prefers-reduced-motion`, ARIA/label attrs, scoped color) and preserves the neo-brutalist system — 2.5px borders, hard offset shadows, and the color tokens (only the two lightness nudges noted below). The re-run above confirms all are resolved.

| Viewport(s) | Element | Issue (measured) | Fix applied | Status |
|---|---|---|---|---|
| 320, 360 | .stats (4-up grid) → div.card.stat | document.scrollWidth 388 > viewport — "Prerequisites"/labels force the 4 columns wider than the page | Added @media(max-width:420px){.stats{grid-template-columns:repeat(2,1fr)}} — reflows to a 2×2 grid (~131px cells, well above readable floor) | ✅ fixed |
| 320, 360, 390 | input#in-name, #in-email, #in-note | tap target 42px tall < 44px minimum on touch viewports | Added min-height:44px to .field input,.field select | ✅ fixed |
| all | all interactive elements | no :focus-visible rule — keyboard focus had no guaranteed visible indicator | Added :focus-visible outline (3px solid --ink, offset) for buttons, nav links, [data-scroll], .qa, inputs/selects; buttons get an extra white+ink ring so focus shows on any background | ✅ fixed |
| 320 (global) | [data-scroll] nav/CTA anchors, .qa FAQ toggles | href-less <a> and <div> controls were not keyboard-focusable/operable | JS adds tabindex=0 + role, plus Enter/Space handlers; .qa gains role=button and aria-expanded state | ✅ fixed |
| all | @media prefers-reduced-motion | no reduced-motion block — transform/shadow transitions & smooth-scroll always on | Added @media(prefers-reduced-motion:reduce) neutralizing transitions/animations + scroll-behavior; JS scrollIntoView honors the preference | ✅ fixed |
| 320 (global) | #in-name, #in-email, #in-age, #in-track, #in-note | <label>s were siblings with no for/id association | Added for="…" to every label + autocomplete on name/email | ✅ fixed |
| all | pills (amber/sky/rose), .col labels (rose/emerald), "Start here" badge (amber) | white text on light accents 1.81–3.37:1 < 4.5:1 | Switched text to --ink on those accents (5.49–10.22:1); violet keeps #fff (5.15:1) | ✅ fixed |
| all | .enroll-card p (#e7e0ff on violet) | 4.05:1 < 4.5:1 | Nudged token lightness #e7e0ff → #F3EFFF (4.57:1) | ✅ fixed |
| all | .field .msg error text (--rose on white) | 3.12:1 < 4.5:1 | Scoped darker rose #D82E64 for error text (4.67:1); --rose token unchanged | ✅ fixed |
| all | decorative inline SVG icons | icons could be announced by screen readers with no accessible value | ico() now emits aria-hidden="true" focusable="false"; brand mark keeps its visible "The AI Masterclass" text name | ✅ fixed |

### Contrast token nudges (explicit)

Only two color values were changed, both minimal lightness nudges; no token was redesigned and no brand accent (`--amber/--sky/--rose/--emerald/--violet`) was altered for its fills, icons, stripes or shadows:

1. **Enroll-card paragraph** `#e7e0ff` → `#F3EFFF` on violet: 4.05:1 → **4.57:1** (clears AA body). Scoped to `.enroll-card p` only.
2. **Form error text** `--rose #FF4F87` → `#D82E64` on white: 3.12:1 → **4.67:1** (clears AA body). Scoped to `.field .msg` only; the `--rose` token itself is unchanged.

The failing **badge/label/pill text on solid accents** was fixed *without* touching any token: text switched from `#fff` to `--ink` on the light-ish accents (amber/sky/rose/emerald), which is already the design's idiom (amber buttons use ink text). Ink-on-accent measures 5.49–10.22:1 vs the 3.00–3.37:1 white had. Violet keeps white text (5.15:1, passes).

## Human spot-check list (automation can't confirm these)

- **Web fonts:** this audit ran offline, so Fraunces/Space Grotesk/Plus Jakarta/Space Mono fell back to system fonts. On a real device confirm Fraunces loads and its 900-weight display headings render at the intended weight (iOS Safari in particular renders Fraunces opsz differently) and that no heading reflows/overflows once the true metrics apply.
- **Real-thumb tap comfort:** automation only checks the 44px box; verify the nav "Enroll" button, FAQ rows, and form fields feel comfortable to a real thumb at 320–390 and that adjacent targets are not accidentally tappable.
- **Focus-ring aesthetics:** the keyboard focus outline passes contrast, but eyeball it on the violet enroll button and the amber CTAs to confirm the ring reads clearly and does not clash with the offset shadow.
- **Scroll feel:** confirm smooth-scroll from nav links lands section headings just below the sticky nav (scroll-margin-top), and that toggling OS "reduce motion" actually removes the smooth scroll and card transitions.
- **Screen-reader pass:** run VoiceOver/TalkBack once — verify the form labels are announced with their fields, the FAQ toggles announce expanded/collapsed, and the decorative icons stay silent.
- **Color on real panels:** verify the amber/sky/rose pills with dark text and the lightened enroll paragraph look intentional (not washed out) on an actual OLED/LCD in daylight; contrast math passes but perceived legibility is worth a human glance.
- **Grain overlay:** the fixed noise overlay (body::after) is invisible to automation; confirm it does not intercept taps or muddy text on a real display.

