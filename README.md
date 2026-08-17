# UI Kit for Builders — by iScaleLabs

**Version 1.1 · 2026-08-17** · repo: https://github.com/iScale-Builders/ui-kit-for-builders · listing + feedback: https://www.iscalelabs.com/iscalexchange/projects/ui-kit-for-builders

### A drop-in design rulebook for people who already build apps with AI

You ship real software with Claude Code, Codex, Cursor, Gemini CLI, Copilot,
Windsurf, or whatever you use. The code works. The UI looks like every other
AI-generated app — default shadcn, a gradient hero, three cards with emoji,
no empty states. That's not a taste problem. It's a missing design system:
nobody told the model what "good" is in your repo, so it reached for defaults.

This kit is that instruction: a rulebook your AI tool loads at the start of
every session (plus a design-system template, a review prompt, and a
license-checked repo list) that makes it design first — tokens before components, one primary
action per screen, real states, real motion, a self-review before "done."
Tool-agnostic. The doctrine is framework-agnostic; the concrete defaults are
React / Tailwind / shadcn — on another stack, apply the same rules with your
stack's equivalents (tokens file, component variants, build check).

## How to use it (3 steps)

1. **Copy the kit's files into your repo root** — the rulebook is already
   there under every filename AI tools look for, same body in each:
   `AGENTS.md` (Codex, Cursor, most tools) · `CLAUDE.md` (Claude) · `GEMINI.md`
   (Gemini CLI) · `.github/copilot-instructions.md` (Copilot) ·
   `.windsurf/rules/ui-kit-for-builders.md` (Windsurf) — plus
   `DESIGN.template.md`. Keep the ones your team uses; delete the rest if you
   like. Already have an instructions file? Paste the rulebook into it under a
   `## UI Kit` heading.

2. **Open the repo in your AI tool as usual.** No install, no dependency. If a
   tool doesn't seem to be following it, say: "read `AGENTS.md` first."

3. **Then either:**
   - start a task ("build the billing settings page"), and watch it create
     `DESIGN.md` + tokens before the first component — or
   - run `/ui-review` on your worst screen: paste `UI-REVIEW-PROMPT.md` (or
     type `/ui-review` in a repo that has the kit) with a screenshot or URL,
     and get a verdict plus the top-5 fixes with exact code changes.

## What's inside

- `AGENTS.md` — the rulebook (≈500 lines): who you're helping, design system
  first, the banned list with fixes, the per-screen UX floor, motion + effects
  doctrine (including when 3D is and isn't warranted), the stack and when to
  use what, the build order, self-review, `/ui-review`, glossary.
- `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`,
  `.windsurf/rules/ui-kit-for-builders.md` — the same rules under the filenames
  the other tools look for (identical bodies).
- `DESIGN.template.md` — the one-page design-system file your AI fills in on
  its first UI turn (copy to `DESIGN.md`); every later screen obeys it.
- `UI-REVIEW-PROMPT.md` — the standalone review prompt, paste-ready.
- `REPOS.md` — the curated open-source list, each with license, how to use it
  so it doesn't look default, and what not to do. Every entry verified.
- `VERSION.txt`, `LICENSE` (MIT).

## What it changes

- **Tokens before components.** First UI turn in a repo creates `DESIGN.md`
  and the token block in `globals.css`: type scale, 8px rhythm, one gray
  scale + one accent, radius/shadow scales, motion language, locked
  primitives. Everything after composes those.
- **shadcn is always themed.** Font, radius, palette, shadows set before the
  first screen. Neutral defaults never ship.
- **Every screen has one primary action** and survives the squint test.
- **Every data view has loading, empty, and error states.** Forms have labels,
  inline validation, focus. Keyboard works. Contrast is AA. Reduced motion is
  honored. Console is clean. Meta is unique.
- **One memorable moment, then restraint.** Spring/ease-out motion, micro-
  interactions everywhere, one hero effect at most, 3D only where it's earned.
- **A self-review before "done"** — 3-second test, squint test, starter-smell
  list, verification checklist, live URL — and a terse report of what changed.

## Works with

Claude (Cowork / Claude Code), Codex, Cursor, Gemini CLI, GitHub Copilot,
Windsurf, and any tool that reads `AGENTS.md`. The kit is for everybody.

## Contribute or fork

MIT. Fork it, tighten it to your house style, keep the parts that help.
If you find a rule that produced worse UI in practice, that's the most useful
feedback there is.

---

Made by the **iScaleLabs** community · Free & open source (MIT) ·
Feedback and what you built with it: https://www.iscalelabs.com/iscalexchange
