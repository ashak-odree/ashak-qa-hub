# Explore QA Study — QA Knowledge Hub

The landing page for a set of self-hosted QA reference sites. One page, three doors: pick a
subject and it opens the full knowledge base for it.

**Live page:** https://ashak-odree.github.io/ashak-qa-hub/

[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f)](https://ashak-odree.github.io/ashak-qa-hub/)
![Build](https://img.shields.io/badge/build-none%20required-blue)
![Dependencies](https://img.shields.io/badge/dependencies-0-blue)

---

## What it links to

| Card | Subject | Knowledge base |
| --- | --- | --- |
| **QA Methodologies** | Manual functional testing foundations, processes, test documentation, defect reporting and tracking | [qa-methodology](https://github.com/ashak-odree/qa-methodology) |
| **Mobile Application Testing** | Mobile testing CoE material — Android and iOS devices, platforms, tooling and app-specific checks | [coe-mobile-testing](https://github.com/ashak-odree/coe-mobile-testing) |
| **Web Testing Checklist** | A structured, component-by-component checklist for testing web applications end to end | [web-testing-checklist](https://github.com/ashak-odree/web-testing-checklist) |

Each card opens the deployed site for that subject in a new tab. The three sites are separate
static builds; this repository holds only the page that points at them.

---

## Design

A single self-contained `index.html` — no framework, no build step, no dependencies, no network
requests. Everything is inline: styles, the SVG card and social icons, and the layout.

- **Dark, high-contrast theme** built on a green accent ramp (`#4ade80 → #22e6a4 → #a3e635`), all
  colours defined as CSS custom properties on `:root`, so re-theming is a matter of editing seven
  variables.
- **Three-card grid** with a lift-on-hover treatment: a gradient top rule wipes in, the card raises,
  and the call-to-action arrow slides. Cards respond to `:focus-visible` exactly as they do to
  `:hover`, so keyboard navigation gets the same affordance as the mouse.
- **Ambient geometry** — floating outlined shapes behind the hero and in the footer, purely
  decorative and marked `aria-hidden`.
- **Footer** with name, role, and a row of social and portfolio links.

### Accessibility and responsiveness

- Every icon is `aria-hidden`; every link carries an `aria-label` and `title`, and the social row is
  a labelled `<nav>`.
- External links use `rel="noopener noreferrer"`.
- Fluid type via `clamp()`; the card grid collapses to a single column at 900 px, with tighter
  padding under 520 px.
- All animation is disabled under `prefers-reduced-motion: reduce`.

---

## Structure

```
.
├── index.html      The entire page — markup, styles and icons
├── .nojekyll       Serve the file as-is on GitHub Pages
└── README.md
```

---

## Local use and editing

Open `index.html` in any browser — nothing to install or serve.

- **Change where a card points:** edit the `href` on that card's `<a class="btn">`.
- **Change the palette:** edit the custom properties in the `:root` block.
- **Add a fourth card:** copy one `<a class="btn">` block; the grid is
  `repeat(3, minmax(0,1fr))`, so update that rule to match the new count.

---

## Related repositories

- [qa-methodology](https://github.com/ashak-odree/qa-methodology) — manual functional testing methodology
- [web-testing-checklist](https://github.com/ashak-odree/web-testing-checklist) — web testing Center of Excellence knowledge base
- [coe-mobile-testing](https://github.com/ashak-odree/coe-mobile-testing) — mobile testing Center of Excellence knowledge base

---

## Notice

Personal, non-commercial study material. Content rights for the linked knowledge bases remain with
their original authors.

Built and maintained by [@ashak-odree](https://github.com/ashak-odree) — Software QA Engineer.
