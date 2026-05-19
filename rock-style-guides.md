# RockRMS Style Guides Reference

> Sourced from the official RockRMS community documentation.  
> URLs: [SQL](https://community.rockrms.com/developer/sql-style-guide) · [Lava](https://community.rockrms.com/lava/style) · [Styling](https://community.rockrms.com/styling) · [Mobile](https://community.rockrms.com/developer/mobile-docs/styling/style-guide)  
> Last updated: 2026-05-19

---

## SQL Style Guide

**Source:** https://community.rockrms.com/developer/sql-style-guide

### Rules

- All keywords **UPPERCASE**
- All tables and fields wrapped in `[brackets]` (even when not strictly required)
- Use explicit `JOIN` clauses — `WHERE` is for filters only, never for joins
- Semicolon on its own line after the closing clause
- Leading commas for multi-column lists

### Formatting Pattern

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
    ( [Name], [IsSystem], [Guid] )
VALUES
    ( 'Ted Decker Group', 0, 'A55B9391-B673-4FBD-4691-63388F41533A' )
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

### Notes

- https://poorsql.com/ can assist with reformatting
- Always verify with a `SELECT` before executing `DELETE` or destructive `UPDATE`

---

## Lava Style Guide

**Source:** https://community.rockrms.com/lava/style

### General Formatting

**Indentation**
- 4 spaces per level — no tabs, no mixed indentation

**Linebreaks**
- Always separate block tags `{% %}` with newlines
- Insert line breaks as needed for readability around output tags `{{ }}`

**Trailing whitespace**
- Remove all trailing whitespace — it complicates diffs

### Comments

```liquid
/- This is a single line comment -/

/-
  This is a multi-line comment
  spanning multiple lines when needed.
-/
```

- Comments always go on their own line

### Tag Formatting

- One space inside tag delimiters, before and after content

```liquid
{% for item in collection %}
    {{ item.Title }}
{% endfor %}
```

### Filters

- Single space between the pipe `|` and filter name
- No space between filter name and its parameter
- Single quotes for values **inside** Lava tags; double quotes for HTML attributes

```liquid
{{- Good -}}
{{ 'Now' | Date:'M/d/yyyy' }}

{{- Bad -}}
{{ 'Now' |  Date: 'M/d/yyyy' }}
```

### Variable Naming

- Use **camelCase** with a **lowercase first letter** for assigned variables
- This differentiates custom variables from Rock-provided objects (which use PascalCase)

```liquid
{% assign campus = Campuses | First %}
{% assign firstCampus = Campuses | First %}
```

### Whitespace Control

Use `-` in tags to strip surrounding whitespace for clean HTML output:

```liquid
{%- for item in collection -%}
    {{ item.Title }}
{%- endfor -%}
```

### HTML Inside Lava

- Use **double quotes** for HTML attribute values
- Reserve single quotes for Lava filter parameters

```liquid
<a class="btn" href="#">Sign in</a>
```

### Usage Philosophy

- Use Lava for **presentation only** — not heavy logic
- Prefer server-side SQL for data processing; Lava loops over large datasets are a performance risk
- Keep templates readable and maintainable for long-term use

---

## HTML/CSS Styling Guide

**Source:** https://community.rockrms.com/styling  
**Foundation:** Bootstrap 3.4 with Rock-specific extensions

> Rock's helper classes are theme-independent and work on both internal and external sites.

### Spacing Utilities

#### Bootstrap-style (xs–lg)

Format: `{property}{sides}-{size}` | `{property}{sides}-{breakpoint}-{size}`

| Property | Values |
|----------|--------|
| `m` | margin |
| `p` | padding |

| Side | Values |
|------|--------|
| `t` | top |
| `b` | bottom |
| `l` | left |
| `r` | right |
| `x` | left + right |
| `y` | top + bottom |
| *(blank)* | all sides |

| Size | Value |
|------|-------|
| `0` | 0 |
| `1` | 0.25rem (4px) |
| `2` | 0.5rem (8px) |
| `3` | 1rem (16px) |
| `4` | 1.5rem (24px) |
| `5` | 3rem (48px) |
| `auto` | auto (margin only) |

Examples: `mt-3`, `px-2`, `mb-0`, `mx-auto`

#### Rock Spacing Utilities (v19.0+)

Format: `{property}{sides}-spacing-{size}`

| Size | Value |
|------|-------|
| `none` | 0 |
| `tiny` | 4px |
| `xs` | 8px |
| `sm` | 12px |
| `md` | 16px |
| `lg` | 24px |
| `xl` | 48px |
| `huge` | 80px |

Examples:
```html
<div class="p-spacing-sm">...</div>       <!-- 12px padding all sides -->
<div class="pr-spacing-huge">...</div>    <!-- 80px padding right -->
<div class="mx-spacing-md">...</div>      <!-- 16px margin left + right -->
<div class="mb-spacing-xs">...</div>      <!-- 8px margin bottom -->
```

### Component Classes

| Component | Key Classes |
|-----------|-------------|
| Cards | `.card`, `.card-body`, `.card-title` |
| Panels | `.panel`, `.panel-default`, `.panel-body` |
| Badges | `.badge`, `.badge-info`, `.badge-success`, `.badge-danger` |
| Avatars | `.avatar`, `.avatar-sm`, `.avatar-lg` |
| Buttons | `.btn`, `.btn-primary`, `.btn-default`, `.btn-link`, `.btn-sm`, `.btn-lg` |

### Typography Classes

| Class | Use |
|-------|-----|
| `.text-left / .text-center / .text-right` | Text alignment |
| `.text-muted` | Subdued/secondary text |
| `.text-danger / .text-success / .text-warning` | Semantic color |
| `.lead` | Intro paragraph styling |
| `.small` | Smaller text |

### Layout

**Bootstrap Grid (12-column):**
```html
<div class="row">
    <div class="col-md-6">...</div>
    <div class="col-md-6">...</div>
</div>
```

**CSS Grid (v19.0+):**
```html
<div class="grid grid-cols-3 gap-4">
    <div>...</div>
</div>
```

### Utility Classes

| Utility | Key Classes |
|---------|-------------|
| Display | `.d-none`, `.d-block`, `.d-flex`, `.d-inline-block` |
| Flexbox | `.justify-content-between`, `.align-items-center`, `.flex-wrap` |
| Borders | `.border`, `.border-0`, `.rounded`, `.rounded-lg` |
| Shadows | `.shadow-sm`, `.shadow`, `.shadow-lg` |
| Sizing | `.w-100`, `.h-100`, `.w-auto` |
| Position | `.position-relative`, `.position-absolute`, `.fixed-top` |
| Opacity | `.opacity-25`, `.opacity-50`, `.opacity-75` |
| Z-index | `.z-index-1`, `.z-index-2` |
| Colors | `.bg-primary`, `.bg-success`, `.bg-danger`, `.bg-warning` |
| Cursor | `.cursor-pointer`, `.cursor-default` |
| Object Fit | `.object-fit-cover`, `.object-fit-contain` |
| Vertical Align | `.align-middle`, `.align-top`, `.align-bottom` |

### Best Practices

- **Always prefer Rock utility classes over custom CSS** — reduces theme conflicts
- **Use Rock spacing classes (`-spacing-{size}`) over raw Bootstrap spacing** on v19.0+ installs for consistency with Rock CSS variables
- **Avoid inline styles** except for dynamic values (e.g., Lava-generated colors/widths)
- Custom CSS goes in the page/block's custom CSS field, never in a `<style>` tag inline in HTML blocks

---

## Rock Mobile Style Guide (MAUI / v6+)

**Source:** https://community.rockrms.com/developer/mobile-docs/styling/style-guide  
**Applies to:** Rock Mobile v6.0+ · Rock Core v16.7+

> Mobile uses CSS applied to XAML controls — not HTML/Bootstrap. Classes are passed via the `StyleClass` attribute.

---

### Colors

#### Interface Color System (Dark Mode Aware)

Rock Mobile uses a semantic color system that automatically swaps values between light and dark mode. Always use interface colors instead of hardcoded hex values.

**Interface color scale** (light → dark swaps strength in reverse):

| Token | Light Mode Role | Dark Mode Role |
|-------|----------------|----------------|
| `Interface-Strongest` | Darkest text | Lightest text |
| `Interface-Stronger` | Primary text | Strong text |
| `Interface-Strong` | Standard text | Standard text |
| `Interface-Medium` | Mid-tone (stays same) | Mid-tone (stays same) |
| `Interface-Soft` | Subtle text | Subtle text |
| `Interface-Softer` | Muted text | Muted text |
| `Interface-Softest` | Backgrounds | Backgrounds |

**Full color token list:**

```
Interface-Strongest / Stronger / Strong / Medium / Soft / Softer / Softest
Primary-Strong / Primary-Soft
Secondary-Strong / Secondary-Soft
Success-Strong / Success-Soft
Info-Strong / Info-Soft
Danger-Strong / Danger-Soft
Warning-Strong / Warning-Soft
```

#### Applying Colors — Three Methods

**1. CSS utility classes** (most common, does NOT auto dark-mode adapt):
```xml
<Rock:StyledBorder StyleClass="bg-interface-softest, border, border-interface-soft" Padding="16">
    <Label Text="{{ CurrentPerson.FullName }}" StyleClass="text-interface-strong" />
</Rock:StyledBorder>
```

| Class pattern | Effect |
|---------------|--------|
| `bg-{color}` | Background color |
| `text-{color}` | Text color |
| `border-{color}` | Border color |

**2. CSS variable syntax** (does NOT auto dark-mode adapt):
```css
.my-card {
    background-color: ?color-interface-softest;
}
```

**3. PaletteColor XAML extension** (use for XAML `Color` properties):
```xml
<Rock:Tag BackgroundColor="{Rock:PaletteColor App-Primary-Soft}"
          TextColor="{Rock:PaletteColor Interface-Stronger}" />
```
> Note: Interface colors do not need the `App-` prefix. Primary/Secondary/etc. do.

---

### Typography

**Default fonts:** iOS = SF Pro Display · Android = Roboto

#### Font Size Classes (Apple HIG-based)

| StyleClass | Size (pt) |
|------------|-----------|
| `title1` | 28 |
| `title2` | 22 |
| `title3` | 20 |
| `headline` | 17 |
| `body` | 17 |
| `callout` | 16 |
| `subheadline` | 15 |
| `footnote` | 13 |
| `caption1` | 12 |
| `caption2` | 11 |

```xml
<VerticalStackLayout>
    <Label Text="{{ CurrentPerson.FirstName | Escape }}" StyleClass="title2" />
    <Label Text="{{ CurrentPerson.Email | Escape }}" StyleClass="subheadline" />
</VerticalStackLayout>
```

#### Cross-Platform Font Weight

```xml
<!-- XAML inline -->
<Label Text="Welcome" FontFamily="{OnPlatform iOS='.SFUI-SemiBold', Android='sans-serif-medium'}" />
```

```css
/* CSS targeting */
.ios .font-weight-medium { font-family: .SFUI-SemiBold; }
.android .font-weight-medium { font-family: sans-serif-medium; }
```

**iOS font families:** `.SFUI-Light`, `.SFUI-SemiBold`, `.SFUI-Bold`, `.SFUI-Heavy`, `.SFUI-Black`  
**Android font families:** `sans-serif`, `sans-serif-medium`, `sans-serif-light`, `sans-serif-condensed`, `monospace`

---

### Spacing Utilities

Format: `.m{sides}-{size}` / `.p{sides}-{size}`

**Sides:** `t` `b` `l` `r` `x` `y` *(blank = all)*

**Sizes (px):** `0` `4` `8` `12` `16` `24` `48` `80`

```xml
<Label StyleClass="m-16" Text="16px margin all sides" />
<Label StyleClass="mt-8" Text="8px margin top only" />
<Rock:StyledBorder StyleClass="p-16, m-16">...</Rock:StyledBorder>
```

**StackLayout spacing:**
```xml
<StackLayout StyleClass="spacing-8">
    <Label Text="Item 1" />
    <Label Text="Item 2" />
</StackLayout>
```

**Grid gap:**
```xml
<Grid StyleClass="gap-row-8" RowDefinitions="Auto, Auto">...</Grid>
<Grid StyleClass="gap-col-4" ColumnDefinitions="Auto, Auto">...</Grid>
```

---

### Opacity

| Class | Opacity |
|-------|---------|
| `.o-0` | 0 (invisible) |
| `.o-10` – `.o-90` | 0.1 – 0.9 |

---

### Visibility

| Class | Behavior |
|-------|----------|
| `.visible` | Show element |
| `.invisible` | Hide but preserve layout space |
| `.collapse` | Hide and remove from layout |

---

### Borders

**Border width:** `.border-0` through `.border-5`

**Border radius:**

| Class | Radius |
|-------|--------|
| `.rounded-sm` | 4px |
| `.rounded` | 8px |
| `.rounded-lg` | 16px |
| `.rounded-full` | 1000px *(avoid on iOS)* |

---

### Targeting & Scoping CSS

```css
/* Platform targeting */
.ios .my-class { font-size: 33; }
.android .my-class { font-size: 30; }

/* Device type */
.phone .my-class { font-size: 33; }
.tablet .my-class { font-size: 40; }

/* Specific page (set CSS class on page config) */
.page-aboutus .heading1 { font-size: 33; }

/* Specific block (pattern: .block-[blockname]) */
.block-calendarview .heading1 { font-size: 33; }
```

---

### Text Shadow

```css
.hero-title {
    -rock-text-shadow: 2 2 4 black;
    /* syntax: distanceX distanceY blurRadius color */
}
```

---

### Mobile Styling Best Practices

- **Always use interface color tokens** (`Interface-Strong`, `Primary-Soft`, etc.) — never hardcode hex colors in mobile CSS
- **Use `StyleClass` with comma-separated classes** for multiple utility classes on one element
- **Prefer CSS over inline XAML styles** for anything that might need theme overrides
- **Cross-platform font weights require platform targeting** — use `OnPlatform` in XAML or `.ios` / `.android` CSS selectors
- **`.rounded-full` is unreliable on iOS** — use `.rounded-lg` or a specific pixel value instead
- **Dark mode is automatic** when using PaletteColor XAML extension; CSS utility classes (`bg-`, `text-`) do NOT auto-swap
- **Block-level CSS scoping** (`.block-calendarview`) prevents style bleed across pages
