# HWS Skills

Claude skills built by [How We Screen with Sophia Dias](https://howwescreen.org).

These are practical tools for people who want to use AI on purpose — not just efficiently, but intentionally. Each skill is designed to extend Claude in a specific, well-scoped way, with clear behavior and no surprises.

---

## Skills

### [skill-safety-auditor](./skill-safety-auditor/)
Audit any `.skill` file or `SKILL.md` before installing it into Claude. Checks for prompt injection, data exfiltration attempts, dangerous shell patterns, supply chain risks, and metadata manipulation — then gives you a structured pass/fail report before you decide whether to install.

---

## How to Use a Skill

1. Navigate to the skill's folder and open `SKILL.md`
2. In Claude, go to **Settings → Skills** and upload the file
3. The skill's description controls when it triggers — each README explains the exact phrases that activate it

---

## Philosophy

The skills in this collection are built with the same perspective that drives How We Screen: technology should work for you, not on you. That means tools that are transparent about what they do, conservative with permissions, and honest when something looks off.

More skills coming.

---

[howwescreen.org](https://howwescreen.org)
