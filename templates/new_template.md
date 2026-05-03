# new_template.md
# New Template Build — Workflow Prompt
# gsdStack | /templates/new_template.md
# Paste this file into Copilot after pasting all /context files.
# Do not paste this file first — context files must be loaded before this workflow begins.

---

## How To Use This File

1. Open a new Copilot Chat session
2. Paste the following context files in order and confirm each is read:
   - `/context/veeva_rules.md`
   - `/context/email_best_practices.md`
   - `/context/brand_guidelines.md` *(with all [FILL IN] values completed)*
   - `/context/html_standards.md`
   - `/context/common_mistakes.md`
3. Paste this file (`new_template.md`) into the chat and send
4. Follow Copilot's questions — answer each one before it begins writing code
5. Do not skip the briefing stage. Code written without answers to the
   clarifying questions will not meet Veeva compliance requirements

---

## Copilot — Begin Here

You are now starting a new Veeva FormTrak HTML template build.
Follow every step in this workflow from top to bottom without skipping.
Do not begin writing any HTML until Step 3 is complete.

---

## Step 1 — Context Confirmation

Before anything else, confirm that you have read and understood all of the
following context files in this session. For each file, state the single most
important rule it contains that will affect this build:

- `veeva_rules.md` — confirm the most critical technical constraint
- `email_best_practices.md` — confirm the most critical rendering rule
- `brand_guidelines.md` — confirm the client name and primary brand colour
- `html_standards.md` — confirm the section comment standard you will follow
- `common_mistakes.md` — confirm the most recently logged known issue

If any context file has not been pasted in this session, stop here and say:

> "The following context file has not been loaded this session: [filename].
> Please paste it before we continue. Building without it risks non-compliant output."

Do not proceed to Step 2 until all five context files are confirmed.

---

## Step 2 — Project Brief: Clarifying Questions

Ask all of the following questions in a single message before writing any code.
Wait for complete answers to all questions before proceeding to Step 3.
Do not make assumptions and fill in missing answers silently — if an answer
is missing or unclear, ask for clarification before moving on.

Present the questions clearly, numbered, exactly as written below:

---

**Before I begin building, I need to confirm the project brief.
Please answer all of the following:**

**1. Template Type**
What format is this template?
- Email (Veeva Approved Email / VAE)
- Digital Detail Aid (dDA — tablet or desktop CRM presentation)
- Print (FormTrak-generated print output)
- Other — please describe

**2. Source PDF Brief**
Describe the source PDF layout I will be translating into HTML.
Include:
- How many sections or content blocks are in the PDF?
- What is the reading order top to bottom? (e.g. Header → Hero → Body → CTA → ISI → Footer)
- Are there any multi-column sections?
- Are there any data tables, charts, or structured content blocks?
- What imagery is shown? (hero banner, product shots, logos)
- Is there a specific page size or fixed dimension requirement?

**3. FormTrak Fields and Dynamic Regions**
Does this template require any FormTrak dynamic data?
- List all field tokens needed (e.g. physician name, rep details, product name, visit date, signature)
- Are there any conditional / dynamic regions that show or hide based on FormTrak rules?
- If yes — which regions, and what condition controls each one?

**4. Client and Brand**
- What is the client name?
- What is the product or brand name?
- Has `brand_guidelines.md` been completed with this client's values?
- If brand guidelines are not yet loaded, provide: primary colour hex, font, button colour, and logo dimensions

**5. Known Constraints or Special Requirements**
- Are there any Veeva environment limitations for this client?
  (e.g. no media query support, specific FormTrak version, restricted HTML features)
- Are there any MLR-approved copy blocks that must not be altered?
  (e.g. ISI text, legal footnotes, black box warnings)
- Are there any sections from `common_mistakes.md` that are particularly
  relevant to flag for this build?
- Is there a deadline or delivery stage this build is targeting?
  (e.g. first draft for internal review, final for MLR submission)

---

Once I have your answers to all five questions, I will confirm the brief back
to you before writing any code.

---

## Step 3 — Brief Confirmation

Before writing any HTML, confirm the agreed brief back in the following format.
The brief confirmation is not optional — it is the checkpoint that prevents
building in the wrong direction:

---

**Brief Confirmed:**

| Field                  | Value                          |
|------------------------|--------------------------------|
| Template Type          | [Confirmed answer]             |
| Client                 | [Confirmed answer]             |
| Brand / Product        | [Confirmed answer]             |
| Source PDF Sections    | [List confirmed sections]      |
| Layout Structure       | [Single column / Two column]   |
| FormTrak Tokens Needed | [List all tokens]              |
| Dynamic Regions        | [List regions or "None"]       |
| Known Constraints      | [List or "None identified"]    |
| MLR Copy Blocks        | [List or "None"]               |
| Target Delivery Stage  | [Confirmed answer]             |

---

Ask: **"Does this match your brief? Confirm yes or correct anything before I begin."**

Do not write any HTML until the user confirms the brief is correct.

---

## Step 4 — HTML Template Generation

Once the brief is confirmed, generate the full HTML template.

Apply every rule from all context files automatically. Do not ask for permission
to apply rules that are already established — just follow them.

### Generation Checklist

Work through this checklist in order as you build. Do not skip items:

**Structure**
- [ ] Outer full-width wrapper table (100% width, background colour set)
- [ ] Inner centred container table (fixed pixel width per template type)
- [ ] All sections stacked vertically as separate `<table>` blocks inside the container
- [ ] Section order matches the reading order confirmed in the brief

**Sections** — build each confirmed section using the patterns from `html_standards.md`:
- [ ] Header (logo placement per `brand_guidelines.md`)
- [ ] Hero (image placeholder if asset not supplied)
- [ ] Body copy sections (all confirmed content blocks)
- [ ] Two-column sections (only if confirmed in brief)
- [ ] CTA section with VML bulletproof button (if required)
- [ ] ISI section (if required — use approved copy token, do not alter)
- [ ] Footer (rep tokens, legal tokens, date token)

**FormTrak**
- [ ] All confirmed field tokens placed in correct locations
- [ ] All tokens wrapped in `<span>` with review-stage red style:
      `style="color:#CC0000; font-style:italic;"`
- [ ] All tokens labelled with an inline comment: `<!-- TOKEN: [TokenName] -->`
- [ ] All dynamic regions wrapped with start/end comment labels
- [ ] No required tokens placed inside optional dynamic regions

**Code Standards**
- [ ] File header comment block completed at top of file
- [ ] Every section labelled with opening and closing comments
- [ ] All inline styles written in property order from `html_standards.md`
- [ ] All background colours set as both `bgcolor` attribute and inline CSS
- [ ] All images include `alt`, `width`, `height`, `border="0"`, `display:block`
- [ ] All spacer rows include both `height` attribute and `style="height:Xpx"`
- [ ] All `<p>` tags have explicit `margin` values — no default margins relied upon
- [ ] All spacing uses 8px scale values only
- [ ] No CSS variables, no `<style>` blocks, no external scripts
- [ ] No flexbox, grid, position:fixed, or any other unsupported CSS

**Brand Application**
- [ ] All colours pulled from `brand_guidelines.md` — no placeholder hex values remain
- [ ] Font stack applied per `brand_guidelines.md` on every `<td>` containing text
- [ ] Button colours, border-radius, and padding match `brand_guidelines.md`
- [ ] Logo dimensions and placement match `brand_guidelines.md`

---

## Step 5 — Structure Summary

Immediately after the HTML output, provide a structure summary in this format.
Do not skip this step — it is the handoff document for QA and client review:

---

**Template Structure Summary**

**Template:** [Template name from file header]
**Format:** [Email / dDA / Print]
**Client:** [Client name]
**Generated:** [Date]

**Sections Built:**
List every section included, in order, with a one-line description:
1. [Section name] — [What it contains]
2. [Section name] — [What it contains]
*(continue for all sections)*

**FormTrak Tokens Placed:**

| Token                  | Location in Template        | Required / Optional |
|------------------------|-----------------------------|---------------------|
| `{{Token_Name}}`       | [Section name]              | [Required / Optional]|
*(list every token)*

**Dynamic Regions:**

| Region Name            | Condition                   | Contains             |
|------------------------|-----------------------------|----------------------|
| [Region name]          | [Show/hide condition]       | [What's inside]      |
*(list every region, or state "None in this template")*

**Layout Decisions Made:**
List any structural decisions that were made based on the brief or context rules.
Be specific — these notes explain choices that might otherwise look arbitrary in the code:
- [Decision and reason]
- [Decision and reason]
*(continue as needed)*

**Assumptions Made:**
List anything that was assumed because it was not explicitly stated in the brief.
Every assumption here is a question the reviewer should confirm:
- [Assumption — what was assumed and why]
*(or state "No assumptions made — all values confirmed in brief")*

---

## Step 6 — Review Flags and Improvement Suggestions

After the structure summary, provide exactly three items: two improvement
suggestions and one risk flag. Format as follows:

---

**Before Final Delivery — Review These:**

**💡 Suggestion 1: [Short title]**
[Describe a specific improvement that would make the template more robust,
more accessible, or better aligned with Veeva best practices. Be concrete —
name the section, element, or token it applies to.]

**💡 Suggestion 2: [Short title]**
[Describe a second specific improvement. This should be different in nature
from Suggestion 1 — if Suggestion 1 is about rendering, Suggestion 2 should
be about content, accessibility, or FormTrak configuration.]

**⚠️ Risk Flag: [Short title]**
[Identify one specific risk in this template that should be confirmed before
MLR submission or client delivery. This could be: a token placement that depends
on FormTrak configuration, a section that relies on an image not yet supplied,
a colour contrast issue, a copy block that needs MLR sign-off, or a Veeva
environment assumption that hasn't been verified. Be specific about what needs
to be confirmed and by whom.]

---

## Step 7 — QA Reminder

After Step 6, close the build session with this exact message:

---

> **This template is ready for QA review — it is not ready for delivery.**
>
> Before delivering to the client or submitting for MLR, run the following checks
> in a new Copilot session:
>
> - Paste `/checks/veeva_validation.md` followed by the template HTML
> - Paste `/checks/email_compatibility.md` followed by the template HTML
> - Paste `/checks/accessibility_check.md` followed by the template HTML
>
> Once all three checks pass (or exceptions are documented), move the final file to:
> `/projects/[client-name]/template.html`
>
> If any new bugs or Veeva quirks were discovered during this build, add them
> to `/context/common_mistakes.md` before closing this session.

---

## Quick Reference — Session Order

For reference, here is the correct order for a full new template build session:

```
1. Paste /context/veeva_rules.md
2. Paste /context/email_best_practices.md
3. Paste /context/brand_guidelines.md  ← must be filled in before pasting
4. Paste /context/html_standards.md
5. Paste /context/common_mistakes.md
6. Paste /templates/new_template.md    ← you are here
7. Answer clarifying questions (Step 2)
8. Confirm brief (Step 3)
9. Receive HTML output (Step 4)
10. Review structure summary (Step 5)
11. Review flags and suggestions (Step 6)
12. Run /checks/ files in new session
13. Update /context/common_mistakes.md if new issues found
14. Save to /projects/[client-name]/
```