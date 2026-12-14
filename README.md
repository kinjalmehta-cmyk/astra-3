# Astra — homepage

Static, dependency-free build of the Astra homepage: navigation, the animated
binary-landscape hero (DISCOVER → EXPLOIT → VALIDATE → FIX), the live product
dashboard with a guided Discover walkthrough, and the trust section.

Visual theme: royal blue hero (`#001687`) that continues behind the top of the
dashboard and dissolves into a white page through a pixel edge. The hero animation
(timeline, easing, motion) is unchanged from the previous build; only its colours
are themed via the `config` passed to `AstraHero.mount` in `js/main.js`.

## Run locally

Any static file server works, for example:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Page markup |
| `css/styles.css` | All styles: tokens, layout, responsive rules, intro and scroll motion |
| `js/astra-hero-animation.js` | The hero animation module (`AstraHero.mount`), implemented from `docs/astra-hero-animation.md` |
| `js/main.js` | Intro sequence, hero mount (theme in `HERO_THEME`), dashboard and stage-tab sync, stage caption, Discover walkthrough, navigation, scroll reveals |
| `assets/` | Self-hosted fonts, icons and images exported from the design |

## Hero animation

`AstraHero.mount({ canvas, host, area, avoid, observe, config, onStage })` returns a
controller with `play`, `pause`, `seek`, `goto`, `stageStart`, `update`,
`relayout` and `destroy`. See `docs/astra-hero-animation.md` for the full spec and
configuration. Tuning tip: in the browser console, `astraHero.seek(12.9)` freezes on a moment.

## Discover walkthrough

While the DISCOVER stage is active and at least 35% of the dashboard is on screen, a
focus frame lands on the "Still running" metric, a dashed arrow draws from a popup
to it, and the popup (`.walk__card` in `index.html`) explains what the discovery agent
is doing, with counters that roll up. It plays once per Discover activation (also
when the Discover tab is clicked) and leaves as soon as the stage moves on. If the
user arrives late in the stage (past 70%), it waits for the next loop.

Placement adapts to width: beside the metric, hanging past the dashboard's right
edge as in the design, when there is room; otherwise below the metric with the
arrow pointing up (tablet and mobile). Popup copy and the counters are placeholder
content, ready to be replaced.

## Notes

- The hero headline is set in Switzer Regular (400, letter-spacing -0.025em), tuned to
  match the Season Mix layout: same size, line height, line breaks and line widths.
- The design uses **Season Mix** (a commercial typeface) for other display text. It is
  referenced first in `--font-display`; if you have a web licence, add its
  `@font-face` and it will be picked up. Until then, Switzer Light is used.
- `prefers-reduced-motion` shows a still frame and disables the intro and reveal motion.
