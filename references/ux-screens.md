# Cosmo UI screens

Designed screens live in `.cosmo/ui/`, one runnable HTML document per screen, listed in
`.cosmo/ui/screens.json`. Cosmo shows them on a canvas with thumbnails, opens them in the browser,
and can turn a screen into a task. UX flows are diagrams (kind `ux-flow`, see `diagram-format.md`)
in `ux/<journey>.cosmo.json` or `.cosmo/diagrams/`.

```
.cosmo/ui/screens.json       index of screens
.cosmo/ui/<name>.html        one complete HTML document per screen
```

## `screens.json`

A JSON array; add or replace your entries and keep the others:

```json
[{ "name": "checkout", "title": "Checkout", "prompt": "What the screen shows and does",
   "device": "desktop", "updated": 1765000000 }]
```

- `name`: kebab-case ASCII, the HTML file's stem (`checkout` → `checkout.html`).
- `device`: `desktop` (1280×800), `tablet` (834×1112) or `mobile` (390×844).
- `prompt`: one or two sentences about the screen's purpose; Cosmo uses it when revising.
- `updated`: Unix seconds; set it to now when you change the HTML (it refreshes the thumbnail).

## Screen HTML

- A complete document: `<!DOCTYPE html><html lang="…">…</html>`, self-contained.
- Tailwind from `https://cdn.tailwindcss.com` is allowed; no other external files. Icons and
  illustrations as inline SVG; images as `data:` URIs or CSS shapes.
- Design for the device size; realistic content in the workspace's language (real labels,
  plausible names, numbers and dates), never lorem ipsum.
- Small interactions (tabs, menus, a modal) in plain JavaScript inside the page; no frameworks.
- Accessible: semantic elements (`header`, `nav`, `main`, `button`, `label` + `input`), WCAG 2.2 AA
  contrast, visible focus styles, 44×44 px touch targets on mobile, text alternatives for
  meaningful images.
- Consistent across screens: the same colours, type scale, spacing and components. Put the shared
  values in the Tailwind config block at the top of each page (`tailwind.config = { theme: … }`)
  and keep it identical in every screen.
- Show the important states where they matter (empty, loading, error) as extra screens named
  `<name>-empty`, `<name>-error`.

## From existing code (cosmo-analyze)

Recreate the real screens faithfully: the same layout, sections, labels, fields, buttons, tables
and navigation the code renders, with the project's colours and fonts. Do not invent features the
code does not have. Link each screen node of the UX flow diagram to its component file in
`data.code`.
