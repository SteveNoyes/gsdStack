# gsdStack — Copilot Chat Workflow Guide

A structured prompt system for building Veeva FormTrak HTML/CSS templates (email, digital, and print) from source PDF briefs using Microsoft Copilot Chat.

No agents. No orchestration. No complexity. Just context files and prompt templates that turn Copilot into a repeatable production system.

---

## How It Works

Copilot Chat has no memory between sessions. gsdStack solves this by giving you a set of markdown files you paste into Copilot at the start of each session. Each file teaches Copilot the rules, constraints, and workflows it needs to behave like a Veeva specialist — every time.

---

## Folder Structure

```
gsdStack/
│
├── context/              # What Copilot needs to know (paste at session start)
│   ├── veeva_rules.md
│   ├── email_best_practices.md
│   ├── brand_guidelines.md
│   ├── html_standards.md
│   └── common_mistakes.md
│
├── templates/            # Step-by-step workflows (paste when starting a task)
│   ├── new_template.md
│   ├── modify_template.md
│   ├── email_template.md
│   └── veeva_formtrak.md
│
├── checks/               # QA audit prompts (paste before delivery)
│   ├── email_compatibility.md
│   ├── veeva_validation.md
│   └── accessibility_check.md
│
└── projects/             # Your working files per client
    └── client_name/
        ├── brief.md
        ├── template.html
        └── revisions/
```

---

## Using MD Files in Copilot Chat

Copilot Chat does not read files from your folder structure automatically. You must paste the content of each MD file directly into the chat. Here is exactly how to do that.

### Step 1 — Open the MD File

Open the relevant `.md` file in any text editor (Notepad, VS Code, or directly in Windows Explorer preview).

### Step 2 — Copy the Full Contents

Select all (`Ctrl + A`) and copy (`Ctrl + C`).

### Step 3 — Paste Into Copilot Chat

Open Microsoft Copilot Chat (copilot.microsoft.com or the Copilot sidebar in Edge/Windows). Paste the contents directly into the chat input box and send.

> **Tip:** You can paste multiple context files in a single message, one after another, separated by a clear label like `--- START: veeva_rules.md ---` and `--- END: veeva_rules.md ---`. This loads all context in one go.

### Step 4 — Confirm Copilot Has Read the Context

After pasting your context files, send this confirmation message:

```
Confirm you have read and understood the above context files. 
Summarise the key rules you will follow for this session.
```

Wait for Copilot to confirm before proceeding. If it misses anything important, paste that file again individually.

---

## Daily Workflows

### Starting a New Template

1. Open a new Copilot Chat session
2. Paste the following context files (in this order):
   - `context/veeva_rules.md`
   - `context/email_best_practices.md`
   - `context/html_standards.md`
   - `context/common_mistakes.md`
   - `context/brand_guidelines.md` *(fill in client values first)*
3. Confirm Copilot has read the context (see Step 4 above)
4. Paste `templates/new_template.md` and send
5. Answer Copilot's clarifying questions
6. Attach or paste your source PDF brief content when prompted
7. Receive generated HTML — review structure summary and improvement flags

---

### Modifying an Existing Template

1. Open a new Copilot Chat session
2. Paste context files:
   - `context/veeva_rules.md`
   - `context/html_standards.md`
   - `context/common_mistakes.md`
3. Paste `templates/modify_template.md` and send
4. Paste your existing HTML template when prompted
5. Describe the specific change needed
6. Review the change summary and risk flags before accepting edits

---

### Running QA Checks

Run checks in a fresh message after your template is complete. You can do this in the same session or a new one.

**Email Compatibility Audit:**
1. Paste `checks/email_compatibility.md`
2. Follow with: `Audit the following template:` then paste your HTML

**Veeva Validation:**
1. Paste `checks/veeva_validation.md`
2. Follow with: `Validate the following template:` then paste your HTML

**Accessibility Check:**
1. Paste `checks/accessibility_check.md`
2. Follow with: `Check the following template:` then paste your HTML

> **Tip:** You can stack all three checks in one message by pasting all three MD files followed by your HTML. Label each clearly so Copilot addresses each audit separately.

---

### Shipping a Completed Template

1. All three checks pass (or known exceptions are documented)
2. Copy final HTML from Copilot
3. Save as `template.html` inside `projects/client_name/`
4. If any new bugs or Veeva quirks were discovered during the build, add them to `context/common_mistakes.md` before closing the session

---

## Keeping common_mistakes.md Updated

This is the most valuable long-term habit in gsdStack.

Every time something breaks in Veeva, Outlook, or FormTrak:

1. Open `context/common_mistakes.md`
2. Add a new entry using this format:

```
## [Date] - [Short Issue Title]
**Context:** (template type / client)
**What happened:** 
**Root cause:** 
**Fix applied:** 
**Prevention rule:** 
```

Over time, this file becomes a log of your real-world Veeva experience. When you paste it into Copilot at the start of a session, Copilot automatically avoids every mistake you have ever documented.

---

## Copilot Chat Tips

| Situation | What To Do |
|---|---|
| Copilot ignores a rule from your context | Paste that specific MD file again and re-confirm |
| Session gets long and Copilot loses context | Start a new session and re-paste your context files |
| Copilot rewrites too much during a modify task | Remind it: *"Follow modify_template.md rules — surgical edits only"* |
| Output HTML has unsupported CSS | Paste `context/veeva_rules.md` again and ask it to self-audit |
| You're starting a new client | Fill in `context/brand_guidelines.md` before loading any template workflow |

---

## First Time Setup Checklist

- [ ] All `/context/` MD files generated and saved locally
- [ ] All `/templates/` MD files generated and saved locally
- [ ] All `/checks/` MD files generated and saved locally
- [ ] `context/brand_guidelines.md` template ready to fill in per client
- [ ] `context/common_mistakes.md` started with initial known issues
- [ ] Folder structure created locally matching the layout above
- [ ] Copilot Chat accessible at copilot.microsoft.com or via Edge sidebar

---

*gsdStack is a personal system. The more you update `common_mistakes.md` and refine your context files based on real project experience, the more accurate and consistent Copilot's output becomes.*