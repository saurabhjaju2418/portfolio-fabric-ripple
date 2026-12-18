# Saurabh Jaju — Fabric Ripple Portfolio

One static portfolio variant. No build step, no external libraries, fonts or images —
open `index.html` in a browser, or serve the folder with any static host.

## Concept: Fabric

Project work is presented as stitched fabric sheets on a woven background
(CSS repeating-gradient weave + dashed "stitched seam" borders).

- **Hover / move** across a sheet: a canvas ripple spreads from the pointer
  (concentric elliptical rings) and the sheet gently deforms in 3D
  (`rotateX`/`rotateY` toward the pointer, radial sheen following it).
- **Drag** a sheet: stronger ripples, the sheet stretches a little with the
  drag, then springs back on release. A drag over 8px does not trigger a click.
- **Click** (or Enter/Space when focused, or the "Open details" button):
  opens a detail dialog with status, description, tags and — only where one
  honestly exists — a live link. Closing returns to the exact scroll
  position and sheet you came from.
- `prefers-reduced-motion`: ripples, deformation and transitions are disabled.

## Content (honest status labels)

Saurabh Jaju, Senior Software Engineer at Emirates, Dubai — 10+ years,
Java / Spring / AI Agents / MCP.

| Sheet | Status | Link |
|---|---|---|
| Beacon | Live | https://beacon-ctm.pages.dev/ |
| VaultFind | Live | https://vaultfind.pages.dev/ |
| 330 LeetCode Solutions | Building | — |
| CodeWithJazz | Building | — |
| Airline Engineering at Emirates | Internal work | — |
| Glass UI Showcase | Local only | — |

Nothing unpublished is presented as shipped; sheets without a public link
say so in their detail dialog instead of showing a dead button.

## Language & theme

- **i18n:** English (default, never auto-switched from device locale),
  हिन्दी (Hindi), العربية (Arabic, full RTL via `dir="rtl"`).
  All UI strings and project sheets are translated. Choice persists in
  `localStorage` (`fabric-lang`).
- **Theme:** Dark / System / Day (light). System follows
  `prefers-color-scheme` live. Choice persists in `localStorage`
  (`fabric-theme`).

## The 10 UX rules, as applied

1. **Primary button, same place** — "View projects" fixed in the sticky
   header; dialog primary action always at the same end of the dialog footer.
2. **Labels above fields** — search and every form field.
3. **Errors explain the fix** — e.g. "That email looks incomplete. Check it
   has an @ and a domain, like name@example.com." (in all 3 languages).
4. **Scroll preserved on back** — closing a detail dialog restores the exact
   scroll position and focus to the sheet opened.
5. **Progress in multi-step flows** — contact form shows "Step 1 of 2" with a
   woven progress bar.
6. **Selected state ≠ colour alone** — language/theme/filter selections get
   a ✓, a thicker border and an underline, plus `aria-pressed`.
7. **Destructive apart from save/continue** — "Clear the whole form" sits in
   its own separated danger zone below the form.
8. **Empty state guides next step** — a no-match search explains what to try
   and offers "Show all projects".
9. **Disabled buttons explain why** — text beside Continue/Prepare states
   exactly what is missing, and confirms when ready.
10. **Readable line lengths** — body text capped at `68ch`.

Plus: 48px minimum touch targets, visible focus rings, keyboard-operable
sheets, responsive grid (single column on phones), and an honest contact
form — this static page has no server, so it prepares a copy-ready message
and sends nothing anywhere.

## Files

- `index.html` — the whole site (inline CSS/JS, zero dependencies)
- `README.md` — this file
