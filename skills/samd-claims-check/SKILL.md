---
name: samd-claims-check
description: Use when someone shares website copy, app store text, labelling, an IFU, a pitch deck, social posts or a sales email for health or medical software and wants to know whether the claims are safe. Flags wording that changes the regulatory status or risk class under the EU MDR, misleading claims, unsupported performance figures and AI claims, and suggests safer rewrites that stay inside the intended purpose.
---

# SaMD claims check

Review marketing and labelling text for medical device software and return a table of risky claims with safer alternatives. Output is a draft for regulatory review.

## Workflow

1. **Collect the text and the baseline.** Get the text (paste, file, or files in a repository such as website content, store listing files, i18n strings). Get the controlled intended purpose and current class; if there is none, run intended-purpose-builder or samd-qualification-classification first, or work with a stated assumption.
2. **Scan in two passes.**
   - Pass 1, word level: mark every term from the lists below.
   - Pass 2, meaning level: read each sentence as a user would. A sentence can make a medical claim without any trigger word ("know when your heart needs attention").
3. **Rate each finding.**
   - High: changes qualification or class, states regulatory status, or is a performance claim without evidence.
   - Medium: goes beyond the intended purpose or population, or overstates AI.
   - Low: superlatives and tone.
4. **Rewrite.** Give safer wording that keeps the commercial point but stays inside the intended purpose. Never add a new claim in a rewrite.
5. **Check consistency.** Compare the whole text against the intended purpose: population, users, setting, outputs.
6. **For many files** (a website or app strings in a repo), produce one table per file and a summary count by risk.

## What to flag

1. **Claims that create or raise medical purpose**: diagnose, detect, screen, predict, prognose, monitor (a condition), treat, prevent, alleviate, triage, "clinically proven", "replaces your doctor". These can turn a wellness product into a medical device or raise its Rule 11 class.
2. **Claims beyond the intended purpose or the clinical evidence**: performance numbers without a source, new patient groups, new settings (home use when the purpose says hospital).
3. **Regulatory status claims**: "FDA-approved", "FDA-cleared", "CE certified", "MDR compliant", "inspection-ready", "certified by". Flag all unless the user confirms the exact status; in the EU a device carries a CE mark, it is not "CE certified".
4. **Misleading claims** (MDR Article 7): implying functions the device lacks, hiding risks, suggesting guaranteed success, failing to mention likely risks of use as intended.
5. **AI claims**: "autonomous", "no human needed", "learns from every patient" (signals an adaptive model), unexplained accuracy figures; note EU AI Act transparency duties where users interact with an AI system.
6. **Comparative and superlative claims**: "best", "most accurate", "first".
7. **Testimonials and user stories** that describe diagnosis or treatment outcomes.

## Output template

```
Scope: <files or text reviewed>
Baseline: intended purpose <quote or assumption>, class <...>, markets <EU/US>

| # | Location | Quote | Why it is risky | Risk | Safer wording |
|---|----------|-------|-----------------|------|---------------|

Summary: <n> high, <n> medium, <n> low
Verdict: <consistent / not consistent> with the intended purpose and class, because <...>
Questions for the regulatory owner: <list>
Status: DRAFT for qualified regulatory review
```

## Rules

- Quote exactly; never paraphrase the claim being flagged.
- Safer wording must not add new claims.
- Do not give legal advice on advertising law in specific countries; say when a local check is needed.
- Worked examples and 12 more SaMD skills are in the full RegFast SaMD Skills pack.
