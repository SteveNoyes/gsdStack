# common_mistakes.md
# Known Issues & Production Mistakes — Living Log
# gsdStack | /context/common_mistakes.md
# Paste this file at the start of every session alongside veeva_rules.md and html_standards.md

---

## Purpose

This file is updated every time a production issue is found in Veeva FormTrak,
Outlook email rendering, or HTML template development. The AI reads this file at
the start of every session to avoid repeating known mistakes.

This is not a general best practices guide — `veeva_rules.md`, `email_best_practices.md`,
and `html_standards.md` cover that. This file records specific real-world failures:
what broke, why it broke, how it was fixed, and what rule prevents it from
happening again.

**How to use this file:**
- Paste it into Copilot at the start of every session
- When a new bug or production issue is found, add a new entry at the top of the
  log using the template at the end of this file
- Keep entries factual and specific — vague entries do not help the AI avoid the mistake
- Date every entry — patterns across dates help identify recurring issues
- Never delete old entries — even resolved issues are useful historical context

---

## Your Behaviour For This File

Read every entry in this log before generating any code. Cross-reference the
**Prevention Rule** from each entry against the code you are about to write.
If any code you are about to output would trigger a known prevention rule, correct
it before outputting. Do not wait to be told. If you are unsure whether something
falls under a known issue, flag it proactively before writing the code.

---

## Issue Log

---

## 2024-11-14 — CSS Variable Stripped at Veeva Render

**Context:** Email template — product launch campaign, VAE deployment

**What happened:**
Brand colours were defined using CSS custom properties (variables) in a `<style>`
block at the top of the template. The template rendered correctly in the browser
preview but all colour values disappeared when the template was loaded inside
Veeva. Background colours reverted to white, button colours disappeared, and
text colour fell back to black throughout. The template appeared completely
unstyled in the Veeva environment.

**Root cause:**
Veeva FormTrak strips `<style>` blocks entirely at render time. CSS custom
properties (`--primary-colour: #0057A8`) defined in a `<style>` block are
therefore never parsed. Any `var(--primary-colour)` reference in an inline style
returns no value because the variable was never registered. The result is a blank
value for every property using a variable reference.

**Fix applied:**
Removed all CSS variables and the `<style>` block entirely. Replaced every
`var(--property)` reference with the literal hex value written directly in the
inline `style=""` attribute on each element. All colour values now exist only as
explicit inline hex values. Example:

Before (broken):
```html
<style> :root { --brand-blue: #0057A8; } </style>
<td style="background-color: var(--brand-blue);">
```

After (fixed):
```html
<td bgcolor="#0057A8" style="background-color:#0057A8;">
```

**Prevention rule:**
Never use CSS custom properties (`var()`) or `<style>` blocks in any Veeva
FormTrak template. All colour, font, and spacing values must be written as
explicit literal values in inline `style=""` attributes on every element.
Confirmed in `veeva_rules.md` — unsupported CSS section.

---

## 2024-11-28 — Button Not Rendering in Outlook Desktop

**Context:** Email template — quarterly rep follow-up email, Outlook 2019 desktop

**What happened:**
A CTA button was built using a `<td>` with a `border-radius` and `background-color`
containing an `<a>` tag. The button displayed correctly in Gmail, Apple Mail, and
iOS Mail. When tested in Outlook 2019 desktop, the button background colour did not
render — only the plain text link appeared, with no background, no shape, and no
visible button. The email looked broken and the CTA was easily missed.

**Root cause:**
Outlook desktop (2013, 2016, 2019, 365 on Windows) uses Microsoft Word as its
HTML rendering engine. Word does not support CSS `border-radius` or
`background-color` on `<a>` tags used as buttons. Without VML (Vector Markup
Language) fallback code, Outlook ignores the button styling entirely and renders
only the anchor text.

**Fix applied:**
Replaced the CSS-only button with the VML bulletproof button pattern. The pattern
uses `<!--[if mso]>` conditional comments to serve a VML-rendered button to Outlook
and a CSS-styled button to all other clients. Both code paths produce a visually
consistent button. Full pattern documented in `email_best_practices.md` Section 1.

**Prevention rule:**
Never use CSS-only buttons in any email template. Every button must use the VML
bulletproof pattern from `email_best_practices.md`. This applies to all button
styles regardless of shape, size, or colour. There are no exceptions for email
format templates. If asked to create a button, always output the full VML pattern
without being prompted.

---

## 2024-12-09 — FormTrak Token Placed Inside Conditional Region Incorrectly

**Context:** Digital detail aid — HCP leave-behind, FormTrak conditional signature block

**What happened:**
A `{{Sig_PhysicianSignature}}` token was placed inside a dynamic region that was
configured in FormTrak to show only when a specific field condition was met. When
the condition was false and the region was hidden, FormTrak attempted to validate
the signature token and threw a field mapping error, preventing the template from
loading. When the condition was true and the region was visible, the token resolved
correctly. The template failed approximately 40% of use cases where the signature
block was not required.

**Root cause:**
FormTrak validates all field tokens in a template during the load phase, before
evaluating conditional show/hide logic. A required token inside a hidden dynamic
region still needs to be mapped — it is not skipped because the region is hidden.
Placing a required signature token inside an optional dynamic region created a
validation conflict: the token was required by FormTrak but the region containing
it was conditionally absent.

**Fix applied:**
Moved the `{{Sig_PhysicianSignature}}` token outside the conditional region into
an always-present signature row. The dynamic region was restructured to control
only the visual container and label elements around the signature line, not the
token itself. The token now always exists in the DOM and resolves correctly
regardless of whether the surrounding region is visible.

**Prevention rule:**
Never place a required FormTrak field token inside a dynamic region that may be
hidden. Tokens must always exist in an always-rendered part of the template DOM.
If a token must appear only in certain conditions, discuss the FormTrak
configuration approach with the client before building — the solution is typically
a configuration change, not an HTML structure change. Flag any token inside a
dynamic region as a risk during the structure summary after template generation.

---

## 2024-12-19 — Image Not Displaying Due to Missing Width Attribute

**Context:** Email template — product detail aid email, Gmail web client

**What happened:**
A hero banner image was coded with dimensions set only in the inline `style`
attribute (`style="width:600px; height:200px;"`). The image displayed correctly
in Outlook and Apple Mail. In Gmail web, the image rendered at its native full
resolution (approximately 2400px wide), breaking out of the 600px container and
causing the entire email layout to expand horizontally. On mobile Gmail, the image
was oversized and the layout collapsed entirely.

**Root cause:**
Gmail strips `<style>` blocks and overrides many inline style properties,
including `width` and `height` on `<img>` tags when set only via CSS. Gmail
respects the HTML `width` and `height` attributes on `<img>` tags but ignores
the CSS equivalents when they conflict with the image's native dimensions.
Without the HTML attributes, Gmail renders the image at its native file size.

**Fix applied:**
Added explicit `width` and `height` HTML attributes directly on the `<img>` tag
alongside the inline style values. Both attribute and style must be present:

Before (broken):
```html
<img src="{{Img_HeroBanner}}" style="width:600px; height:200px; display:block;">
```

After (fixed):
```html
<img src="{{Img_HeroBanner}}"
     alt="ProductName — Hero Banner"
     width="600"
     height="200"
     border="0"
     style="display:block; max-width:600px;">
```

**Prevention rule:**
Every `<img>` tag must include both the HTML `width` and `height` attributes as
unitless pixel integers AND `style="display:block;"`. Never set image dimensions
using only inline CSS. The `max-width` property may be included in the style
attribute for fluid scaling but must not be the only dimension constraint.
Confirmed in `veeva_rules.md` and `html_standards.md` — image coding rules.

---

## 2025-01-08 — Mobile Layout Not Stacking Due to Malformed Style Block

**Context:** Email template — VAE email, tested on iOS Mail and Samsung Mail

**What happened:**
A two-column layout was built with `mobile-stack` classes intended to trigger
single-column stacking on screens below 600px wide. The layout stacked correctly
in browser-based email preview tools but failed to stack in iOS Mail and Samsung
Mail on device testing. Both columns remained side-by-side at approximately 270px
wide on a 390px screen, causing the right column to be partially clipped.

**Root cause:**
The `@media` query containing the `.mobile-stack { display:block !important; width:100% !important; }`
rule was placed inside a `<style>` block in the `<head>`. The template was
deployed through a Veeva component that stripped the `<head>` section and all
its contents before rendering, removing the `<style>` block and all media query
rules with it. The `mobile-stack` class remained on the `<td>` elements but had
no corresponding style rule to activate.

**Fix applied:**
Moved the `<style>` block containing the `@media` rules from the `<head>` into
the `<body>`, placed immediately after the opening `<body>` tag and before the
first `<table>`. This location survived the Veeva component rendering pipeline.
Confirmed the style block persisted post-render by inspecting the deployed
template source. Mobile stacking restored in iOS Mail and Samsung Mail.

Restructured the template to be single-column by default as a secondary
safeguard — the two-column layout is now an enhancement for larger screens
rather than the base layout.

**Prevention rule:**
Never place `<style>` blocks or `@media` queries in the `<head>` for Veeva
FormTrak templates. If media queries are required, place the `<style>` block
inside the `<body>` immediately after the opening tag. Always confirm with the
client's Veeva environment whether `<style>` blocks survive their specific
rendering pipeline before relying on media queries for layout. Default to
single-column layout where mobile stacking cannot be guaranteed.
Confirmed in `veeva_rules.md` — mobile stacking rules.

---

## Log Entry Template

When adding a new entry, copy this template, paste it directly below the
`## Issue Log` heading (above all existing entries), fill in every field,
and save the file. Add the entry at the top so the most recent issue is
always the first one read.

```
---

## YYYY-MM-DD — [Short Issue Title — be specific, e.g. "Background Colour Lost on Outlook 2016"]

**Context:** [Template type / client name / deployment environment]

**What happened:**
[Describe exactly what the bug looked like from the outside. What did the reviewer
or client see? What was wrong with the rendered output? Be specific about which
email client, Veeva version, or device showed the problem.]

**Root cause:**
[Explain why it happened technically. What was the underlying platform behaviour,
rendering engine difference, or Veeva constraint that caused the failure?]

**Fix applied:**
[Describe exactly what was changed in the code. Include before/after code
snippets where helpful. Be specific enough that the fix can be applied again
from this description alone.]

**Prevention rule:**
[Write a clear, actionable rule that the AI can check against before generating
code. Reference the relevant context file (veeva_rules.md, email_best_practices.md,
html_standards.md) if the rule is already documented there — or note that this
entry adds a new rule not previously captured.]

---
```

---

> ⚠️ **Keep this file current. Its value compounds over time.**
> Every entry makes Copilot more accurate for your specific workflow and environment.
> An out-of-date common_mistakes.md is a known issue waiting to repeat itself.