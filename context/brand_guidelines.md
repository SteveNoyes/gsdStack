# brand_guidelines.md
# Brand Guidelines — Client Context File
# gsdStack | /context/brand_guidelines.md
# Paste this file at the start of every session alongside veeva_rules.md and email_best_practices.md

---

> ⚠️ **COMPLETE THIS FILE BEFORE STARTING ANY TEMPLATE WORK FOR A NEW CLIENT.**
> Every placeholder marked `[FILL IN]` must be completed before pasting into Copilot.
> Reference this file throughout the project. If brand assets or guidelines change
> mid-project, update this file and re-paste into your Copilot session.

---

## Project Information

| Field             | Value                       |
|-------------------|-----------------------------|
| Client Name       | [FILL IN]                   |
| Brand / Product   | [FILL IN]                   |
| Project Name      | [FILL IN]                   |
| Template Type     | [Email / dDA / Print / All] |
| Date Last Updated | [FILL IN]                   |
| Completed By      | [FILL IN]                   |

---

## Your Behaviour For This File

Read every value in this file and apply it automatically to all code you generate
in this session. Do not use placeholder colours, generic fonts, or default button
styles — use only the values defined here. If a value is marked `[FILL IN]` and
has not been completed, stop and ask for it before writing any code that requires it.

---

## 1. Colour Palette

### Primary Colours

| Role            | Colour Name | Hex        | Use Case                               |
|-----------------|-------------|------------|----------------------------------------|
| Primary Brand   | [FILL IN]   | #[FILL IN] | Headlines, primary buttons, key UI     |
| Primary Dark    | [FILL IN]   | #[FILL IN] | Borders, emphasis, hover states        |
| Primary Light   | [FILL IN]   | #[FILL IN] | Backgrounds, tints, section fills      |

### Secondary Colours

| Role            | Colour Name | Hex        | Use Case                               |
|-----------------|-------------|------------|----------------------------------------|
| Secondary Brand | [FILL IN]   | #[FILL IN] | Accents, secondary buttons, dividers   |
| Secondary Dark  | [FILL IN]   | #[FILL IN] | Supporting text, secondary borders     |
| Secondary Light | [FILL IN]   | #[FILL IN] | Subtle backgrounds, alternating rows   |

### Neutral Colours

| Role              | Hex        | Use Case                                          |
|-------------------|------------|---------------------------------------------------|
| Body Text         | #[FILL IN] | All paragraph and body copy                       |
| Heading Text      | #[FILL IN] | H1, H2, primary headlines                         |
| Subheading Text   | #[FILL IN] | H3, labels, captions                              |
| Light Background  | #[FILL IN] | Page background, alternate section fill           |
| Border / Divider  | #[FILL IN] | Ruled lines, table borders, section separators    |
| White             | #FFFFFF    | Primary cell background, text on dark backgrounds |

### Colour Application Rules

- Primary button background: `#[FILL IN]`
- Primary button text colour: `#[FILL IN]`
- Secondary button background: `#[FILL IN]`
- Secondary button text colour: `#[FILL IN]`
- Inline link colour: `#[FILL IN]`
- Do NOT use these colours in any template for this client: `[FILL IN]`

---

## 2. Typography

### Primary Typeface

| Property         | Value                                                    |
|------------------|----------------------------------------------------------|
| Font Name        | [FILL IN]                                                |
| CSS Declaration  | '[FILL IN]', [FILL IN fallback], sans-serif              |
| Weights Used     | [e.g. Regular 400 / Bold 700]                            |
| Veeva Safe       | [Yes / No — if No, use fallback stack only]              |

### Fallback Font Stack

If the primary font is unavailable or not Veeva-safe, apply this fallback stack exactly:

```
font-family: [FILL IN fallback 1], [FILL IN fallback 2], sans-serif;
```

If no client fallback is specified, default to:

```
font-family: Arial, Helvetica, sans-serif;
```

### Type Scale

Apply this scale consistently across all templates. Do not deviate without
explicit instruction. All sizes in `px` only — no `rem`, `em`, or `%`.

| Element             | Size       | Weight     | Colour     | Line Height |
|---------------------|------------|------------|------------|-------------|
| H1 / Hero Headline  | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.2         |
| H2 / Section Title  | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.3         |
| H3 / Subheading     | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.4         |
| Body Copy           | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.6         |
| Caption / Label     | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.4         |
| Legal / Footnote    | [FILL IN]px| [FILL IN]  | #[FILL IN] | 1.4         |

### Typography Rules

- Always declare `font-family`, `font-size`, `font-weight`, `line-height`, and
  `color` together on every `<td>` containing text — never rely on inheritance
- Use `font-weight:bold` for bold — not numeric weights unless confirmed supported
- Minimum body copy size: **14px**
- Minimum legal / footnote size: **11px** — never go below this
- Letter spacing, text-transform, or other typographic treatments:
  [FILL IN — or "None specified, do not apply"]

---

## 3. Logo Usage

### Logo Asset Details

| Property             | Value                                              |
|----------------------|----------------------------------------------------|
| Primary Logo File    | [FILL IN — filename or token e.g. {{Img_Logo}}]    |
| Logo Format          | [FILL IN — e.g. PNG with transparent background]   |
| Logo Dimensions      | [FILL IN — e.g. 180px wide × 60px tall]            |
| Dark Version Available | [Yes / No]                                       |
| Dark Logo File       | [FILL IN — or "N/A"]                               |

### Clearspace Rule

Maintain a minimum clearspace around the logo on all sides equal to:

```
[FILL IN — e.g. "The height of the capital letter in the logo wordmark"
           or "Minimum 16px on all sides"
           or "Minimum 24px top and bottom, 16px left and right"]
```

Never place any text, image, or graphic element within the clearspace zone.

### Logo Placement Rules

- Standard placement: [FILL IN — e.g. "Top left of header cell"]
- Alignment: [FILL IN — e.g. "Left-aligned" / "Centred"]
- Logo must always sit on this background colour: `#[FILL IN]`
- Logo must never be placed on these backgrounds: [FILL IN]
- Logo must never be stretched, skewed, recoloured, or rotated
- Always include `alt="[FILL IN — Brand Name] Logo"` on the logo `<img>` tag
- Logo cell coding pattern:

```html
<td align="[left / center]"
    bgcolor="#[FILL IN]"
    style="background-color:#[FILL IN]; padding:[FILL IN]px;">
  <img src="{{Img_Logo}}"
       alt="[FILL IN Brand Name] Logo"
       width="[FILL IN]"
       height="[FILL IN]"
       border="0"
       style="display:block;">
</td>
```

---

## 4. Button Styles

### Primary Button

| Property       | Value                                      |
|----------------|--------------------------------------------|
| Background     | #[FILL IN]                                 |
| Text Colour    | #[FILL IN]                                 |
| Font Size      | [FILL IN]px                                |
| Font Weight    | [FILL IN — e.g. bold]                      |
| Border Radius  | [FILL IN]px                                |
| Padding        | [FILL IN]px top/bottom × [FILL IN]px left/right |
| Min Height     | 48px (touch target minimum — do not go below) |
| Min Width      | [FILL IN]px                                |
| Border         | [FILL IN — e.g. "None" or "2px solid #XXXXXX"] |
| VML Arc Size   | [FILL IN]% (border-radius ÷ button height × 100) |

### Secondary Button

| Property       | Value                                      |
|----------------|--------------------------------------------|
| Background     | #[FILL IN]                                 |
| Text Colour    | #[FILL IN]                                 |
| Font Size      | [FILL IN]px                                |
| Font Weight    | [FILL IN]                                  |
| Border Radius  | [FILL IN]px                                |
| Padding        | [FILL IN]px top/bottom × [FILL IN]px left/right |
| Border         | [FILL IN — e.g. "2px solid #XXXXXX"]       |

### Button Rules

- Always use the VML bulletproof button pattern from `email_best_practices.md`
- Never use CSS-only buttons — they will not render in Outlook
- Button text must always be a single line where possible — avoid wrapping
- All button links use FormTrak token: `{{Link_ButtonURL}}` unless otherwise specified
- Do not add underline to button text: `text-decoration:none`

---

## 5. Imagery

### Approved Image Style

Describe the visual style of imagery approved for this client's templates:

- **Photography style:** [FILL IN — e.g. "Clinical and professional, no lifestyle imagery"
  / "Warm, patient-centred photography" / "Abstract scientific imagery only"]
- **Illustration style:** [FILL IN — e.g. "Flat vector icons only" / "None approved"
  / "Medical diagrams in brand colour palette"]
- **Colour treatment:** [FILL IN — e.g. "Full colour" / "Brand colour overlay permitted"
  / "Greyscale with primary brand colour accent"]
- **Image tone:** [FILL IN — e.g. "Optimistic and modern" / "Clinical and authoritative"]
- **Subjects approved:** [FILL IN — e.g. "Healthcare professionals only, no patients"]
- **Subjects not approved:** [FILL IN — e.g. "No children, no images of illness or suffering"]

### Image Technical Rules

- All images supplied as: [FILL IN — e.g. "PNG / JPG / SVG"]
- Maximum image file size: [FILL IN — e.g. "200KB per image"]
- Retina assets provided: [Yes / No]
- If retina: supply at 2× dimensions, set HTML `width` and `height` at 1× display size
- Image tokens follow naming convention: `{{Img_[AssetName]}}` — e.g. `{{Img_HeroBanner}}`
- All images must have descriptive alt text — see `email_best_practices.md` for alt text rules
- Images must never contain the only instance of critical information — all key content
  must also exist as live HTML text

### Image Placeholder Style

When images are not yet supplied, use this placeholder pattern:

```html
<td align="center"
    bgcolor="#[FILL IN light background]"
    style="background-color:#[FILL IN]; height:[FILL IN]px;
           font-family:Arial, Helvetica, sans-serif;
           font-size:13px; color:#666666;">
  [IMAGE PLACEHOLDER: AssetName — WIDTHxHEIGHT px]
</td>
```

---

## 6. Tone and Voice

### Brand Voice Summary

[FILL IN — Write 2–4 sentences describing the overall brand tone.
Example: "This brand communicates with clinical authority and quiet confidence.
Copy is factual, evidence-led, and respects the intelligence of the HCP audience.
Avoid hype, superlatives, and consumer-style enthusiasm."]

### Tone Attributes

| Attribute        | Description                                              |
|------------------|----------------------------------------------------------|
| Formality        | [FILL IN — e.g. Formal / Semi-formal / Conversational]   |
| Personality      | [FILL IN — e.g. Authoritative / Empathetic / Scientific] |
| Point of View    | [FILL IN — e.g. Second person "you" / Third person]      |
| Reading Level    | [FILL IN — e.g. HCP audience, clinical language accepted]|

### Copy Rules

- Approved terms for the product/brand: [FILL IN — list any required terminology]
- Terms to avoid: [FILL IN — list any prohibited words or phrases]
- Abbreviations: [FILL IN — e.g. "Always spell out on first use, then abbreviate"]
- Claims and references: [FILL IN — e.g. "All efficacy claims must carry a superscript
  reference number linked to the approved reference list"]
- Safety statements: [FILL IN — e.g. "ISI must appear in every email template at minimum
  9px / must link to full PI"]
- Regulatory note: [FILL IN — e.g. "All copy is MLR approved — do not alter wording
  without re-approval"]

---

## 7. Client-Specific Do's and Don'ts

### ✅ Do

- [FILL IN — e.g. "Always include the indication statement in the header area"]
- [FILL IN — e.g. "Use the approved product image from the asset library only"]
- [FILL IN — e.g. "Include the black box warning in every email template"]
- [FILL IN — add as many rows as needed]

### ❌ Don't

- [FILL IN — e.g. "Do not use competitor brand names anywhere in the template"]
- [FILL IN — e.g. "Do not alter the ISI text — it is legally approved copy"]
- [FILL IN — e.g. "Do not use drop shadows or visual effects not in brand guidelines"]
- [FILL IN — e.g. "Do not place the logo on any background other than white or primary light"]
- [FILL IN — add as many rows as needed]

### Known Platform Issues for This Client

Document any Veeva, Outlook, or FormTrak issues specific to this client's environment:

- [FILL IN — e.g. "Client's Veeva instance does not support media queries — single column only"]
- [FILL IN — e.g. "Client email deployment uses Outlook 2016 — test against this version specifically"]
- [FILL IN — e.g. "FormTrak field token prefix for this client is 'CLT_' not the default naming"]
- [FILL IN — or "None identified yet — update as issues are discovered"]

---

## 8. Copilot Instruction Summary

When this file has been read, apply the following automatically in every code block
you generate for this session:

- Use colour values from **Section 1** for all backgrounds, text, borders, and buttons
- Use font stack and type scale from **Section 2** for all text elements
- Apply logo dimensions and placement from **Section 3** to the header section
- Use button values from **Section 4** in every VML button generated
- Apply image style rules from **Section 5** to all image elements and placeholders
- Follow tone and copy rules from **Section 6** for any copy suggestions or placeholder text
- Respect all items listed in **Section 7** — check against the Don't list before finalising output

If any `[FILL IN]` value is still present in this file when pasted, stop and ask for
the missing value before writing code that depends on it.

---

> ⚠️ **Reminder: Complete every `[FILL IN]` before pasting this file into Copilot.**
> An incomplete brand_guidelines.md will result in Copilot making assumptions.
> Assumptions in brand work cause rework. Fill it in first.