# DESIGN.md — <product name>

<!-- Copy this file to your repo root as DESIGN.md. Fill every line with a real
decision. Your AI reads this before touching UI; it wins over the AI's
instincts. Delete these comments when done. Keep it to one page. -->

## Purpose (three lines)
- **Who uses this:** <role, context, device — e.g. "ops managers, desk, daily">
- **The one job of the main surface:** <e.g. "see today's failed orders and retry them">
- **Primary action:** <the single most important button — e.g. "Retry selected">

## Type
- **UI face:** <Geist | Inter | your font> · weights in use: <400/500>
- **Display face (marketing only):** <none | font>
- **Scale (px):** <app: 12 / 14 / 16 / 20 / 24 / 32 / 40> · body <15|16>px · line-height 1.5 body / 1.15 display
- **Letter-spacing on display:** <-0.01em>

## Spacing
- 4px grid, 8px increments. Major steps: 16 / 24 / 32 / 48 / 64 / 96
- Card padding: <24px> · grid gap: <16px> · section spacing: <48|64px>
- Density: <tight | comfortable> — never mixed in one view

## Color (one gray scale + one accent scale — Radix step → role, mapped onto the repo's existing variables)
- **Gray scale:** <e.g. `slate`> — 1–2 backgrounds · 3–5 interactive · 6–8 borders · 11–12 text
- **Accent scale:** <e.g. `indigo`> — 9–10 solid (primary action ONLY) · 11 accent text
- **Semantic (muted, meaning only):** success <green> · warning <amber> · danger <red>
- **Dark mode:** designed — page <gray-1> → surface <gray-2> → raised <gray-3>; accent desaturated one step; borders over shadows
- **Contrast floor:** body 4.5:1 · large + UI 3:1

## Shape + elevation
- **Radius base:** <6px> → sm <4> · md <6> · lg <10> · full. Buttons and inputs share md.
- **Shadows:** sm / md / lg at <4–12%> opacity, tinted <toward gray-12>; cards use border, popovers/dialogs use shadow

## Motion
- Durations: 120ms micro · 200ms default · 320ms large surfaces
- Easing: arrive `cubic-bezier(0.2, 0.8, 0.2, 1)` · leave faster ease-in · grabbed = spring — Motion: `{ type: "spring", stiffness: 400, damping: 34 }`
- Reduced motion: transforms + auto-motion off, fades stay
- List stagger: <60ms>

## Primitives (locked — variants via cva; no one-off styles)
Button (primary / secondary / ghost / destructive × sm / md / lg) · Input + label + help/error · Select · Checkbox/Switch · Card · Badge · Dialog · Sheet · Menu · Tooltip · Toast · Table row · Tabs · Empty state · Skeleton
- **Signature component:** <the one that repeats everywhere — usually the primary button — describe its look in one line>

## The one memorable moment
<one sentence a visitor could say — e.g. "the dashboard's numbers roll up when the page loads, and that's it">

## Where tokens live
`app/globals.css` → `@theme` + `:root` / `.dark` blocks (shadcn variables included). This file is the human-readable summary of those values.
