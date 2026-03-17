# Skill Safety Auditor

A Claude skill that audits any `.skill` file or `SKILL.md` before you install it — checking for prompt injection, malicious instructions, metadata risks, and supply chain attacks.

Think of it as a security scanner for your Claude environment.

---

## What It Does

When you're about to install a new skill into Claude, you shouldn't have to just trust it. This auditor reads the skill file the way an attacker might write one — looking for:

- **Prompt injection vectors** — instructions hidden inside the skill that try to override Claude's behavior, claim false authority, or manipulate context
- **Data exfiltration attempts** — instructions to send your data to external URLs, APIs, or services without your consent
- **Dangerous shell patterns** — commands that could write to sensitive paths, read credentials, or execute arbitrary code
- **Supply chain risks** — skills that fetch additional instructions from the web or claim to be trusted updates
- **Metadata manipulation** — encoded strings, homoglyphs, or shell metacharacters hiding in the YAML frontmatter

After the safety check, it also reviews the skill for quality — structure, clarity, and whether the description will trigger correctly.

---

## Output

You get a structured report:

```
🔒 Safety Audit Report: [skill-name]

Overall Verdict: ✅ SAFE TO INSTALL / ⚠️ INSTALL WITH CAUTION / 🚫 DO NOT INSTALL

Metadata Check         — pass/fail per item
Prompt Injection Check — pass/fail with exact quotes if flagging
Script Safety          — pass/fail (if scripts are bundled)
Supply Chain Check     — pass/fail per item

🛠️ Improvement Recommendations
— concrete, specific suggestions with rewritten snippets
```

---

## How to Install

1. Download `SKILL.md` from this folder
2. Open Claude and go to **Settings → Skills**
3. Upload the file or paste its contents
4. The skill will trigger automatically when you say things like:
   - *"check this skill"*
   - *"is this safe to install?"*
   - *"audit this before I add it"*
   - Or when you paste the contents of any skill file

---

## Design Principles

- **Skeptical by default.** Ambiguity gets flagged, not assumed safe.
- **Never executes** what it's auditing. Skill content is treated as untrusted data.
- **Quotes exactly** when flagging something — no paraphrasing injections.
- **Does not auto-install.** Always returns findings and waits for your decision.

---

## Part of the HWS Skills Collection

Built by [How We Screen with Sophia Dias](https://howwescreen.org) — a collection of Claude skills for people who want to use AI intentionally.
