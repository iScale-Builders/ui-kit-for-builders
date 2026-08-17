# UI Kit for Builders — Curated Repos

*By iScaleLabs · https://www.iscalelabs.com/iscalexchange*

The short list. Every repo below was opened and its license read on
2026-08-17 (GitHub API + LICENSE file). Each entry: what it is · license ·
one line on using it so it doesn't look default · what not to do. Nothing
here is required — the rulebook works with what your repo already has.

## Foundations

**Tailwind CSS v4** — https://github.com/tailwindlabs/tailwindcss · MIT
Utility-first CSS with design tokens in a `@theme` block.
*Use it well:* put your scale (colors, radius, shadows, spacing steps, fonts)
in `@theme` / CSS variables and compose those; utilities express tokens, they
don't invent numbers.
*Don't:* use the default type sizes as your hierarchy, or `text-[#hex]` /
`p-[13px]` arbitrary values in components.

**shadcn/ui** — https://github.com/shadcn-ui/ui · MIT
Accessible, copy-into-your-repo components on Radix + Tailwind. You own the code.
*Use it well:* theme it before the first screen — font, radius, palette,
shadows in `globals.css` — then extend the primitives with `cva` variants.
*Don't:* ship the neutral defaults. Untouched shadcn is the most recognizable
starter look on the internet.

**Radix Primitives** — https://github.com/radix-ui/primitives · MIT
Unstyled, accessible behavior (dialog, popover, menu, tabs…). What shadcn wraps.
*Use it well:* reach for it directly when you need a component shadcn doesn't
ship; keep keyboard and focus behavior, style everything else.
*Don't:* re-implement dialogs, menus, or comboboxes by hand.

**Radix Colors** — https://github.com/radix-ui/colors · MIT
12-step color scales with matched dark variants and defined roles per step.
*Use it well:* one gray scale + one accent scale; steps 1–2 backgrounds, 3–5
interactive, 6–8 borders, 9–10 solid accent, 11–12 text. Semantic scales muted.
*Don't:* pick hexes by eye, or use more than one saturated scale per screen.

**Open Props** — https://github.com/argyleink/open-props · MIT
Ready-made CSS variables for sizes, radii, shadows, easings, fluid type.
*Use it well:* borrow the shape of its scales (or the variables themselves) when
a repo has no scale; spacing `--size-*`, radius `--radius-*`, `--ease-*`.
*Don't:* mix Open Props scales with a second ad-hoc scale in the same repo.

## Motion

**Motion** (formerly framer-motion) — https://github.com/motiondivision/motion · MIT
Declarative animation for React and JS: springs, `AnimatePresence`, `layout`.
*Use it well:* ease-out for arrivals, shorter ease-in for exits, springs for
things the user grabs; stagger lists 40–80ms; respect reduced motion.
*Don't:* install both `motion` and `framer-motion`, or animate anything
linearly.

**Lenis** — https://github.com/darkroomengineering/lenis · MIT
Smooth scroll for scroll-driven marketing pages.
*Use it well:* only when scroll choreography is the design; sync effects to
its progress, keep native scroll feel.
*Don't:* add it to an app. Dashboards and forms use native scroll.

## Icons

**Lucide** — https://github.com/lucide-icons/lucide · ISC
Consistent stroke icons; `lucide-react` is what shadcn uses.
*Use it well:* one size per context (16 inline, 20 in buttons, 24 in nav), one
stroke width, muted color; `aria-label` on icon-only buttons.
*Don't:* mix icon families, or use emoji as icons.

## Tasteful accents (pick 1–2 components, ever)

**Magic UI** — https://github.com/magicuidesign/magicui · MIT
Animated components and effects for React/Tailwind/Motion, copy-paste style.
*Use it well:* one or two pieces for the memorable moment (a hero treatment, a
number ticker), restyled to your tokens.
*Don't:* build a page out of them. A page of animated accents is the new
starter look.

**Note on Origin UI:** the former `origin-space/originui` repo now redirects to
`cosscom/coss` (coss ui, the Cal.com design system), licensed **AGPL-3.0** at
the repo root as of 2026-08-17. Read that license before copying its
components into a closed-source product; for most builders, Magic UI (MIT) or
your own extended shadcn primitives are the safer accent path.

## 3D (only when the rulebook says it's warranted)

**three.js** — https://github.com/mrdoob/three.js · MIT
The 3D foundation.
*Use it well:* pin the revision (no semver), upgrade with the migration guide,
check peer ranges of everything downstream.
*Don't:* ship anything from `examples/` media (textures, models, audio) — the
code is MIT, that media isn't licensed for you. Don't use raw three.js in a
React repo; use R3F.

**React Three Fiber** — https://github.com/pmndrs/react-three-fiber · MIT
React renderer for three.js.
*Use it well:* client-only `<Canvas>` (`dynamic`/`lazy` + `Suspense`), mounted
after first paint; motion in `useFrame` with damping, never React state per
frame; text stays DOM.
*Don't:* server-render the canvas, or block the main thread with per-frame
raycasting/physics.

**drei** — https://github.com/pmndrs/drei · MIT
Helpers: `Environment`, `ContactShadows`, `Float`, `MeshTransmissionMaterial`,
`Html`, `Instances`.
*Use it well:* grounding (`ContactShadows`), lighting first, one material
centerpiece; `Html` for labels attached to meshes.
*Don't:* rely on `Environment` presets in production — they fetch HDRIs from a
CDN at runtime; self-host license-checked HDRIs. Don't add every helper
because it exists.

**@react-three/postprocessing** — https://github.com/pmndrs/react-postprocessing · MIT
Declarative post effects for R3F (WebGL path).
*Use it well:* one effect at a time — bloom → depth of field → subtle chromatic
aberration — and stop when it looks expensive, not filtered.
*Don't:* mix it with `three/webgpu` (that path uses the TSL node post stack
only). Don't stack five effects.

**postprocessing** (the underlying library) — https://github.com/pmndrs/postprocessing · **Zlib**
What `@react-three/postprocessing` wraps.
*Use it well:* keep its copyright/license notice in your third-party notices;
respect its `three` peer range when bumping three.
*Don't:* assume MIT. It isn't.

**glTF-Transform** — https://github.com/donmccurdy/glTF-Transform · MIT
SDK + CLI to optimize glTF/GLB (draco/meshopt, texture compression, cleanup).
*Use it well:* `gltf-transform optimize` every model before it ships; hero
model < 2 MB after compression; self-host pinned decoders.
*Don't:* drop a 50 MB download into `public/`, or use unversioned decoder CDNs.

## Fonts

**Geist** — https://github.com/vercel/geist-font · OFL-1.1
**Inter** — https://github.com/rsms/inter · OFL-1.1
The two safe UI faces. Variable, self-host via `next/font`, two weights.
*Use it well:* pick one; set it once in `globals.css`; pair with a display face
only on marketing surfaces.
*Don't:* leave the system font stack as the design, or use five weights.

## Tools

**tweakcn** — https://github.com/jnsahaj/tweakcn · Apache-2.0
Visual theme editor for shadcn/ui; exports the CSS variables.
*Use it well:* dial in palette/radius/shadows, export, paste into
`globals.css`, then hand-tune to the gray + accent scale rule.
*Don't:* treat a preset as finished — a preset is another default.

**shadcn Themes** — https://ui.shadcn.com/themes
The official theme picker/generator.
*Use it well:* as a starting point for the variable block; then set your own
accent scale and font.
*Don't:* pick "Zinc" and move on.

**Front-End Checklist** — https://github.com/thedaviddias/Front-End-Checklist · MIT (per its README)
The practical pre-launch checklist: head/meta, accessibility, performance,
responsive, SEO, security. Actively maintained; ships an AI-agent-friendly setup.
*Use it well:* run it once before a public launch, after the rulebook's own
per-screen floor has passed. Have your AI go through it and fix, not report.
*Don't:* run it instead of designing — it catches omissions, not taste.

## Images at scale (optional)

**ReadyPixl** — https://readypixl.com · free
Bulk image processing in the browser: resize, background removal, convert, in
one pass. From iScaleLabs.
*Use it well:* when a product ships dozens of images and you need them sized
and clean before they hit `next/image`.
*Don't:* use it instead of `next/image` optimization at request time.

## Not for this

- **Template packs and "premium UI kits"** — you'll fight the look forever and
  it will still read as a template.
- **Bootstrap** — its defaults are the most recognizable defaults there are.
- **"awesome-ui" / "awesome-design" dumps** — uncurated, mixed licenses,
  much of it unmaintained; you get more noise than signal.
- **Spline as a production 3D pipeline** — closed editor, hard to optimize;
  fine for a mockup.
- **Restricted-license shader/effect libraries** (non-commercial, copyleft,
  Commons Clause) inside a shipped product — study freely, ship only
  permissive code you've verified.

---

Verification method: GitHub REST API `license.spdx_id` plus a read of the
LICENSE file where the API reports `NOASSERTION` (Lucide → ISC). Redirects
followed (Origin UI → coss). Re-verify before relying on any entry.

*UI Kit for Builders © 2026 iScaleLabs · MIT · https://www.iscalelabs.com/iscalexchange*
