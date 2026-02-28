# Quarto Reveal.js Presentation Template

A polished, component-rich theme for academic and professional presentations built with [Quarto](https://quarto.org) and [reveal.js](https://revealjs.com).

## Quick Start

1. Copy `template.qmd` and `custom-theme.scss` into your project folder
2. Open `custom-theme.scss` and change the color variables at the top to match your brand
3. Edit `template.qmd` — delete components you don't need, customize the rest
4. Render: `quarto render template.qmd`

## Files

| File | Purpose |
|------|---------|
| `template.qmd` | Presentation source with every component demonstrated |
| `custom-theme.scss` | Complete design system (colors, fonts, 20+ components) |
| `README.md` | This guide |

## Design Inspirations

This template incorporates techniques from several outstanding Quarto presentations:

- **Emil Hvitfeldt** — Subtle slide background gradients, per-slide color classes
- **Grant McDermott** — Minimal design, rgba() borders, clean title slides
- **Thomas Mock** — Google Font triple pairing, branded footer styling
- **Tom Palmer** — Taller output blocks, wider code formatting, formatR integration
- **UBD40 Theme** — Academic color palette patterns
- **Quarto Official Demo** — Auto-animate, code-line-numbers, fragments

## Customizing Colors

Open `custom-theme.scss` and edit the color variables at the top:

```scss
$primary:       #461D7C;     // Main brand color
$primary-light: #f0e6f6;     // Light tint for callout backgrounds
$primary-mid:   #7B5EA7;     // Medium shade for hover states
$accent:        #D55E00;     // Secondary accent color
$accent-light:  #fff8f0;     // Light tint for tip boxes
$blue:          #0072B2;     // Tertiary color
$green:         #009E73;     // Success / positive
$gold:          #EAAA00;     // Section dividers, emphasis
```

All components use these variables — one change updates everything.

## Customizing Fonts

The template uses three Google Fonts:

- **Open Sans** — Body text (clean, highly readable)
- **Playfair Display** — Headings (elegant serif)
- **Fira Mono** — Code blocks (monospace)

To change fonts:
1. Update the `@import url(...)` at the top of `custom-theme.scss`
2. Update `$font-family-sans-serif` and `$font-family-monospace`
3. Update the `font-family` in the `h1, h2, h3` rule

## Available Components

### Layout

| Component | Class/Syntax | Description |
|-----------|-------------|-------------|
| Hero text | `::: {.hero-text}` | Large, centered, italic statement |
| Split layout | `<div class="split">` | Two-column flexbox layout |
| Columns | `:::: {.columns}` + `::: {.column}` | Quarto native columns |

### Cards

| Component | Class | Description |
|-----------|-------|-------------|
| Card grid | `<div class="card-grid">` | Flex container for cards |
| Default card | `<div class="card">` | White card with primary border |
| Accent card | `<div class="card card--accent">` | Orange top border |
| Blue card | `<div class="card card--blue">` | Blue top border |
| Green card | `<div class="card card--green">` | Green top border |
| Card icon | `<span class="card__icon">` | Large emoji/icon above text |
| Card label | `<span class="card__label">` | Italic accent-colored label |

### Callouts

| Component | Class | Description |
|-----------|-------|-------------|
| Primary callout | `<div class="callout-box">` | Brand-colored left border |
| Tip box | `<div class="tip-box">` | Orange accent callout |
| Question box | `<div class="question-box">` | Gray box with "Question" header |
| Chat bubble | `<div class="chat-bubble">` | Gray rounded conversation bubble |

### Takeaways

| Component | Class | Description |
|-----------|-------|-------------|
| Full-width | `<div class="takeaway">` | Gradient background, gold emphasis |
| Sidebar | `<div class="takeaway-side">` | Vertical variant for columns |

### Section Dividers

| Component | Syntax | Description |
|-----------|--------|-------------|
| Dark divider | `{.section-divider data-background-color="#461D7C"}` | White text on primary |
| Gold divider | `{.section-divider-alt data-background-color="#EAAA00"}` | Primary text on gold |
| TL;DR slide | `{data-background-color="#461D7C"}` | Full-background quote |

### Interactive

| Component | Syntax | Description |
|-----------|--------|-------------|
| Pill button | `[Label](#id){.pill-btn}` | Rounded navigation button |
| Incremental list | `::: {.incremental}` | Items appear on click |
| Reveal fragment | `. . .` | Content appears on click |
| Auto-animate | `{auto-animate=true}` | Smooth slide transitions |
| Code highlighting | `code-line-numbers="\|1-2\|3-5"` | Step-through code |

### Utility

| Class | Effect |
|-------|--------|
| `.small` | 0.7em font size |
| `.medium` | 0.85em font size |
| `.highlight-accent` | Bold accent-colored text |

## YAML Configuration Reference

Key settings in the YAML front matter:

```yaml
format:
  revealjs:
    theme: ["simple", custom-theme.scss]  # Base theme + custom SCSS
    slide-number: c/t                      # Current/total slide numbers
    width: 1600                            # Slide width in pixels
    height: 900                            # Slide height in pixels
    transition: fade                       # Slide transition effect
    code-block-height: 650px              # Max height for code output
    code-overflow: scroll                  # Scroll for wide code
    navigation-mode: linear               # No grid navigation
    mouse-wheel: false                    # Prevent accidental scrolling
    preview-links: auto                   # Open links in overlay
```

## Dynamic Footer

The template includes JavaScript that updates a footer link based on the current slide's section. To customize:

1. Add `id` attributes to your section slides: `## Title {#my-section}`
2. Map IDs to resources in the `resources` object in the `<script>` block
3. The footer auto-updates as you navigate

## Tips

- Use `#| tidy: false` on R chunks that have inline comments with pipes (`%>%`) — formatR can't parse them
- Add `auto-animate=true` to consecutive slides with the same heading for smooth transitions
- Use `. . .` between content blocks for click-to-reveal fragments
- The `[data-background-color]` override ensures section dividers keep solid backgrounds
- Test at different screen sizes — the 1600x900 default works well for most projectors

## Requirements

- [Quarto](https://quarto.org/docs/get-started/) (v1.3+)
- [R](https://cran.r-project.org/) + [formatR](https://cran.r-project.org/package=formatR) package (for code tidying)
- A modern web browser for viewing

## License

Free to use and modify. Attribution appreciated but not required.
