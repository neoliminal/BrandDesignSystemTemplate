# Brand Design System Template

A self-contained, single-file HTML template for creating a brand design system document. Designed to be filled in by an AI assistant and reviewed in the browser — no build tools, no dependencies, no accounts required.

## Intended workflow

1. **Give an AI a brand description.** Ask it to fill in a copy of `brand_design_system_template.html`.
2. **The AI edits the file** in two parts: it sets design tokens (colors, fonts, spacing) in one block, then fills in content (copy, rules, examples) throughout the document.
3. **Open the file in a browser.** Color swatches, type scale, spacing bars, and motion demos all reflect the AI's token choices immediately.
4. **Review and iterate.** Edit anything directly in the browser, then download a new copy to share or continue working from.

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
| 10 | UI components | Buttons, forms, cards, navigation, alerts, tables, progress |
| 11 | UX patterns | Onboarding, empty states, destructive actions, modals |
| 12 | Content examples | Hero, product screen, email, social, push notifications |
| 13 | Accessibility | WCAG baseline, core requirements, testing checklist |
| 14 | Governance | Decision ownership, change process, change log |

## Browser features

| Toolbar button | What it does |
|----------------|-------------|
| Download (editable) | Saves all edits with the editing interface preserved |
| Download (read-only) | Saves a clean version with the toolbar and edit hints removed — suitable for sharing |
| Print / Save as PDF | Opens the browser print dialog |
| Show/hide edit hints | Toggles the instructional note at the top |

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
