# /ui-review — paste-ready prompt

*From the UI Kit for Builders by iScaleLabs · https://www.iscalelabs.com/iscalexchange*

Paste this into any AI tool together with a screenshot, URL, or component path of the screen you want reviewed.

```
Review this UI as a senior product designer who ships code. Input: the
attached screenshot / URL / component path.

Judge it against these standards, in this order: (1) one clear primary action
and hierarchy that survives the squint test; (2) a real design system — type
scale, 8px spacing rhythm, one gray scale + one accent, radius and shadow
scales, motion language — visible in the result; (3) states (loading,
empty, error), forms (labels, inline validation, focus), keyboard and focus
rings, WCAG AA contrast, mobile at 375px, reduced motion; (4) starter smells:
default shadcn, gradient hero, emoji feature cards, glass blobs, centered
everything, feature dumping, control overload (dozens of controls / tabs for
everything, no progressive disclosure), system default font stack, cards
inside cards with borders as the only structure, hand-typed hex and a dozen
colors, placeholder copy, one-off styles, more than one hero effect, linear
animation, missing states.

Output, and nothing else:
1. Verdict in one line: ship / revise / rework — and the single reason. No
   numeric score. If you cannot see the screen (text-only input), say so and
   judge only what the markup/CSS shows.
2. Top 5 fixes, ranked by visual impact. For each: the smell, why it hurts
   (one line), and the EXACT change. If you can read the repository, name the
   file path and the class/tokens/JSX to replace and what to replace them
   with, or a ready-to-paste snippet. If you only have a screenshot or URL,
   give precise visual and token changes (values, sizes, colors, spacing) and
   do not invent file paths or implementation details. Prefer changes to
   tokens and primitives over per-page patches. Smallest set of high-impact
   changes; do not propose a rewrite.
3. If there is no design system yet, fix #1 is: create it (globals.css tokens
   + DESIGN.md), and give the actual token values you'd set.
4. Three lines of what's already working, so it stays that way.
Do not add sections, effects, or copy the product didn't ask for.
```
