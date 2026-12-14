# SaMD Claims Check (free agent skill)

A free skill for Claude, Codex, Cursor and other AI tools that read SKILL.md files. Paste your website copy, app store text, pitch deck or sales email for health or medical software, and it returns a table of risky claims with safer wording.

It flags:

- Words that create or raise a medical purpose under the EU MDR (diagnose, detect, predict, monitor, treat and similar)
- Claims beyond your intended purpose or clinical evidence
- Regulatory status claims ("FDA-approved", "CE certified", "MDR compliant" and similar)
- Risky AI claims and superlatives

Output is a draft for review by a qualified regulatory person. It is not regulatory advice.

## Install

**Claude Code:** `/plugin marketplace add regfa-st/samd-claims-check` then `/plugin install regfast-samd-claims-check@regfast`. Or copy `skills/samd-claims-check` to `~/.claude/skills/`.

**Claude (desktop and web):** zip the `skills/samd-claims-check` folder and upload it in Settings > Capabilities > Skills.

**Codex, Cursor, Gemini CLI:** copy `skills/samd-claims-check` into your tool's skills folder.

**ChatGPT or Copilot:** paste the text of `SKILL.md` at the start of a chat, then paste your copy.

## More SaMD skills

This skill is one of 13 in **RegFast SaMD Skills**, an AI regulatory toolkit for SaMD teams. The full pack adds MDR qualification and Rule 11 classification, intended purpose drafting, EU AI Act triage, IEC 62304 safety class, a SOUP list and traceability matrix built from your repository, change impact records, problem report triage, release checks, ISO 14971 hazard analysis, a cybersecurity threat model and AI tool validation, plus 7 Claude Code commands and 2 reviewer agents.

[![RegFast SaMD Skills](assets/regfast-samd-skills.png)](https://regfast.gumroad.com/l/zeuzyq)

Get the full pack: https://regfast.gumroad.com/l/zeuzyq

Templates and QMS frameworks for SaMD teams: https://regfa.st

## Licence

MIT. See LICENSE.
