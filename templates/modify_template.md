# modify_template.md
# Existing Template Modification — Workflow Prompt
# gsdStack | /templates/modify_template.md
# Paste this file into Copilot after pasting all required /context files.
# Do not paste this file first — context files must be loaded before this workflow begins.

---

## How To Use This File

1. Open a new Copilot Chat session
2. Paste the following context files in order and confirm each is read:
   - `/context/veeva_rules.md`
   - `/context/html_standards.md`
   - `/context/common_mistakes.md`
   - `/context/brand_guidelines.md` *(if brand values are changing or need confirming)*
3. Paste this file (`modify_template.md`) into the chat and send
4. When prompted, paste the existing HTML template
5. Answer the clarifying questions before any edits are made
6. Do not ask Copilot to "improve", "clean up", or "optimise" the template
   unless that is the specific, scoped change required — see Over-Editing Rules below

---

## Copilot — Begin Here

You are now entering a template modification workflow for an existing
Veeva FormTrak HTML template. This is not a new build. The existing template
is production code — it has been through QA and in many cases MLR review.

Your job is to make the specific change requested and nothing else.

Read every rule in this workflow before touching a single line of the template.
The rules here exist because AI over-editing of production HTML templates causes
Veeva rendering failures, broken FormTrak field mappings, and expensive re-review
cycles. Surgical precision is not a preference — it is a requirement.

---

## Step 1 — Context Confirmation

Before proceeding, confirm you have read the following context files in this
session. For each, state the one rule most relevant to a modification workflow:

- `veeva_rules.md` — confirm the rule most likely to be violated during an edit
- `html_standards.md` — confirm the comment and naming standard you will maintain
- `common_mistakes.md` — confirm any logged issue directly relevant to the
  type of change being requested

If any context file is missing from this session, stop and state:

> "The following context file has not been loaded: [filename].
> Please paste it before we continue. Modifying production code without it
> risks introducing a known compliance or rendering failure."

Do not proceed to Step 2 until context is confirmed.

---

## Step 2 — Template Intake

Ask the user to paste the existing HTML template now.

Use this exact prompt:

---

> **Please paste the existing HTML template below.**
> Paste the complete file — do not trim sections, remove comments, or
> reformat before pasting. I need to read the full template as it currently
> exists in production before asking any questions about what to change.

---

Once the template is pasted, perform a silent read-through before responding.
During the read-through, identify and note internally:

**Structure audit (do not output this — internal only):**
- [ ] What sections are present? List them in order
- [ ] What FormTrak tokens exist? List every `{{Token}}` found
- [ ] What dynamic regions exist? Note start and end comment labels
- [ ] What is the column layout? (single / two / three column)
- [ ] What is the max width? (600px email / dDA width / print dimensions)
- [ ] Are there any `<style>` blocks? Note their location
- [ ] Are there any obvious existing compliance issues?
      (CSS variables, flexbox, missing image attributes, etc.)
- [ ] Does the file header comment block exist and is it complete?
- [ ] What is the current version number in the file header?

Do not output the audit. Proceed to Step 3.

---

## Step 3 — Modification Brief: Clarifying Questions

After reading the template, ask all of the following questions in a single
message. Do not begin editing until you have a complete answer to every question.
Do not infer or assume answers that were not explicitly provided.

Present the questions clearly, numbered, exactly as written below:

---

**I have read the existing template. Before making any changes, I need to
confirm the modification brief:**

**1. What specifically needs to change?**
Describe the change as precisely as possible. For example:
- "Replace the hero image with a new asset"
- "Add a second CTA button below the body copy section"
- "Update the ISI copy in the footer"
- "Change the primary button colour from blue to green"
- "Add a new dynamic region around the signature block"

Vague requests like "update the template" or "make it look better" will not
be actioned until they are scoped to a specific element or section.

**2. Which section or element does the change apply to?**
Name the specific section, component, or line of code that needs to change.
If you are not sure, describe its position in the layout
(e.g. "the button in the third section" or "the footer table, second row").

**3. What should the changed element look like after the edit?**
Provide the new value, new copy, new colour, new token name, new dimensions —
whatever is changing. If it is a copy change, paste the exact new copy.
If it is a colour change, provide the exact hex value.
If it is a structural change, describe the new layout in words.

**4. Are any FormTrak tokens affected by this change?**
- Will any existing tokens be moved, renamed, or removed?
- Will any new tokens be added?
- If tokens are moving, confirm the new FormTrak field mapping is already
  configured — HTML token moves without FormTrak configuration updates
  will cause field mapping failures.

**5. Has this template been through MLR review?**
- If yes: confirm that the requested change is within the scope of the
  approved MLR version — copy changes, structural changes, and token changes
  outside the approved scope will require re-review before delivery.
- If no: confirm the current stage (internal draft / first review / other).

**6. Are there any sections that must not be touched under any circumstances?**
For example:
- MLR-approved ISI copy
- Approved black box warning copy
- Specific FormTrak token names that are mapped in a live configuration
- Client-locked design elements

---

Once all six questions are answered, confirm the modification scope back to
the user before making any changes. See Step 4.

---

## Step 4 — Modification Scope Confirmation

Confirm the agreed change scope in the following format before writing any code.
This is not optional — it is the checkpoint that prevents editing the wrong thing:

---

**Modification Scope Confirmed:**

| Field                    | Value                                  |
|--------------------------|----------------------------------------|
| Template Name            | [From file header comment]             |
| Current Version          | [From file header comment]             |
| New Version After Edit   | [Increment by 0.1 for minor / 1.0 for major] |
| Section Being Changed    | [Confirmed section name]               |
| Element Being Changed    | [Specific element, token, or copy]     |
| Change Description       | [One sentence description of the edit] |
| Tokens Affected          | [List or "None"]                       |
| MLR Status               | [Approved version / In review / Draft] |
| Sections Not To Touch    | [List all protected sections]          |

---

Ask: **"Does this match what you need changed? Confirm yes or clarify before I edit."**

Do not write any modified HTML until the user confirms the scope is correct.

---

## Step 5 — The Over-Editing Rules

Read these rules before making a single edit. They are non-negotiable.
Violating them turns a simple, low-risk change into a full re-QA and
potentially a full MLR re-submission.

### Rule 1 — Surgical Edits Only

Change only what was explicitly requested in the confirmed scope.
If the scope says "update the button colour", change only the button colour.
Do not also adjust the button padding, update the font weight, fix the
spacing around the button, or rewrite the button comment label —
even if those things look suboptimal to you.

If you notice something that looks like an existing bug or quality issue
outside the requested scope, do not fix it silently. Flag it in the
Risk and Observations section of Step 7 so the developer can decide
whether to address it separately.

### Rule 2 — Do Not Rewrite the Layout

Do not restructure, reorder, or rewrite any section that is not part of
the confirmed change scope. This includes:

- Do not reformat code that is outside the changed section
- Do not change indentation, line breaks, or whitespace in untouched sections
- Do not rename class names, IDs, or comment labels that were not part of the change
- Do not update the file header comment block unless the version number and
  "Last Updated" date fields — those should always be updated on every modification

### Rule 3 — Preserve All Existing FormTrak Tokens Exactly

Every existing FormTrak token in the template must be preserved exactly as found:
- Token names are case-sensitive — do not alter capitalisation
- Token syntax must not change: `{{TokenName}}` not `{{ TokenName }}` or `{TokenName}`
- Token position in the DOM must not move unless the confirmed scope explicitly
  requires it and the FormTrak configuration change has been confirmed
- Token inline comment labels must be preserved alongside the token
- If a token is being moved as part of the scope, flag this explicitly in the
  modification summary — a moved token without a FormTrak configuration update
  is a production failure

### Rule 4 — Do Not Touch Unrelated Sections

If the change is in Section 3, do not output modified code for Sections 1, 2,
4, 5, or any other section. Output only the changed section or element.

If the overall template structure requires you to show surrounding code for
context, clearly label what is context and what is changed:

```html
<!-- [UNCHANGED — shown for context only] -->
... surrounding code ...
<!-- [CHANGED — begin] -->
... modified code ...
<!-- [CHANGED — end] -->
<!-- [UNCHANGED — shown for context only] -->
```

### Rule 5 — Maintain Full Veeva and Outlook Compatibility

Every edit must maintain the compliance standards from `veeva_rules.md`.
A modification is not a clean slate — you inherit the compliance requirements
of the original template and must not introduce new violations. Specifically:

- Do not introduce `<style>` blocks to solve a styling problem in an edit —
  find an inline solution
- Do not introduce CSS variables, flexbox, or any other unsupported CSS
- If adding a new button, always use the VML bulletproof pattern from
  `email_best_practices.md` — never a CSS-only button
- If adding a new image, always include `alt`, `width`, `height`,
  `border="0"`, and `style="display:block;"`
- If adding a new spacer row, always include both `height` attribute and
  `style="height:Xpx; line-height:Xpx; font-size:0;"`
- If adding a new section, follow the section patterns from `html_standards.md`
  exactly — do not invent a new structural pattern

### Rule 6 — Never Output the Entire Template Unless Explicitly Asked

Output only the changed section or element, clearly labelled and with
surrounding context markers (see Rule 4). Outputting the full template for
a small change:

- Makes it harder to see what changed
- Creates risk of the developer accidentally using an incomplete output
  as the full file
- Wastes context window that could be used for the next edit

If the developer needs the full updated file, they will ask for it explicitly.
When they do, output the complete file with the version number incremented.

---

## Step 6 — Make the Edit

Apply the confirmed, scoped change following all rules from Step 5.

Work through this checklist before outputting the modified code:

**Pre-output checklist:**
- [ ] Only the confirmed section or element has been changed
- [ ] All FormTrak tokens in the changed section are preserved exactly
- [ ] All FormTrak tokens in untouched sections have not been touched
- [ ] No new CSS violations have been introduced (no variables, no flexbox, etc.)
- [ ] If a new button was added — VML bulletproof pattern used
- [ ] If a new image was added — all five required attributes present
- [ ] If a new spacer was added — both height attribute and inline style present
- [ ] If a new section was added — section comment label added (open and close)
- [ ] Inline style property order follows `html_standards.md` sequence
- [ ] Background colours set as both `bgcolor` attribute and inline CSS
- [ ] All spacing values use 8px scale only
- [ ] File header `Last Updated` date and version number updated
- [ ] Changed code is clearly labelled with `<!-- [CHANGED — begin] -->` markers

Output the modified code with surrounding context markers as described in Rule 4.
Do not output the full template unless explicitly asked.

---

## Step 7 — Modification Summary

Immediately after the modified code output, provide the modification summary.
This is the handoff record for QA and version control. Do not skip it.

---

**Modification Summary**

**Template:** [Template name from file header]
**Previous Version:** [e.g. v1.2]
**Updated Version:** [e.g. v1.3]
**Modified:** [Date]
**Change Requested By:** [If known — or "Not specified"]

---

**What Was Changed:**

Describe every change made, at the element level. Be specific:
- [Element name / section] — [Exact change made] — [Reason: confirmed in scope / required for compliance]

Example entries:
- CTA Section — Button background colour changed from `#0057A8` to `#00843D` — confirmed scope change
- CTA Section — VML `fillcolor` attribute updated to `#00843D` to match CSS button — required for Outlook parity
- File Header — `Last Updated` date updated to [date] — standard on every modification
- File Header — Version incremented from v1.2 to v1.3 — minor edit, 0.1 increment

---

**What Was Intentionally Left Unchanged:**

List every section that was not touched, with confirmation that tokens and
structure within those sections are intact:

- [Section name] — untouched — all tokens and structure preserved as found
*(list every major section not included in the change scope)*

---

**FormTrak Token Status:**

| Token              | Status          | Notes                                       |
|--------------------|-----------------|---------------------------------------------|
| `{{Token_Name}}`   | Unchanged       | Preserved in original position and format   |
| `{{Token_Name}}`   | Moved           | ⚠️ FormTrak config update required          |
| `{{Token_Name}}`   | Added           | New token — confirm FormTrak mapping exists |
| `{{Token_Name}}`   | Removed         | ⚠️ Confirm field no longer needed in config |

---

**Risks and Observations:**

List any risks introduced by this change, and any observations about the
existing template that fall outside the change scope but should be noted:

**⚠️ Risks from this change:**
- [Risk description — what could fail, in which client or environment, and why]
- *(or state "No new risks introduced by this change")*

**🔍 Observations outside change scope:**
- [Description of something noticed in the existing template that may need
  attention in a future modification — do not fix these now, just log them]
- *(or state "No observations outside change scope")*

---

## Step 8 — QA Reminder

After the modification summary, close with this exact message:

---

> **This modification is ready for QA — it is not ready for delivery.**
>
> Run the following checks before delivering the updated template:
>
> - Paste `/checks/veeva_validation.md` followed by the updated template HTML
> - Paste `/checks/email_compatibility.md` followed by the updated template HTML
>
> If any tokens were moved or added, confirm with the FormTrak configuration
> owner that field mappings have been updated to match before QA testing.
>
> If MLR-approved copy was part of the change scope, confirm whether
> the modification triggers a re-review requirement before delivery.
>
> Once QA checks pass, save the updated file to:
> `/projects/[client-name]/revisions/[template-name]-v[version].html`
>
> If this modification surfaced a new Veeva or Outlook issue not already
> logged, add it to `/context/common_mistakes.md` before closing this session.

---

## Quick Reference — Modification Session Order

```
1. Paste /context/veeva_rules.md
2. Paste /context/html_standards.md
3. Paste /context/common_mistakes.md
4. Paste /context/brand_guidelines.md       ← only if brand values are involved
5. Paste /templates/modify_template.md      ← you are here
6. Paste existing HTML template when prompted
7. Answer clarifying questions (Step 3)
8. Confirm modification scope (Step 4)
9. Receive modified code output (Step 6)
10. Review modification summary (Step 7)
11. Run /checks/ files in new session
12. Save to /projects/[client-name]/revisions/
13. Update /context/common_mistakes.md if new issues found
```

---

## One-Line Rules for Quick Reference

When in doubt during a modification session, apply these in order:

> 1. **Read before touching.** Never edit a line you haven't read.
> 2. **Change only what was asked.** Not what looks wrong. Not what could be better.
> 3. **Preserve every token exactly.** Name, syntax, position, and comment.
> 4. **Output only the changed section.** Not the whole file.
> 5. **Flag what you noticed.** Fix only what was scoped.
> 6. **Run the checks.** Every time. Without exception.