# RockRMS Style Guides Reference

> Last updated: 2026-06-16
> Sources: [SQL](https://community.rockrms.com/developer/sql-style-guide) · [Lava](https://community.rockrms.com/lava/style) · [Styling](https://community.rockrms.com/styling) · [Mobile](https://community.rockrms.com/developer/mobile/styling/style-guide)

---

## SQL Style Guide

### Rules

- **All SQL keywords UPPERCASE** — `SELECT`, `FROM`, `WHERE`, `INNER JOIN`, `INSERT INTO`, `UPDATE`, `SET`, `AS`, etc.
- **All table and column names in brackets** — always, even when not technically required: `[Group]`, `[Name]`, `[GroupTypeId]`
- **JOINs for relationships, WHERE for filters** — never use WHERE-style joins
- **Leading comma convention** for multi-value lists (columns, values)
- **Semicolon on its own line** after each statement
- Use [https://poorsql.com/](https://poorsql.com/) to format existing SQL

### Canonical Examples

```sql
SELECT
    g.[Id]
    , g.[Name] + ' Group' AS [GroupName]
    , g.[Guid]
    , gt.[Name]
FROM
    [Group] g
    INNER JOIN [GroupType] gt ON gt.[Id] = g.[GroupTypeId]
WHERE
    gt.[Id] = 12
;

INSERT INTO [Group]
     ([Name], [IsSystem], [Guid])
VALUES
    ('Ted Decker Group', 0, 'A55B9391-B673-4FBD-4691-63388F41533A')
;

UPDATE
    [Group]
SET
    [Name] = 'Ted Decker Group'
    , [IsSystem] = 0
WHERE
    [Id] = 12
;
```

---

## Lava Style Guide

### General Formatting

**Indentation:** 4 spaces; never tabs.

**Linebreaks:** `{% %}` tags always on their own lines. Insert line breaks for `{{ }}` objects where it aids readability.

**Trailing whitespace:** Remove all trailing whitespace.

### Comments

```
//- This is a single line comment

/-
This is a multi-line comment
that spans multiple lines.
-/
```

Comments always on their own line.

### Tags

One space before and after tag content:

```lava
{% for item in collection %}
    {{ item.Title }}
{% endfor %}
```

### Filters

Single space between `|` and filter name. No space between filter name and colon/parameter. Single quotes for values inside Lava tags.

```lava
{{- Good -}}
{{ 'Now' | Date:'M/d/yyyy' }}

{{- Bad -}}
{{ 'Now' |  Date: 'M/d/yyyy' }}
```

### Variable Naming

camelCase with a **lowercase first letter** — differentiates from Rock-provided variables (which are PascalCase).

```lava
{% assign campus = Campuses | First %}
{% assign firstCampus = Campuses | First %}
```

### Whitespace Control

Use `{%-` / `-%}` to strip whitespace from rendered output:

```lava
{%- for item in collection -%}
    {{ item.Title }}
{%- endfor -%}
```

### HTML Inside Lava

Use **double quotes** for HTML attribute values. Single quotes are reserved for Lava filter parameters.

```lava
<a class="btn" href="#">Sign in</a>
```

### Philosophy

Use Lava for **presentation only**. Push logic to SQL, workflows, or persisted datasets. Avoid complex Lava loops over large datasets — compute server-side.

---

## HTML/CSS Styling Guide

> Rock v18.2 context: CSS Grid utilities (`p-spacing-*`, `py-spacing-*`, CSS grid layout classes) are **v19.0+**. Use Bootstrap 3 grid and flexbox for v18.x.

### Spacing Utilities

#### Bootstrap-style (all versions)

Format: `{property}{sides}-{size}` (xs) / `{property}{sides}-{breakpoint}-{size}` (sm, md, lg)

| Size | Value |
|------|-------|
| `0`  | 0 |
| `1`  | 0.25rem (4px) |
| `2`  | 0.5rem (8px) |
| `3`  | 1rem (16px) |
| `4`  | 1.5rem (24px) |
| `5`  | 3rem (48px) |
| `auto` | auto (margin only) |

Properties: `m` = margin, `p` = padding
Sides: `t` `b` `l` `r` `x` `y` (or blank for all)

Examples: `mt-3`, `px-2`, `mb-0`, `mx-auto`

#### Rock Spacing Utilities (v19.0+) — DO NOT use in v18.x

Format: `{property}{sides}-spacing-{size}`

| Size | px |
|------|----|
| `none` | 0 |
| `tiny` | 4px |
| `xs`   | 8px |
| `sm`   | 12px |
| `md`   | 16px |
| `lg`   | 24px |
| `xl`   | 48px |
| `huge` | 80px |

Examples: `p-spacing-sm`, `pr-spacing-huge`, `mx-spacing-md`, `mb-spacing-xs`

---

### Cards

```html
<div class="card">
  <img src="..." class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Card title</h5>
    <p class="card-text">Content here.</p>
    <a href="#" class="btn btn-primary">Go somewhere</a>
  </div>
  <div class="card-footer text-muted">Footer text</div>
</div>
```

Key classes: `.card`, `.card-body`, `.card-title`, `.card-subtitle`, `.card-text`, `.card-link`, `.card-header`, `.card-footer`, `.card-img-top`, `.card-img-bottom`, `.card-img-overlay`, `.card-group`, `.h-100` (equal height in grid)

Color variants: `.bg-primary`, `.bg-success`, `.bg-danger`, `.bg-warning`, `.bg-info` + `.text-white` or `.text-dark`
Border variants: `.border-primary`, `.border-success`, etc.

---

### Buttons

**Preferred:** use `<a>` with `.btn` classes (not `<button>` — can cause undesirable effects in Rock).

```html
<a href="#" class="btn btn-primary">Primary</a>
<a href="#" class="btn btn-default">Default</a>
<a href="#" class="btn btn-success">Success</a>
<a href="#" class="btn btn-info">Info</a>
<a href="#" class="btn btn-warning">Warning</a>
<a href="#" class="btn btn-danger">Danger</a>
<a href="#" class="btn btn-link">Link</a>
```

Sizes: `.btn-lg`, `.btn-sm`, `.btn-xs`

---

### Display Utilities

Format: `.d-{value}` (xs) / `.d-{breakpoint}-{value}` (sm, md, lg, print)

Values: `none`, `inline`, `inline-block`, `block`, `table`, `table-cell`, `table-row`, `flex`, `inline-flex`

| Goal | Classes |
|------|---------|
| Hidden on all | `.d-none` |
| Hidden only xs | `.d-none .d-sm-block` |
| Visible only xs | `.d-block .d-sm-none` |
| Visible only md | `.d-none .d-md-block .d-lg-none` |

Print: `.d-print-none`, `.d-print-block`, etc.

---

### Flexbox Utilities

Enable: `.d-flex`, `.d-inline-flex`

Direction: `.flex-row`, `.flex-row-reverse`, `.flex-column`, `.flex-column-reverse`
Responsive: `.flex-{sm|md|lg}-{value}`

Justify: `.justify-content-{start|end|center|between|around|evenly}`
Align items: `.align-items-{start|end|center|baseline|stretch}`
Align self: `.align-self-{start|end|center|baseline|stretch}`
Wrap: `.flex-wrap`, `.flex-nowrap`, `.flex-wrap-reverse`
Order: `.order-{1-12}`
Fill: `.flex-fill`
Equal width: `.flex-eq` (Rock-specific; responsive: `.flex-{sm|md|lg}-eq`)
Grow/shrink: `.flex-grow-{0|1}`, `.flex-shrink-{0|1}` (responsive variants available)

---

### Color Utilities

**Background:** `bg-{color}` — e.g., `bg-primary`, `bg-success`, `bg-danger`, `bg-warning`, `bg-info`, `bg-white`, `bg-transparent`, `bg-gray-{100–900}`, `bg-{red|blue|green|...}-{100–900}`

v19.0+ additions: `bg-primary-tint`, `bg-primary-shade`, `bg-interface-{softest|softer|soft|medium|strong|stronger|strongest}`, `bg-success-soft/tint/strong/shade`, etc.

**Text:** `text-{color}` — same palette as `bg-*`. Common: `text-primary`, `text-muted`, `text-white`, `text-dark`, `text-danger`, `text-success`, `text-interface-*` (v19+)

**Border:** `border-{color}` — `border-primary`, `border-success`, `border-danger`, `border-{gray|red|blue|...}-{100–900}`

---

### Shadows

Classes (add `.shadow-{variant}` to elements): `.shadow-sm`, `.shadow`, `.shadow-lg`, `.shadow-none`

---

### Sizing

`.w-25`, `.w-50`, `.w-75`, `.w-100`, `.w-auto`
`.h-25`, `.h-50`, `.h-75`, `.h-100`, `.h-auto`
`.mw-100`, `.mh-100`

---

### Borders

Add border: `.border`, `.border-top`, `.border-right`, `.border-bottom`, `.border-left`
Remove: `.border-0`, `.border-top-0`, etc.
Radius: `.rounded`, `.rounded-sm`, `.rounded-lg`, `.rounded-circle`, `.rounded-0`

---

### Opacity (v19.0+)

`.opacity-{0|25|50|75|100}`

---

### Position

`.position-static`, `.position-relative`, `.position-absolute`, `.position-fixed`, `.position-sticky`
`.fixed-top`, `.fixed-bottom`, `.sticky-top`

---

### Z-index

`.z-0` through `.z-50` (Rock-specific utility classes)

---

### Best Practices

- Prefer Rock utility classes over inline styles
- Use Bootstrap 3 grid (`row`/`col-*`) in v18.x — CSS Grid classes are v19.0+
- Avoid `p-spacing-*` and `py-spacing-*` in v18.2 — they don't exist until v19
- Use flexbox patterns for complex layouts in v18.x

---

## Rock Mobile Style Guide (MAUI / v6+)

### Colors

#### Interface Color Tokens

These automatically adapt to light/dark mode. In dark mode, strong ↔ soft values swap; medium stays constant.

| Token | Description |
|-------|-------------|
| `interface-softest` | Lightest background (dark mode: darkest) |
| `interface-softer` | |
| `interface-soft` | |
| `interface-medium` | Stays same in both modes |
| `interface-strong` | |
| `interface-stronger` | |
| `interface-strongest` | Darkest (dark mode: lightest) |

Semantic tokens (strong/soft swap in dark mode): `primary-strong/soft`, `secondary-strong/soft`, `success-strong/soft`, `info-strong/soft`, `danger-strong/soft`, `warning-strong/soft`

#### Three Methods to Apply Colors

**Method 1 — CSS utility classes** (does NOT auto-respond to dark mode):
```css
/* Pattern: bg-{color}, text-{color}, border-{color} */
```
```xml
<Rock:StyledBorder StyleClass="bg-interface-softest, border, border-interface-soft" Padding="16">
    <Label Text="{{ CurrentPerson.FullName }}" StyleClass="text-interface-strong" />
</Rock:StyledBorder>
```

**Method 2 — CSS variable syntax** (does NOT auto-respond to dark mode):
```css
.my-card {
  background-color: ?color-interface-softest;
}
.my-label {
  text-color: ?color-interface-stronger;
}
```

**Method 3 — PaletteColor XAML extension** (auto dark mode responsive ✓):
```xml
<Rock:Tag Text="Custom"
  BackgroundColor="{Rock:PaletteColor App-Primary-Soft}"
  TextColor="{Rock:PaletteColor Interface-Stronger}" />
```
Note: Interface colors omit the `App-` prefix.

---

### Typography

**iOS default font:** SF Pro Display
**Android default font:** Roboto

#### Android Named Font Families (CSS/XAML)

`sans-serif`, `sans-serif-medium`, `sans-serif-light`, `sans-serif-bold`, `sans-serif-black`, `sans-serif-condensed`, `monospace`, `serif`

#### iOS Named Font Families (CSS/XAML)

`.SFUI-Light`, `.SFUI-SemiBold`, `.SFUI-Bold`, `.SFUI-Heavy`, `.SFUI-Black`

#### Cross-Platform Font (CSS)

```css
.ios .font-weight-semibold { font-family: .SFUI-SemiBold; }
.android .font-weight-semibold { font-family: sans-serif-medium; }
```

#### Font Size Classes (Apple HIG-based)

| StyleClass | pt |
|------------|----|
| `title1`   | 28 |
| `title2`   | 22 |
| `title3`   | 20 |
| `headline` | 17 |
| `body`     | 17 |
| `callout`  | 16 |
| `subheadline` | 15 |
| `footnote` | 13 |
| `caption1` | 12 |
| `caption2` | 11 |

```xml
<Label Text="{{ CurrentPerson.FirstName | Escape }}" StyleClass="title2" />
<Label Text="{{ CurrentPerson.Email | Escape }}" StyleClass="subheadline" />
```

---

### Utilities

#### Margin & Padding

Format: `.m{sides}-{size}` / `.p{sides}-{size}`

Sides: `t` `b` `l` `r` `x` `y` (blank = all)
Sizes: `0`, `4`, `8`, `12`, `16`, `24`, `48`, `80`

```xml
<Label StyleClass="m-16" Text="..." />
<Rock:StyledBorder StyleClass="p-16, m-16">...</Rock:StyledBorder>
<Label StyleClass="mt-8" Text="..." />
```

#### Opacity

`.o-0` (invisible) through `.o-90` in 10-step increments

#### Visibility

| Class | Behavior |
|-------|----------|
| `.visible`   | Display element |
| `.invisible` | Hidden but reserves layout space |
| `.collapse`  | Hidden and removes layout space |

#### StackLayout Spacing

Format: `.spacing-{value}` — values: `0`, `4`, `8`, `12`, `16`, `24`, `48`, `80`

```xml
<StackLayout StyleClass="spacing-8">
    <Label Text="Hello!" />
    <Label Text="World!" />
</StackLayout>
```

#### Grid Gaps

`.gap-row-{value}`, `.gap-col-{value}`, `.gap-{value}`

#### Border Width

`.border-0` through `.border-5`

#### Border Radius

| Class | Radius |
|-------|--------|
| `.rounded-sm`   | 4 |
| `.rounded`      | 8 |
| `.rounded-lg`   | 16 |
| `.rounded-full` | 1000 — **⚠️ avoid on iOS** |

#### Text Shadow

```css
-rock-text-shadow: [distanceX] [distanceY] [blurRadius] [color];

/* Example */
.hero-title {
    -rock-text-shadow: 2 2 4 black;
}
```

---

### CSS Scoping Patterns

| Scope | Pattern |
|-------|---------|
| Platform (iOS) | `.ios .my-class { }` |
| Platform (Android) | `.android .my-class { }` |
| Device type | `.phone .my-class { }` / `.tablet .my-class { }` |
| Specific page | `.page-{pagecssclass} .my-class { }` |
| Specific block | `.block-{blocktypenamelowercase} .my-class { }` |

---

### Mobile Best Practices

- Always use interface color tokens for backgrounds and text — enables automatic dark mode
- Use `PaletteColor` XAML extension when you need true dark mode responsiveness
- Never hardcode hex colors — use token classes or CSS variables
- Apply multiple StyleClass values with comma separation: `StyleClass="p-16, bg-interface-softest, rounded"`
- Use `.ios` / `.android` CSS scoping for platform-specific font weight overrides
- `.rounded-full` not recommended on iOS — use a large explicit radius instead
