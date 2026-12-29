# Brand Design System Template

A self-contained, single-file HTML template for creating a brand design system document. Designed to be filled in by an AI assistant and reviewed in the browser — no build tools, no dependencies, no accounts required.

## Files

| File | What it is |
|------|-----------|
| `brand_design_system_template.html` | The brand-neutral template. Placeholder copy, neutral tokens, and a labeled UI component gallery styled with system colors so it inherits whatever tokens you set. |
| `examples/machinations.html` | A fully worked example: the template filled in for **Machinations**, a fictional strategy board game (pastoral Ghibli-style palette, Cinzel/Nunito type, in-character copy). Shows what every section — including the component gallery — looks like after an AI applies a real brand. Component IDs are identical to the template's, demonstrating the "content changes, IDs don't" rule. |
| `examples/machinations-ai-guide.md` | The Markdown guide exported from section 15 of the Machinations example. This is what you hand to an AI tool. |

## Intended workflow

1. **Give an AI a brand description.** Ask it to fill in a copy of `brand_design_system_template.html`.
2. **The AI edits the file** in two parts: it sets design tokens (colors, fonts, spacing) in one block, then fills in content (copy, rules, examples) throughout the document.
3. **Open the file in a browser.** Color swatches, type scale, spacing bars, and motion demos all reflect the AI's token choices immediately.
4. **Review and iterate.** Edit anything directly in the browser, then download a new copy to share or continue working from.

Once the brand is in place, the file doubles as a **design review surface**: the human suggests a design idea, the AI applies it to the file as a demonstration, and the human reviews the component gallery (section 10) in the browser — naming exact elements by their visible ID chips to request further changes. See `examples/machinations.html` for what a finished pass looks like.

## Component gallery and element IDs (section 10)

Section 10 is a labeled component gallery — the shared vocabulary between a human reviewer and an AI editor. It covers buttons, form controls, cards and stat tiles, alerts and banners, badges/chips/tags, tables and lists, accordions, navigation (navbar, tabs, breadcrumb, pagination, side menu), overlays (modals, drawer, toasts, tooltip, popover), progress/feedback (progress, meter, spinner, skeleton, empty state), and game HUD pieces (resources, turn indicator, player status, score).

**The review loop:**

1. The human describes a design idea ("what if primary actions were gold?").
2. The AI applies it to this file; the human opens or refreshes it in a browser.
3. Every component carries a small dark **ID chip** (`btn-primary`, `modal-confirm`, `toast-error`) rendered from its `id` attribute.
4. The human names exactly what should change next: "keep `btn-primary`, but `btn-danger` needs more contrast, and `modal-confirm`'s footer feels cramped."

**Conventions (AI editors must preserve these):**

- IDs are a stable API. Never rename or remove one unless asked — including when filling in the template for a brand. The Machinations example keeps every template ID; only copy and CSS differ.
- Naming: `component-variant[-state]` in kebab-case — `btn-primary-hover`, `input-text-error`, `toast-success`.
- Every component sits in a `<div class="spec">` wrapper; the component root carries the `id`. The chip renders automatically on load — never write chips by hand.
- Forced state demos use the classes `.is-hover`, `.is-focus`, and `.is-open` so hover/focus/open states are visible without interaction.
- Stateful components (modals, drawer, toasts) appear twice: a static render (canonical, plain id — edit this one first) and a live twin (`modal-confirm-live`) triggered from the "Live previews" button row. Keep both in sync.
- The chips are meta-UI for the review workflow, not part of the brand. They can be toggled with the "Show/hide element IDs" toolbar button.

## How to fill in the template (AI guide)

The file contains a detailed guide in an HTML comment at the very top. The short version:

### Step 1 — Set brand tokens
Find the **BRAND TOKENS** block inside the `<style>` tag (it is clearly delimited with comments). Update the CSS custom properties:

```css
:root {
  --color-primary:   #your-color;
  --color-accent:    #your-accent;
  --font-heading:    'Your Heading Font', sans-serif;
  --font-body:       'Your Body Font', sans-serif;
  --space-md:        16px;
  /* ... */
}
```

These variables drive all the live previews — color swatches, typography demo, spacing bars, and motion demo update automatically. When changing a color variable, also update the matching `<code>` label in the color swatch so the label stays current.

### Step 2 — Fill in content
Replace all placeholder text throughout the document. Common patterns to search for:
- `"Replace with"`
- `"YYYY-MM-DD"`
- `"Example:"`
- `"Principle 1:"`

Leave all HTML structure, class names, and `id` attributes unchanged.

Fill in section 15 last. Distill it from sections 1–14 as direct, checkable rules, without adding new brand facts.

### Step 3 — Apply visual style *(optional, separate pass)*
The default CSS uses plain browser appearance by design. To make the document look like the brand, replace the CSS below the BRAND TOKENS block with brand CSS that uses the token variables from Step 1.

## Sections

| # | Section | What to fill in |
|---|---------|-----------------|
| 1 | Brand foundation | Brand promise, audience, personality, mission, positioning |
| 2 | Logo and identity | Logo variants, usage rules, clear space, dos and don'ts |
| 3 | Color system | Palette swatches (token-driven), design token table |
| 4 | Typography | Type scale preview (token-driven), typefaces, weights |
| 5 | Iconography | Icon library, size scale, stroke rules, accessibility |
| 6 | Motion and animation | Duration scale (token-driven, live demos), easing tokens |
| 7 | Imagery and photography | Photo and illustration style, accessibility requirements |
| 8 | Voice and writing | Voice principles, word choice table, microcopy examples |
| 9 | Layout and spacing | Spacing scale (token-driven visual bars), breakpoints, elevation |
| 10 | UI components | Labeled component gallery with visible ID chips: buttons, forms, cards, alerts, badges, tables, navigation, overlays (static + live), feedback, game HUD |
| 11 | UX patterns | Onboarding, empty states, destructive actions, modals |
| 12 | Content examples | Hero, product screen, email, social, push notifications |
| 13 | Accessibility | WCAG baseline, core requirements, testing checklist |
| 14 | Governance | Decision ownership, change process, change log |
| 15 | AI brand guide | Brand brief, always/never rules, prompt starters, on-brand and off-brand examples, AI permissions, delivery checklist |

## Giving the brand to an AI (section 15)

Section 15 tells AI tools how to *apply* the finished brand. (The guide in the HTML comment is different: it tells an AI how to *fill in* this file.) It has two outputs:

| Output | Contents | Where to use it |
|--------|----------|-----------------|
| Short prompt | Brand brief plus the always and never rules | A chat message or custom-instructions field |
| Full guide (`.md`) | The AI rules plus the brand's foundation, voice, tokens, visual rules, component IDs, patterns, examples, and accessibility | An AI project's files, or `BRAND.md` in a code repository, referenced from `CLAUDE.md` or `AGENTS.md` |

Both are built from the page as it currently stands, so export again after the brand changes. Color and shadow values edited in the browser are included. Type, spacing, and motion values come from the BRAND TOKENS block, so change them there. The page warns you if the export still has unfilled placeholders. Add `data-ai-skip` to any element you want left out.

## Browser features

| Toolbar button | What it does |
|----------------|-------------|
| Download (editable) | Saves all edits with the editing interface preserved |
| Download (read-only) | Saves a clean version with the toolbar and edit hints removed — suitable for sharing |
| Download AI guide (.md) | Saves the brand as a Markdown guide for AI tools |
| Print / Save as PDF | Opens the browser print dialog |
| Show/hide edit hints | Toggles the instructional note at the top |
| Show/hide element IDs | Toggles the dark ID chips over every gallery component |

Typing any valid hex code or CSS color value into a swatch label updates the color preview instantly.

## Token reference

All design tokens live in the `:root` block at the top of the `<style>` tag. They are grouped as:

| Group | Variables |
|-------|-----------|
| Colors | `--color-primary`, `--color-secondary`, `--color-accent`, `--color-background`, `--color-surface-raised`, `--color-text`, `--color-text-muted`, `--color-success`, `--color-warning`, `--color-error` |
| Typefaces | `--font-heading`, `--font-body`, `--font-mono` |
| Type scale | `--font-size-display` through `--font-size-caption` |
| Spacing | `--space-2xs` through `--space-2xl` |
| Motion | `--duration-fast/default/slow`, `--ease-default/enter/exit/spring` |
| Elevation | `--shadow-raised`, `--shadow-overlay` |

## Contributing

Contributions are welcome. If you find a bug, have a suggestion, or want to add a section:

1. Fork the repository
2. Edit `brand_design_system_template.html`
3. Open a pull request describing what changed and why

Keep the template self-contained — no external dependencies, CDN links, or build steps.

## License

MIT — use it, adapt it, share it.
