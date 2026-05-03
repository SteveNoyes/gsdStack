# email_best_practices.md
# HTML Email Best Practices — AI Coding Context File
# gsdStack | /context/email_best_practices.md
# Paste this file at the start of every email template session alongside veeva_rules.md

---

## Your Behaviour For This File

Read and apply every rule in this file automatically. You do not need to be reminded of these standards mid-session — they are active for the entire session from the moment this file is pasted. If a brief or instruction conflicts with a rule here, flag the conflict before writing code.

---

## 1. Bulletproof Buttons (VML Fallback for Outlook)

CSS-only buttons do not render in Outlook desktop. Every clickable button in an email template must use the VML bulletproof method. There are no exceptions for email format templates.

### Required Button Structure

Use this exact pattern for every button. Replace bracketed values with project-specific content:

```html
<!--[if mso]>
<v:roundrect xmlns:v="urn:schemas-microsoft-com:vml"
             xmlns:w="urn:schemas-microsoft-com:office:word"
             href="{{Link_ButtonURL}}"
             style="height:48px; v-text-anchor:middle; width:200px;"
             arcsize="8%"
             stroke="f"
             fillcolor="#0057A8">
  <w:anchorlock/>
  <center style="color:#ffffff; font-family:Arial, Helvetica, sans-serif; font-size:16px; font-weight:bold;">
    Button Label
  </center>
</v:roundrect>
<![endif]-->
<!--[if !mso]><!-->
<table border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td align="center"
        style="background-color:#0057A8;
               border-radius:4px;
               padding:14px 28px;">
      <a href="{{Link_ButtonURL}}"
         target="_blank"
         style="color:#ffffff;
                font-family:Arial, Helvetica, sans-serif;
                font-size:16px;
                font-weight:bold;
                text-decoration:none;
                display:inline-block;">
        Button Label
      </a>
    </td>
  </tr>
</table>
<!--<![endif]-->
```

### Button Rules
- Minimum button height: **48px** (touch target compliance)
- Minimum button width: **120px**
- Always set `font-weight:bold` on button text
- Always set `text-decoration:none` on button anchor tags
- Always set `display:inline-block` on button anchor tags
- Button background colour must be set on both the VML `fillcolor` attribute AND the `<td>` `background-color` style — they must match exactly
- Button border-radius set via `arcsize` in VML (percentage of height) and `border-radius` in CSS — keep visually consistent
- If the button links to a FormTrak URL token, use `{{Link_ButtonURL}}` placeholder syntax and flag it in a comment

---

## 2. Fallback Font Stacks

Custom and web fonts are not reliably supported across Veeva FormTrak, Outlook, and Gmail. Always use a complete fallback font stack. Never reference a font without safe fallbacks defined.

### Approved Font Stacks

**Sans-serif (default for body copy and UI)**
```css
font-family: Arial, Helvetica, sans-serif;
```

**Sans-serif (alternative, slightly softer)**
```css
font-family: Tahoma, Geneva, Verdana, sans-serif;
```

**Serif (for editorial or formal print contexts)**
```css
font-family: Georgia, 'Times New Roman', Times, serif;
```

**Monospace (for reference codes or data fields only)**
```css
font-family: 'Courier New', Courier, monospace;
```

### Font Size Scale

Use this scale consistently. Never use `rem`, `em`, `vw`, or `%` units for font sizes — use `px` only:

| Use Case              | Size  |
|-----------------------|-------|
| Legal / footnote text | 11px  |
| Caption / label       | 12px  |
| Body copy             | 14px  |
| Secondary heading     | 16px  |
| Section heading       | 20px  |
| Hero / primary heading| 24px–32px |

### Font Rules
- Always declare `font-family`, `font-size`, `line-height`, and `color` together on every `<td>` that contains text — do not rely on inheritance
- Set `line-height` as a unitless multiplier: `line-height:1.5` not `line-height:21px`
- Set `color` explicitly on every text element — never rely on default browser or client colour
- For bold text use `font-weight:bold` — do not use numeric weights (e.g. `font-weight:700`) as these are inconsistently supported

---

## 3. Image Alt Text Rules

Images are blocked by default in many email clients, including Outlook desktop on first load. Every image must be meaningful without being visible. Alt text is not optional.

### Alt Text Standards

| Image Type              | Alt Text Rule                                               |
|-------------------------|-------------------------------------------------------------|
| Brand / product logo    | Exact brand name: `alt="BrandName Logo"`                   |
| Hero or feature image   | Describe the visual content: `alt="Doctor reviewing patient chart"` |
| Decorative spacer       | Empty alt, hide from screen readers: `alt=""`              |
| Product shot            | Product name and form: `alt="ProductName 10mg Tablet"`     |
| Chart or graph          | Describe the data point: `alt="Chart: 74% of patients responded"` |
| Signature field image   | `alt="Signature"`                                           |
| Icon (functional)       | Describe the action: `alt="Download PDF"`                  |
| Icon (decorative only)  | Empty: `alt=""`                                            |

### Image Coding Rules
- Every `<img>` tag must include: `src`, `alt`, `width`, `height`, `border="0"`, and `style="display:block;"`
- Never use `width:100%` on `<img>` tags — set explicit pixel dimensions only
- When an image is the only content of a `<td>`, set `line-height:0; font-size:0;` on the `<td>` to prevent phantom spacing below the image in Outlook
- Always set a background colour on `<td>` cells containing images — this provides a fallback canvas when images are blocked
- If an image contains critical text (e.g. a headline baked into a banner image), that text must also exist as live HTML text outside the image for accessibility and image-blocking fallback

### Image Blocking Fallback Pattern
```html
<td align="center"
    bgcolor="#E8F0F8"
    style="background-color:#E8F0F8; line-height:0; font-size:0;">
  <img src="{{Img_HeroBanner}}"
       alt="ProductName — Proven Results in Clinical Trials"
       width="600"
       height="200"
       border="0"
       style="display:block; max-width:600px;">
</td>
```

---

## 4. Spacing Standards — 8px Scale System

All padding, margin, and spacer dimensions must use multiples of 8px. This creates visual rhythm and prevents inconsistent spacing accumulating across the template.

### The Scale

| Spacing Token | Value | Typical Use                              |
|---------------|-------|------------------------------------------|
| XS            | 8px   | Tight internal padding, icon gaps        |
| S             | 16px  | Standard cell padding, label gaps        |
| M             | 24px  | Section internal breathing room          |
| L             | 32px  | Between content blocks                   |
| XL            | 40px  | Major section separators                 |
| XXL           | 48px  | Top/bottom padding of full-width sections|

### How to Apply Spacing

**Cell padding** — apply directly on `<td>`:
```html
<td style="padding:16px 24px;">
```

**Vertical spacers between sections** — use an empty row, not margins:
```html
<tr>
  <td height="32" style="height:32px; line-height:32px; font-size:0;">&nbsp;</td>
</tr>
```

**Horizontal spacers between columns** — use an empty `<td>`:
```html
<td width="16" style="width:16px;">&nbsp;</td>
```

### Spacing Rules
- Never use `margin` on `<td>` elements — margins are ignored in most email clients on table cells
- Always use `padding` on `<td>` or explicit spacer rows/cells — never rely on `margin`
- For Outlook, always pair `height` attribute with `style="height:Xpx"` on spacer rows — one alone is not reliable
- Always set `line-height` equal to height on spacer rows and add `font-size:0` to prevent Outlook adding extra space

---

## 5. Mobile Stacking Patterns

Veeva FormTrak support for `@media` queries varies by template type and deployment environment. Apply the following approach:

### Before Using Media Queries
- Confirm with `context/veeva_rules.md` whether the current template type supports `@media` queries
- Email (VAE): limited support — test in target client before relying on media queries
- dDA: generally no media query support — design for fixed viewport
- Print: confirm environment before use

### When Media Queries Are Supported — Mobile Stacking Pattern

Place the `<style>` block at the top of the `<body>` and use this pattern to stack two-column layouts on mobile:

```html
<style type="text/css">
  @media only screen and (max-width: 600px) {
    .mobile-stack {
      display: block !important;
      width: 100% !important;
    }
    .mobile-hide {
      display: none !important;
    }
    .mobile-full-width {
      width: 100% !important;
      max-width: 100% !important;
    }
    .mobile-center {
      text-align: center !important;
    }
    .mobile-padding {
      padding: 16px !important;
    }
  }
</style>
```

Apply classes to `<td>` elements:
```html
<td class="mobile-stack"
    width="280"
    style="width:280px; vertical-align:top;">
```

### Mobile Rules
- Touch targets: all tappable elements must be a minimum of **44px × 44px**
- Font sizes on mobile: minimum **14px** for body, **16px** for CTAs — never let mobile inherit a smaller desktop size
- If media queries are not available, design single-column by default — a single-column layout works at all widths without requiring stacking
- Horizontal spacer cells that exist for desktop layout should be collapsed on mobile using `.mobile-hide`

---

## 6. Dark Mode Handling

Dark mode email rendering forces colour inversions in some clients (Apple Mail, Outlook on iOS). Templates must not break or become unreadable in dark mode.

### Dark Mode Risk Areas

| Element                  | Risk                                         | Fix                                                    |
|--------------------------|----------------------------------------------|--------------------------------------------------------|
| White text on white bg   | Text invisible in light mode if bg inverted  | Always set explicit background colour on `<td>`        |
| Black text               | May be inverted to white on dark backgrounds | Set `color` explicitly on every text element           |
| Logo on transparent bg   | May disappear against dark canvas            | Use logo with solid background or provide dark version |
| White background cells   | May be force-inverted to dark                | Add `bgcolor` attribute as well as CSS background      |
| Button colours           | May be desaturated or inverted               | Test against dark mode; provide sufficient contrast    |

### Defensive Dark Mode Coding
- Always declare `bgcolor="#FFFFFF"` as an HTML attribute AND `background-color:#ffffff` as inline CSS on `<td>` cells — some clients only read one or the other
- For elements that must retain their colour in dark mode, use the `data-ogsc` attribute pattern (Outlook dark mode override) where supported:
  ```html
  <td bgcolor="#0057A8"
      style="background-color:#0057A8;"
      data-ogsc="background-color:#0057A8;">
  ```
- Use `meta` tag dark mode opt-out when full template dark mode support is not possible:
  ```html
  <meta name="color-scheme" content="light">
  <meta name="supported-color-schemes" content="light">
  ```
- Never use pure white (`#ffffff`) text on a coloured background without confirming sufficient contrast in both light and dark rendering

### Contrast Minimums
- Body text on white background: minimum **4.5:1** contrast ratio (WCAG AA)
- Large text (18px+ or 14px bold+) on any background: minimum **3:1** contrast ratio
- Button text on button background: minimum **4.5:1** contrast ratio

---

## 7. Table Nesting Strategy

Complex layouts require nested tables. Done wrong, nesting causes Outlook padding errors, ghost spacing, and broken widths. Follow this strategy precisely.

### Nesting Rules
- Nest tables inside `<td>` cells only — never directly inside `<tr>` or another `<table>`
- Every nested table must have its width set explicitly: `width="100%"` if filling the parent cell, or a fixed pixel width if sized independently
- Maximum recommended nesting depth: **3 levels** — wrapper table > section table > content table. Beyond 3 levels, restructure the layout
- Every nested table inherits `cellpadding="0" cellspacing="0" border="0"` unless intentionally overriding

### Standard Nesting Pattern

```html
<!-- Level 1: Full-width wrapper -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td align="center" style="background-color:#f4f4f4;">

      <!-- Level 2: Centred content container -->
      <table width="600" border="0" cellpadding="0" cellspacing="0"
             style="max-width:600px; background-color:#ffffff;">
        <tr>
          <td style="padding:24px;">

            <!-- Level 3: Two-column content layout -->
            <table width="100%" border="0" cellpadding="0" cellspacing="0">
              <tr>
                <td width="270" valign="top" style="width:270px; vertical-align:top;">
                  <!-- Left column content -->
                </td>
                <td width="16" style="width:16px;">&nbsp;</td>
                <td width="270" valign="top" style="width:270px; vertical-align:top;">
                  <!-- Right column content -->
                </td>
              </tr>
            </table>

          </td>
        </tr>
      </table>

    </td>
  </tr>
</table>
```

### Width Calculation Rule
When creating multi-column layouts, widths must always add up correctly:

```
Inner container width = Column 1 + Spacer + Column 2 (+ additional columns and spacers)
Example: 600px = 270px + 16px + 270px + 44px (for padding)
```

Always verify the column maths before finalising a layout. Mismatched widths cause Outlook to reflow the entire layout.

### Common Nesting Mistakes to Avoid
- Setting `padding` on a `<table>` element — always set padding on `<td>`
- Setting `width` as a percentage on a nested table inside a fixed-width cell — use pixels
- Leaving `cellpadding` unset on a nested table — it inherits from the parent and breaks spacing
- Using `valign` or `align` on `<table>` — set these on `<td>` elements only

---

## 8. PDF to HTML Translation

Source templates arrive as PDF briefs. Translating a PDF layout into a Veeva-compliant HTML table structure is a core part of every build. Follow this process every time.

### Step 1 — Analyse the PDF Before Writing Any Code
Before touching HTML, identify and document:
- **Page dimensions** — is this A4, Letter, or a custom size?
- **Column structure** — is the layout single, two, or three column?
- **Section hierarchy** — what are the major content blocks (header, hero, body, ISI, footer)?
- **Typography** — what font sizes and weights are used for headings, body, captions, legal?
- **Colour palette** — list all hex values for backgrounds, text, borders, and buttons
- **Images** — list all images, their approximate dimensions, and whether they contain text
- **FormTrak fields** — identify all areas where dynamic data will appear
- **Interactive elements** — identify buttons, links, and form fields

### Step 2 — Map PDF Sections to HTML Sections

Translate each PDF section to a named HTML section using this mapping:

| PDF Element          | HTML Structure                              |
|----------------------|---------------------------------------------|
| Page header / logo   | `<!-- SECTION: Header -->`                  |
| Hero image / banner  | `<!-- SECTION: Hero -->`                    |
| Intro / headline     | `<!-- SECTION: Intro -->`                   |
| Main body copy       | `<!-- SECTION: Body -->`                    |
| Data table or chart  | `<!-- SECTION: DataTable -->`               |
| Call to action       | `<!-- SECTION: CTA -->`                     |
| ISI / safety info    | `<!-- SECTION: ISI -->`                     |
| Legal / footnotes    | `<!-- SECTION: Legal -->`                   |
| Footer               | `<!-- SECTION: Footer -->`                  |
| Signature block      | `<!-- SECTION: SignatureBlock -->`          |

### Step 3 — Preserve Visual Hierarchy

When translating PDF typography to HTML, maintain the visual weight relationships from the PDF:
- If the PDF uses a large bold headline, use a font size at least 8px larger than the body copy
- If the PDF uses colour to separate sections, replicate with `background-color` on `<td>` rows
- If the PDF has ruled lines between sections, use a `<td>` with `border-bottom` or a 1px-height spacer row with a background colour
- If the PDF uses indented text, replicate with `padding-left` on the `<td>` — not `&nbsp;` characters

### Step 4 — Images From PDF
- Never embed screenshots of PDF pages as images — reconstruct the layout in HTML
- If images from the PDF are provided as separate files, reference them via `{{Img_AssetName}}` tokens
- If images are not yet provided, insert a clearly labelled placeholder:
  ```html
  <td align="center"
      bgcolor="#DDDDDD"
      style="background-color:#DDDDDD; height:200px; font-family:Arial, sans-serif;
             font-size:14px; color:#555555;">
    [IMAGE PLACEHOLDER: HeroBanner — 600×200px]
  </td>
  ```

### Step 5 — Flag Untranslatable Elements
Some PDF elements cannot be directly reproduced in Veeva-compliant HTML. Flag these explicitly:
- Multi-column text flows that require CSS columns or flexbox — restructure as table columns
- Drop shadows or blur effects on images — note as "visual effect not reproducible in Veeva HTML"
- Custom fonts not in the approved stack — note the PDF font and apply the nearest safe fallback
- Overlapping elements or absolute-positioned layers — restructure as a table-based approximation

---

## Session Reminder

> These best practices are active for the entire session.
> Apply them automatically to every code block you generate.
> You do not need to be reminded mid-session — if you produce code that violates any rule in this file, self-correct before outputting it.
>
> ⚠️ **Before delivering any template, run `/checks/email_compatibility.md` and `/checks/veeva_validation.md`.**