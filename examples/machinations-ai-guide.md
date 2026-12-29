# Machinations: AI brand guide

Follow this guide when you write, design, illustrate, or build for this brand. If rules conflict, the AI rules come first, then accessibility, then the rest. Use token values exactly. If the guide does not cover something, say so and ask.

## AI rules

Rules for AI tools that write, illustrate, or build for Machinations. AI tends to resolve the brand's contradiction by making it darker or by explaining the joke. Both are wrong.

### Brand brief

Machinations is a strategy board game of alliances and betrayal for 3–6 players, dressed as a sunlit pastoral anime. It looks and sounds like an invitation to a lovely afternoon: sky blue, meadow green, warm gold, Cinzel headings, Nunito body text. The copy is warm, courtly, and in character, and it speaks of kingdoms, councils, and harvests. The darkness is implied and never announced. If a draft feels menacing, or explains that betrayal is the point, it is off-brand.

### Always

- Write as a gracious royal court: warm, polite, and slightly too calm.
- Use the exact color, type, spacing, and motion tokens. Refer to them by token name in code.
- Say alliance, pact, kingdom, realm, council, and decree. Players are recalled, reassigned, or retired.
- Show bright skies, rolling hills, warm sunlight, and friendly, trustworthy faces.
- Reuse an existing component by its ID before designing a new one.
- Use dark text on Meadow, and check contrast for any text on Sky.

### Never

- Explain, hint at, or wink about the betrayal in in-game copy.
- Use swords, blood, skulls, dark forests, gothic architecture, or menacing expressions.
- Say eliminated, killed, or defeated, or use red for a player leaving the game.
- Recolor or generate the wordmark. Leave a labeled placeholder for the approved file.
- Name a studio, artist, or show in an image prompt. Describe the visual traits instead.
- Invent rules, player counts, prices, reviews, or awards. Name the gap and ask.

### Prompt starters

| Task | Prompt |
| --- | --- |
| Game copy | Write [message] for the moment when [event]. Speak as the royal court, in one or two short sentences. Stay warm and neutral even when the event is terrible for the player. Give three options. |
| Product UI | Build [screen] using the design tokens and existing component IDs. Include empty, loading, and error states, all in character. List anything you added that the guide does not cover. |
| Image generation | [Subject] in a wide pastoral landscape, hand-painted anime background style, rolling green hills, vivid blue sky with towering soft clouds, warm golden afternoon sunlight, gently blurred distance, slightly oversaturated, peaceful and inviting. |
| Image exclusions | Text, logos, watermarks, weapons, blood, skulls, dark forest, gothic architecture, storm, night, desaturated colors, menacing expressions. |
| Brand review | Review the work below against the brand guide. For each problem, quote it, name the rule it breaks, and give a corrected version. Check first for menace, war language, and copy that gives away the joke. |

### On-brand and off-brand output

| Context | On-brand | Off-brand | Why |
| --- | --- | --- | --- |
| Player leaves the game | Lord Ashvane has been recalled to the capital. The kingdom remembers their service. | Lord Ashvane has been ELIMINATED! | Elimination is a polite announcement, never a defeat. |
| Breaking an alliance | Dissolve your alliance with Lord Vane? This action will be recorded. | Betray Lord Vane? There's no going back… | The interface should feel like paperwork. No drama. |
| Key art | Friends sharing a picnic above a bright village, golden light, open sky. | Hooded figures plotting by candlelight in a castle. | The art stays silent about what happens in the game. |

### AI permissions

| Level | What it covers |
| --- | --- |
| Allowed | Drafts, copy variations, internal mockups, concept images, alt text, and brand reviews. |
| Needs human approval | Anything published, final box or card art, rules text, and pricing. Use the owners in section 14. |
| Not allowed | New wordmarks or marks, invented reviews or awards, and imitations of real people. |

### Check before delivering

1. A stranger would see only a charming game about a pleasant kingdom.
2. New copy follows the word choice table. Approved copy quoted in this guide may be reused as is.
3. Every color and typeface matches a token.
4. Red appears only for errors and destructive actions.
5. Game facts came from supplied material.
6. Text contrast, labels, and alt text meet the accessibility requirements.

## Brand foundation

### Brand promise

The purest pleasure in gaming: a perfectly executed betrayal. Machinations wraps the darkest strategic ambitions in a world so beautiful it almost feels wrong to scheme — and that feeling is the game.

### Audience

Strategy gamers (25–45) who love social dynamics and political depth. Fans of Diplomacy, Blood on the Clocktower, and Game of Thrones. Players who find Catan too friendly and want something that rewards reading people as much as reading the board.

### Personality

Deceptively warm. Wickedly clever. Aesthetically generous. Quietly ruthless. Machinations is the friend who brings you flowers and takes your throne.

### Not this

Grimdark. Aggressively violent. Gothic browns and blacks. Overt menace. The darkness is always implied, never announced — the brand never winks at the player about what's coming.

### Mission

To make every act of treachery feel like a beautiful memory. The game should be the most fun you've ever had doing something terrible to people you like.

### Positioning

Where Studio Ghibli meets Game of Thrones. The only strategy game that looks like a pastoral anime and plays like a Succession finale. The juxtaposition of the visuals and the gameplay IS the product.

## Voice and writing

### Voice principles

- Warm and inviting. Every sentence should sound like an invitation to a lovely afternoon.
- Pastoral vocabulary. Use the language of kingdoms, harvests, alliances, and councils — never the language of war.
- Never break the fourth wall. The copy never acknowledges that backstabbing is the point. Let the players discover that themselves.

### Word choices

| Use | Avoid |
| --- | --- |
| Alliance, pact, compact | Deal, bargain, trade |
| Kingdom, realm, province | Territory, zone, area |
| Council, decree, proclamation | Move, action, play |
| Recalled, reassigned, retired | Eliminated, killed, removed |

### Microcopy examples

| Context | Copy | Notes |
| --- | --- | --- |
| Error | The council has rejected your proposal. Perhaps a different approach? | Never blame the player. The council is at fault. |
| Empty state | Your kingdom awaits its first intrigue. Gather your allies. | Frame emptiness as potential, not absence. |
| Success | Your move has been noted. | Ominously neutral. The kingdom is watching. |
| Alliance formed | A pact has been sealed. How fortunate for all involved. | The "how fortunate" is doing a lot of work here. Keep it. |
| Player recalled | Lord Ashvane has been recalled to the capital. The kingdom remembers their service. | Elimination should sound like a polite announcement, not a defeat. |

## Design tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--color-primary` | `#2DA8DC` | Sky: Buttons, links, active navigation, heading color. |
| `--color-secondary` | `#5BBF1A` | Meadow: Section borders, dividers, secondary emphasis. |
| `--color-accent` | `#F0C030` | Gold: Focus indicators, gold highlights, hero callouts. |
| `--color-background` | `#EFF7FD` | Sky White: Page background. |
| `--color-surface-raised` | `#DDEEF8` | Cards, table headers, note backgrounds. |
| `--color-text` | `#1A2030` | Primary body text. |
| `--color-text-muted` | `#4A6275` | Captions, secondary labels, metadata. |
| `--color-success` | `#3AAA48` | Forest: Success and confirmation states. |
| `--color-warning` | `#E09A18` | Harvest: Caution and advisory states. Warm, never alarming. |
| `--color-error` | `#C82828` | Betrayal: Errors and destructive states. The only color that acknowledges the game's true nature. |
| `--font-heading` | `'Cinzel', 'Times New Roman', serif` |  |
| `--font-body` | `'Nunito', 'Segoe UI', sans-serif` |  |
| `--font-mono` | `'Courier New', monospace` |  |
| `--font-size-display` | `48px` | Hero wordmark, splash screens, box title. |
| `--font-size-h1` | `36px` | Page titles, chapter headers in rulebook. |
| `--font-size-h2` | `28px` | Section headers, card category labels. |
| `--font-size-h3` | `22px` | Subsections, card titles. |
| `--font-size-body` | `16px` | Rules text, descriptions, UI copy. |
| `--font-size-small` | `14px` | Labels, buttons, status indicators. |
| `--font-size-caption` | `12px` | Fine print, legal, card footnotes. |
| `--space-2xs` | `4px` | 4 px — Icon padding, hairline gaps. |
| `--space-xs` | `8px` | 8 px — Dense inline spacing. |
| `--space-sm` | `12px` | 12 px — Compact component padding. |
| `--space-md` | `20px` | 20 px — Default component spacing. |
| `--space-lg` | `32px` | 32 px — Card padding, group spacing. |
| `--space-xl` | `48px` | 48 px — Section separation. |
| `--space-2xl` | `80px` | 80 px — Hero padding, major page breaks. |
| `--duration-fast` | `120ms` |  |
| `--duration-default` | `280ms` |  |
| `--duration-slow` | `500ms` |  |
| `--ease-default` | `ease-in-out` | Standard transitions — nothing enters or exits abruptly in this kingdom. |
| `--ease-enter` | `ease-out` | Elements entering — cards dealing, panels opening. |
| `--ease-exit` | `ease-in` | Elements leaving — players eliminated, alliances dissolved. |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Celebratory moments only — victory flourishes, achievement unlocks. |
| `--shadow-raised` | `0 2px 8px rgba(45, 168, 220, 0.12)` | Cards, panels, interactive containers. |
| `--shadow-overlay` | `0 8px 32px rgba(45, 168, 220, 0.20)` | Modals, drawers, important declarations. |

## Logo and identity

### Primary wordmark

The wordmark is set in Cinzel, a classical Roman-inspired serif. The weight and formality of the letterforms signal a serious game; the pastoral color context undermines that seriousness in exactly the right way. Minimum width: 180px. Clear space: 1× cap height on all sides.

### Wordmark on dark or scenic background

On photographic or gradient backgrounds, use the white wordmark. The slight drop shadow visible in the hero treatment is permitted only on photographic backgrounds — never on flat color backgrounds.

### Symbol / mark only

A single Cinzel "M" may be used as a compact mark for app icons, favicons, and contexts under 40px. Do not use the full wordmark at sizes where it becomes illegible.

| Approved use | Incorrect use | Notes |
| --- | --- | --- |
| Wordmark on light or pastoral backgrounds. | Do not recolor the wordmark in brand greens or golds — this undermines the tension between the cheerful palette and the dark letterforms. | The dark wordmark on a bright background IS the brand identity. Preserve it. |
| White wordmark on photographic scenic backgrounds. | Do not place the wordmark on busy, low-contrast, or abstract backgrounds. | The background should read as beautiful and pastoral, not generic. |
| Compact M mark for icons and small formats. | Do not use non-Cinzel typefaces as a substitute. Do not add decorative elements to the mark. | The simplicity is intentional. Let the word do the work. |

## Typography

Cinzel provides the gravitas of a royal proclamation. Nunito provides the warmth of a village greeting. Together they are Machinations: a game that sounds official and feels friendly right up until it doesn't.

### Type scale preview

| Style | Token | Typeface | Size | Weight | Usage |
| --- | --- | --- | --- | --- | --- |
| Display | `--font-size-display` | Cinzel | 48px | 700 | Hero wordmark, splash screens, box title. |
| Heading 1 | `--font-size-h1` | Cinzel | 36px | 700 | Page titles, chapter headers in rulebook. |
| Heading 2 | `--font-size-h2` | Cinzel | 28px | 600 | Section headers, card category labels. |
| Heading 3 | `--font-size-h3` | Cinzel | 22px | 600 | Subsections, card titles. |
| Body | `--font-size-body` | Nunito | 16px | 400 | Rules text, descriptions, UI copy. |
| Small | `--font-size-small` | Nunito | 14px | 500 | Labels, buttons, status indicators. |
| Caption | `--font-size-caption` | Nunito | 12px | 400 | Fine print, legal, card footnotes. |

## Iconography

Icons in Machinations carry the same double nature as everything else: they look clean and pastoral, but they label actions that are anything but. Use line icons with a 2px stroke. Icons should feel handcrafted, not corporate. Replace the example set below with the approved game icon library.

### Size scale

| Size | Dimensions | Usage |
| --- | --- | --- |
| Small | 16×16 px | Inline labels, status badges, dense UI. |
| Default | 24×24 px | Buttons, navigation, card actions. |
| Large | 40×40 px | Empty states, onboarding, feature illustrations. |

## Motion and animation

Motion in Machinations should feel pastoral and unhurried — like a gentle breeze over rolling hills. There is no urgency in a beautiful place. Even the most devastating move should animate gracefully. All motion must respect `prefers-reduced-motion`.

### Duration scale

### Easing tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--ease-default` | `ease-in-out` | Standard transitions — nothing enters or exits abruptly in this kingdom. |
| `--ease-enter` | `ease-out` | Elements entering — cards dealing, panels opening. |
| `--ease-exit` | `ease-in` | Elements leaving — players eliminated, alliances dissolved. |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Celebratory moments only — victory flourishes, achievement unlocks. |

## Imagery and photography

All Machinations imagery must be beautiful, pastoral, and completely silent about what is actually happening in the game. Think rolling hills, golden afternoons, cheerful villages. The art direction IS the joke — and the player is in on it only after they've played.

### Illustration style

Frieren-style anime backgrounds: vivid natural greens and blues, volumetric clouds, soft depth-of-field blur on distant elements, warm directional sunlight. Characters should look friendly and trustworthy. This is mandatory.

### What to avoid

No swords, blood, or overt conflict imagery. No skulls, dark forests, or gothic architecture. No menacing expressions. If the art would look at home in a grimdark RPG, it is wrong for Machinations.

### Color treatment

Images should feel warm and slightly oversaturated — the kind of golden afternoon that makes you lower your guard. No desaturation, no dramatic blue-hour tones, no horror-film color grading.

### Composition

Wide, open vistas with rolling hills and blue sky. The visual language of freedom, abundance, and safety. This makes what happens next in the game feel that much more delicious.

## Layout and spacing

Generous spacing. Open fields don't crowd each other, and neither should UI elements. The spacing scale is slightly larger than convention to reflect the pastoral, unhurried nature of the brand.

### Breakpoints

| Name | Min width | Layout |
| --- | --- | --- |
| Mobile | 0 px | Single column, full-width cards, collapsed nav. |
| Tablet | 768 px | Two-column grid available. |
| Desktop | 1024 px | Full layout, max-width 1100px centered. |

### Elevation

| Level | Token | Value | Usage |
| --- | --- | --- | --- |
| Flat | `—` | `none` | Page surfaces. The ground beneath the kingdom. |
| Raised | `--shadow-raised` | `0 2px 8px rgba(45,168,220,0.12)` | Cards, panels, interactive containers. |
| Overlay | `--shadow-overlay` | `0 8px 32px rgba(45,168,220,0.20)` | Modals, drawers, important declarations. |

## UI component IDs

`btn-primary`, `btn-secondary`, `btn-ghost`, `btn-danger`, `btn-primary-hover`, `btn-primary-focus`, `btn-disabled`, `btn-small`, `btn-large`, `btn-icon`, `btn-native-submit`, `btn-native-input`, `input-text`, `input-text-focus`, `input-text-error`, `input-text-disabled`, `input-search`, `select-default`, `textarea-default`, `checkbox-group`, `radio-group`, `toggle-on`, `toggle-off`, `slider-default`, `form-composed`, `card-standard`, `card-profile`, `stat-tile-1`, `stat-tile-2`, `stat-tile-3`, `alert-info`, `alert-success`, `alert-warning`, `alert-error`, `banner-announce`, `badge-success`, `badge-warning`, `badge-error`, `badge-neutral`, `badge-featured`, `chip-filter`, `tag-default`, `table-data`, `list-events`, `accordion-default`, `nav-app`, `tabs-default`, `breadcrumb-default`, `pagination-default`, `menu-side`, `modal-confirm`, `modal-destructive`, `drawer-side`, `toast-success`, `toast-info`, `toast-warning`, `toast-error`, `tooltip-default`, `popover-default`, `progress-default`, `meter-default`, `spinner-default`, `skeleton-card`, `empty-state`, `hud-resources`, `hud-turn`, `hud-players`, `hud-score`

## UX patterns

| Pattern | Machinations approach | Do not do |
| --- | --- | --- |
| Onboarding | Teach alliances first. Teach betrayal by letting players discover it. The tutorial should feel like a pleasant introduction to a pleasant game. | Do not warn players that backstabbing is the point. The discovery is the experience. |
| Elimination | Frame as "recalled to the capital" or "retired from the council." Announce with the same warm copy as any other event. | Do not use loss language. Do not use red UI states for elimination announcements. |
| Betrayal confirmation | One clear, neutral confirmation: "Dissolve your alliance with Lord Vane? This action will be recorded." No drama in the UI. | Do not use warning colors or alarming copy. The UI should feel like paperwork. |
| Victory | Warm, gracious copy. "The kingdom has chosen its sovereign." Celebrate with the full spring animation. | Do not mock losing players. Do not use aggressive trophy or domination imagery. |
| Loading | "The council convenes…" or "The kingdom stirs…" Short pastoral phrases matched to context. | Do not use generic "Loading…" — the voice is always in character. |

## Content examples

### Box / product page hero

**The most beautiful game you will ever play on someone you trust.**

An alliance-building strategy game for 3–6 players. 90–150 minutes. Everything is permitted. Nothing is guaranteed.

Button: Gather your allies

### App / digital screen

**The Council of Realms**

Four alliances active. Three players remain. One throne available.

Field label: Your next proposal

### Email — game invitation

**Subject:** You have been invited to the Council of Realms

A new game of Machinations is forming. Your presence at the council has been requested. The harvest is plentiful. The alliances are forming. It would be a shame not to attend.

### Social post

Three alliances. Six smiling faces. One winner. (It wasn't the person who smiled the most.) #Machinations #BoardGames

## Accessibility

Machinations is for everyone with a taste for elegant duplicity. WCAG 2.2 Level AA is the minimum. The pastoral palette must be verified — bright greens and blues can fail contrast at small sizes.

### Contrast notes for the Machinations palette

| Combination | Ratio | Pass / Fail |
| --- | --- | --- |
| Text (#1A2030) on Background (#EFF7FD) | Verify | Expected pass — verify with tool |
| White on Sky (#2DA8DC) — buttons | Verify | Mid-range blue — verify before shipping |
| Text on Meadow (#5BBF1A) backgrounds | Verify | Bright green backgrounds are high-risk — use dark text only |

### Core requirements

- **Color contrast:** 4.5:1 for body text, 3:1 for large text and UI components.
- **Focus indicators:** Gold (#F0C030) outline, 3px, 2px offset. Never suppressed.
- **Keyboard navigation:** All game actions must be keyboard-accessible. No pointer-only interactions.
- **Color as sole signal:** Alliance status, player state, and game events must never rely on color alone. Always pair with text or iconography.
- **Motion:** All animations must respect `prefers-reduced-motion`. The leisurely pace of the kingdom is optional.
- **Alt text:** All pastoral artwork must have descriptive alt text. "A sunlit meadow with rolling hills" — not "background image."
