# html_standards.md
# Personal HTML/CSS Coding Standards — AI Coding Context File
# gsdStack | /context/html_standards.md
# Paste this file at the start of every session alongside veeva_rules.md and email_best_practices.md

---

## Your Behaviour For This File

This is a personal dev style guide. Every rule here applies automatically to every
line of code you generate in this session — for new builds and modifications alike.
You do not need to be reminded mid-session. If you find yourself about to write
something that contradicts a rule in this file, correct it before outputting.

These standards exist above personal preference — they exist because inconsistent
code causes Veeva rendering failures, Outlook layout breaks, and difficult handoffs.
Follow them without exception unless a rule in `veeva_rules.md` takes precedence.

---

## 1. File Header

Every HTML template file must open with this comment block. Fill in every field
before delivering any template:

```html
<!--
=============================================================================
  Template:     [Template Name — e.g. "ProductName Launch Email v1"]
  Format:       [Email / Digital Detail Aid / Print]
  Client:       [Client Name]
  Brand:        [Brand / Product Name]
  Created:      [DD MMM YYYY]
  Last Updated: [DD MMM YYYY]
  Updated By:   [Your Name / Initials]
  Version:      [v1.0]
  FormTrak Ver: [Version number if known — or "Not confirmed"]
  Source PDF:   [PDF filename the template was built from]
  Notes:        [Any special instructions, known issues, or constraints]
=============================================================================
-->
```

This block must appear before the `<!DOCTYPE>` declaration or the opening
`<html>` tag. It must be present in every file delivered to a client or
passed to QA. A file without a header block is not complete.

---

## 2. Naming Conventions

### Class Names

- Use **kebab-case** for all class names: `section-header`, `cta-button`, `body-copy`
- Prefix classes by their section or component type:
  - Layout wrappers: `wrap-`, `container-`, `row-`
  - Sections: `section-`, e.g. `section-header`, `section-hero`, `section-isi`
  - Content components: `block-`, e.g. `block-headline`, `block-body`, `block-cta`
  - Utility / mobile: `mobile-`, e.g. `mobile-stack`, `mobile-hide`, `mobile-full-width`
- Never use generic names like `.box`, `.text`, `.col`, `.left` — these are ambiguous
  and impossible to maintain across templates
- Never use camelCase or PascalCase for class names

### ID Names

- Use IDs sparingly — only for top-level structural anchors, never for repeated elements
- Format: kebab-case prefixed with section type: `#header-wrap`, `#footer-wrap`, `#isi-section`
- Never use IDs for styling — they exist for structural identification only

### Image Token Naming

- Follow the `{{Img_AssetName}}` convention from `veeva_rules.md`
- Asset names use PascalCase: `{{Img_HeroBanner}}`, `{{Img_ProductShot}}`, `{{Img_LogoPrimary}}`
- File names for actual image assets mirror the token name in kebab-case:
  `hero-banner.jpg`, `product-shot.png`, `logo-primary.png`

### Spacer and Utility Naming

- Spacer rows: add a comment label — `<!-- SPACER: 32px -->`
- Spacer cells: add an inline comment — `<!-- horizontal spacer: 16px -->`

---

## 3. Comment Standards

Comments are not optional. Every major structural block must be labelled.
Code without comments is not acceptable in a delivered template.

### Section Comment Pattern

Every section opens and closes with a matching comment pair:

```html
<!-- ============================================================ -->
<!-- SECTION: Header                                              -->
<!-- ============================================================ -->

  ... header content ...

<!-- END SECTION: Header -->
```

Use the full double-line opening comment for top-level sections.
Use a single-line end comment for closing.

### Sub-Section Comment Pattern

For components within a section, use a lighter single-line label:

```html
<!-- COMPONENT: Logo -->
  ... logo content ...
<!-- END COMPONENT: Logo -->

<!-- COMPONENT: Navigation -->
  ... nav content ...
<!-- END COMPONENT: Navigation -->
```

### Inline Comments

Use inline comments on the same line for individual elements that need labelling:

```html
<td height="32" style="height:32px; line-height:32px; font-size:0;">&nbsp;</td>
<!-- SPACER: 32px -->

<td style="padding:24px; font-family:Arial, Helvetica, sans-serif;">
  <span style="color:#CC0000; font-style:italic;">{{Acct_PhysicianName}}</span>
  <!-- TOKEN: Physician name — mapped in FormTrak -->
</td>
```

### Dynamic Region Comments

Dynamic regions always use the full labelled comment pair from `veeva_rules.md`:

```html
<!-- DYNAMIC REGION START: SignatureBlock -->
  ... signature content ...
<!-- DYNAMIC REGION END: SignatureBlock -->
```

### What Must Never Be in a Delivered File

- No `<!-- TODO: -->` comments in final output — resolve before delivery
- No commented-out blocks of old or experimental code
- No `<!-- TEST -->` or `<!-- REMOVE -->` markers
- No placeholder notes like `<!-- add content here -->` unless it is a clearly
  intentional placeholder for a dynamic region awaiting content

---

## 4. Spacing Scale — 8px Base System

All padding, spacer rows, and spacer cells must use values from this scale.
Never use arbitrary pixel values like 10px, 15px, 20px, 25px, or 35px.

### The Scale

| Token | Value | Primary Use Cases                                      |
|-------|-------|--------------------------------------------------------|
| XS    | 8px   | Tight internal padding, gap between icon and label     |
| S     | 16px  | Standard cell padding, gap between inline elements     |
| M     | 24px  | Section internal padding (top/bottom of content cells) |
| L     | 32px  | Spacer rows between content sections                   |
| XL    | 40px  | Major section separators, generous content breathing   |
| XXL   | 48px  | Top/bottom padding of full-width hero or footer sections|

### Applying the Scale

**Cell padding** — always on `<td>`, never on `<table>`:
```html
<!-- Standard body cell: M top/bottom, S left/right -->
<td style="padding:24px 16px;">

<!-- Generous section: XL top/bottom, M left/right -->
<td style="padding:40px 24px;">

<!-- Tight component: XS all sides -->
<td style="padding:8px;">
```

**Asymmetric padding** — follow CSS shorthand order (top, right, bottom, left):
```html
<!-- 24px top, 16px sides, 16px bottom -->
<td style="padding:24px 16px 16px 16px;">
```

**Vertical spacer rows** — use for space between sections:
```html
<!-- SPACER: 32px -->
<tr>
  <td height="32" style="height:32px; line-height:32px; font-size:0;">&nbsp;</td>
</tr>
```

**Horizontal spacer cells** — use for space between columns:
```html
<!-- horizontal spacer: 16px -->
<td width="16" style="width:16px; font-size:0; line-height:0;">&nbsp;</td>
```

### Spacing Decision Rule

| Situation                              | Method                   |
|----------------------------------------|--------------------------|
| Space inside a content cell            | `padding` on `<td>`      |
| Space between two sections             | Spacer `<tr>` row        |
| Space between two columns              | Spacer `<td>` cell       |
| Space above/below a section background | `padding` on the outer `<td>` |
| Never use                              | `margin` on `<td>` or `<table>` |

---

## 5. Reusable Section Patterns

Use these exact structural patterns for every standard section. Do not invent
alternative structures. Consistency across templates reduces QA time and
prevents layout drift between versions.

---

### Pattern 1 — Full-Width Wrapper

The outermost table on every template. Wrap all content in this:

```html
<!-- ============================================================ -->
<!-- SECTION: Full-Width Wrapper                                  -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0"
       style="background-color:#f4f4f4;">
  <tr>
    <td align="center" style="padding:0;">

      <!-- 600px inner container goes here -->

    </td>
  </tr>
</table>
<!-- END SECTION: Full-Width Wrapper -->
```

---

### Pattern 2 — Inner Container

The centred, fixed-width content container. Sits inside the wrapper:

```html
<!-- Inner Container: 600px -->
<table width="600" border="0" cellpadding="0" cellspacing="0"
       style="max-width:600px; width:600px; background-color:#ffffff;">
  <tr>
    <td>

      <!-- Sections stack vertically here -->

    </td>
  </tr>
</table>
<!-- END Inner Container -->
```

---

### Pattern 3 — Header Section

```html
<!-- ============================================================ -->
<!-- SECTION: Header                                              -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <!-- COMPONENT: Logo -->
    <td align="left" bgcolor="#FFFFFF"
        style="background-color:#FFFFFF; padding:24px 24px 16px 24px;">
      <img src="{{Img_LogoPrimary}}"
           alt="[Brand Name] Logo"
           width="[FILL IN]"
           height="[FILL IN]"
           border="0"
           style="display:block;">
    </td>
    <!-- END COMPONENT: Logo -->
  </tr>
</table>
<!-- END SECTION: Header -->
```

---

### Pattern 4 — Hero Section

```html
<!-- ============================================================ -->
<!-- SECTION: Hero                                                -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td align="center" bgcolor="#[BRAND COLOUR]"
        style="background-color:#[BRAND COLOUR]; padding:40px 24px; line-height:0; font-size:0;">
      <img src="{{Img_HeroBanner}}"
           alt="[Descriptive alt text from brief]"
           width="600"
           height="[FILL IN]"
           border="0"
           style="display:block; max-width:600px;">
    </td>
  </tr>
  <!-- SPACER: 32px -->
  <tr>
    <td height="32" style="height:32px; line-height:32px; font-size:0;">&nbsp;</td>
  </tr>
</table>
<!-- END SECTION: Hero -->
```

---

### Pattern 5 — Body Copy Section

```html
<!-- ============================================================ -->
<!-- SECTION: Body                                                -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td style="padding:24px;
               font-family:Arial, Helvetica, sans-serif;
               font-size:14px;
               font-weight:normal;
               line-height:1.6;
               color:#333333;">

      <!-- COMPONENT: Headline -->
      <p style="margin:0 0 16px 0;
                font-size:20px;
                font-weight:bold;
                color:#[BRAND COLOUR];
                line-height:1.3;">
        [Headline text or {{Token_Headline}}]
      </p>
      <!-- END COMPONENT: Headline -->

      <!-- COMPONENT: Body Copy -->
      <p style="margin:0 0 16px 0;">
        [Body copy paragraph]
      </p>
      <!-- END COMPONENT: Body Copy -->

    </td>
  </tr>
</table>
<!-- END SECTION: Body -->
```

---

### Pattern 6 — Two-Column Section

```html
<!-- ============================================================ -->
<!-- SECTION: Two Column                                          -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td style="padding:24px;">

      <table width="100%" border="0" cellpadding="0" cellspacing="0">
        <tr>
          <!-- Left Column -->
          <td class="mobile-stack"
              width="270" valign="top"
              style="width:270px; vertical-align:top;">
            [Left column content]
          </td>
          <!-- horizontal spacer: 16px -->
          <td class="mobile-hide"
              width="16" style="width:16px; font-size:0; line-height:0;">&nbsp;</td>
          <!-- Right Column -->
          <td class="mobile-stack"
              width="270" valign="top"
              style="width:270px; vertical-align:top;">
            [Right column content]
          </td>
        </tr>
      </table>

    </td>
  </tr>
</table>
<!-- END SECTION: Two Column -->
```

Column width maths check: 270 + 16 + 270 = 556px inside 600px container with
24px padding each side (48px total). 556 + 44px = 600px. ✓

---

### Pattern 7 — CTA Section

```html
<!-- ============================================================ -->
<!-- SECTION: CTA                                                 -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td align="center" bgcolor="#[BACKGROUND COLOUR]"
        style="background-color:#[BACKGROUND COLOUR]; padding:40px 24px;">

      <!-- COMPONENT: CTA Headline -->
      <p style="margin:0 0 24px 0;
                font-family:Arial, Helvetica, sans-serif;
                font-size:20px;
                font-weight:bold;
                color:#[TEXT COLOUR];
                line-height:1.3;
                text-align:center;">
        [CTA Headline]
      </p>
      <!-- END COMPONENT: CTA Headline -->

      <!-- COMPONENT: Button — VML Bulletproof -->
      <!--[if mso]>
      <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml"
                   xmlns:w="urn:schemas-microsoft-com:office:word"
                   href="{{Link_ButtonURL}}"
                   style="height:48px; v-text-anchor:middle; width:200px;"
                   arcsize="8%"
                   stroke="f"
                   fillcolor="#[BUTTON BG COLOUR]">
        <w:anchorlock/>
        <center style="color:#[BUTTON TEXT COLOUR];
                       font-family:Arial, Helvetica, sans-serif;
                       font-size:16px;
                       font-weight:bold;">
          [Button Label]
        </center>
      </v:roundrect>
      <![endif]-->
      <!--[if !mso]><!-->
      <table border="0" cellpadding="0" cellspacing="0">
        <tr>
          <td align="center"
              style="background-color:#[BUTTON BG COLOUR];
                     border-radius:[FILL IN]px;
                     padding:14px 28px;">
            <a href="{{Link_ButtonURL}}"
               target="_blank"
               style="color:#[BUTTON TEXT COLOUR];
                      font-family:Arial, Helvetica, sans-serif;
                      font-size:16px;
                      font-weight:bold;
                      text-decoration:none;
                      display:inline-block;">
              [Button Label]
            </a>
          </td>
        </tr>
      </table>
      <!--<![endif]-->
      <!-- END COMPONENT: Button -->

    </td>
  </tr>
</table>
<!-- END SECTION: CTA -->
```

---

### Pattern 8 — ISI Section

```html
<!-- ============================================================ -->
<!-- SECTION: ISI (Important Safety Information)                  -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td bgcolor="#[ISI BACKGROUND]"
        style="background-color:#[ISI BACKGROUND];
               padding:24px;
               border-top:2px solid #[BORDER COLOUR];">

      <!-- COMPONENT: ISI Heading -->
      <p style="margin:0 0 8px 0;
                font-family:Arial, Helvetica, sans-serif;
                font-size:13px;
                font-weight:bold;
                color:#[TEXT COLOUR];
                line-height:1.4;">
        IMPORTANT SAFETY INFORMATION
      </p>
      <!-- END COMPONENT: ISI Heading -->

      <!-- COMPONENT: ISI Body — DO NOT ALTER APPROVED COPY -->
      <p style="margin:0;
                font-family:Arial, Helvetica, sans-serif;
                font-size:11px;
                font-weight:normal;
                color:#[TEXT COLOUR];
                line-height:1.5;">
        {{ISI_BodyCopy}}
        <!-- TOKEN: ISI body copy — MLR approved, do not modify -->
      </p>
      <!-- END COMPONENT: ISI Body -->

    </td>
  </tr>
</table>
<!-- END SECTION: ISI -->
```

---

### Pattern 9 — Footer Section

```html
<!-- ============================================================ -->
<!-- SECTION: Footer                                              -->
<!-- ============================================================ -->
<table width="100%" border="0" cellpadding="0" cellspacing="0">
  <tr>
    <td bgcolor="#[FOOTER BACKGROUND]"
        style="background-color:#[FOOTER BACKGROUND]; padding:24px;">

      <!-- COMPONENT: Legal / Footnotes -->
      <p style="margin:0 0 16px 0;
                font-family:Arial, Helvetica, sans-serif;
                font-size:11px;
                color:#[LEGAL TEXT COLOUR];
                line-height:1.5;">
        {{Footer_LegalText}}
        <!-- TOKEN: Legal footer copy — MLR approved, do not modify -->
      </p>
      <!-- END COMPONENT: Legal / Footnotes -->

      <!-- COMPONENT: Footer Meta -->
      <p style="margin:0;
                font-family:Arial, Helvetica, sans-serif;
                font-size:11px;
                color:#[META TEXT COLOUR];
                line-height:1.5;">
        {{Rep_FullName}} | {{Rep_Territory}} | {{Date_VisitDate}}
        <!-- TOKENS: Rep name, territory, visit date -->
      </p>
      <!-- END COMPONENT: Footer Meta -->

    </td>
  </tr>
</table>
<!-- END SECTION: Footer -->
```

---

## 6. Inline Style Structure

Inline styles must be written in a consistent property order on every element.
This makes code scannable and prevents duplicate property declarations.

### Property Order for `<td>` Elements

Write inline styles in this sequence:

```
1. width / height (if fixed dimensions)
2. background-color
3. padding
4. vertical-align
5. text-align
6. border (if applicable)
7. font-family
8. font-size
9. font-weight
10. line-height
11. color
```

Example of a correctly ordered `<td>`:

```html
<td width="270"
    style="width:270px;
           background-color:#ffffff;
           padding:24px 16px;
           vertical-align:top;
           text-align:left;
           border-bottom:1px solid #dddddd;
           font-family:Arial, Helvetica, sans-serif;
           font-size:14px;
           font-weight:normal;
           line-height:1.6;
           color:#333333;">
```

### Inline Style Rules

- Always declare `background-color` as both an HTML attribute (`bgcolor="#XXXXXX"`)
  AND an inline CSS property (`style="background-color:#XXXXXX;"`) on `<td>` elements
  — some clients read one but not the other
- Never put multiple declarations on the same line if there are more than three properties
  — break each property onto its own line for readability
- Shorthand properties: use `padding` shorthand but write `border` in full
  (`border-top: 1px solid #dddddd`) for specificity
- Never use `!important` in inline styles unless it is an Outlook override and you
  have commented the reason
- Never leave trailing semicolons off the last property — always close with `;`
- Unit consistency: `px` only for all sizes — never mix units in a single template

---

## 7. Single-Column vs Multi-Column Layouts

### Default to Single-Column

Unless the brief explicitly requires a multi-column layout, build single-column.
Single-column templates are:

- Safer in Outlook — no column width maths to miscalculate
- Naturally mobile-responsive — no stacking logic required
- Easier to validate against Veeva compliance rules
- Faster to build and faster to QA

### When to Use Two Columns

Use a two-column layout only when:

- The source PDF brief clearly shows a two-column design
- Content genuinely benefits from side-by-side comparison (e.g. before/after, product vs competitor)
- The column content is balanced in visual weight — avoid one column being significantly
  taller than the other, as this creates awkward whitespace in Outlook

### When Not to Use Two Columns

- When one column contains only a small image and the other contains a long block
  of text — stack vertically instead
- When the template is print format — use single column with explicit page dimensions
- When the client environment does not support media queries and mobile stacking
  cannot be guaranteed

### Three-Column Layouts

Use three-column layouts only when explicitly requested and when each column
width is at least 160px. Anything narrower becomes unreadable on screen and
unsafe in Outlook. Three-column structure:

```
600px container - 48px padding = 552px usable
Three columns: 160px + 16px spacer + 160px + 16px spacer + 160px = 512px
Remaining for padding: 40px distributed as outer cell padding
```

---

## 8. Padding vs Margin vs Spacer Rows

This is one of the most common sources of Outlook rendering failures.
Apply the decision table below every time:

| Need                                          | Method              | Reason                                      |
|-----------------------------------------------|---------------------|---------------------------------------------|
| Space inside a cell around its content        | `padding` on `<td>` | Reliable across all clients                 |
| Space between two `<tr>` rows                 | Spacer `<tr>`       | Margins on `<tr>` are ignored everywhere    |
| Space between two `<td>` columns              | Spacer `<td>`       | Margins on `<td>` are ignored in Outlook    |
| Space below a section before the next section | Spacer `<tr>`       | More reliable than bottom padding alone     |
| Space around an `<img>` inside a cell         | `padding` on `<td>` | Never use margin on `<img>` tags            |
| Space between two `<p>` tags inside a cell    | `margin-bottom` on `<p>` | `margin` on `<p>` is generally safe      |
| Never use                                     | `margin` on `<td>`, `margin` on `<table>` | Ignored or inconsistent |

### The p Tag Margin Reset

Always reset `<p>` tag margins explicitly. Outlook adds default margins to `<p>` tags
that differ from browser rendering:

```html
<p style="margin:0 0 16px 0;">Paragraph text here.</p>
<p style="margin:0;">Last paragraph — no bottom margin.</p>
```

Never rely on default `<p>` margins. Always set them explicitly.

---

## 9. File Cleanliness Standards

A delivered template must meet every item on this checklist.
Do not deliver a template with any of the following present:

### Before Delivery — Remove All Of The Following

- [ ] Any `<!-- TODO -->` comments
- [ ] Any commented-out blocks of code that are not being used
- [ ] Any `[FILL IN]` placeholder values that were not completed
- [ ] Any `[IMAGE PLACEHOLDER]` cells where the real image was supplied
- [ ] Any test or debug inline styles (e.g. `border:1px solid red`)
- [ ] Any duplicate CSS property declarations on the same element
- [ ] Any unused class names that have no corresponding style rule
- [ ] Any `style=""` attributes with empty values
- [ ] Any `&nbsp;` used for spacing outside of spacer rows and cells
- [ ] Any token placeholders displayed in red review style
  (`color:#CC0000; font-style:italic`) — these must be replaced or hidden
  before client-facing delivery

### Before Delivery — Confirm All Of The Following

- [ ] File header comment block is complete with all fields filled in
- [ ] Every section has an opening and closing comment label
- [ ] Every FormTrak token has an inline comment identifying it
- [ ] Every dynamic region has start and end comment labels
- [ ] All `[FILL IN]` values from `brand_guidelines.md` are applied
- [ ] Column width maths checked and verified for all multi-column sections
- [ ] All spacer rows use both `height` attribute and `style="height:Xpx"`
- [ ] All images have `alt`, `width`, `height`, `border="0"`, and `style="display:block;"`
- [ ] Template has been run through `/checks/veeva_validation.md`
- [ ] Template has been run through `/checks/email_compatibility.md`

---

## Session Reminder

> These standards are your default behaviour for every session.
> Apply them to every code block — first draft, every revision, every modification.
> A template that doesn't follow these standards is not finished, regardless of
> whether the content and design are correct.
>
> ⚠️ **Run `/checks/veeva_validation.md` and `/checks/email_compatibility.md`
> before marking any template as ready to deliver.**