# AI-Centric Heuristic Evaluation — Claude Skill

Evaluate product designs, flows, or UI copy against modernized usability heuristics at https://developermentalmodels.substack.com/p/nielsen-evolved-10-design-heuristics (inspired by Nielsen’s 10) with a consistent, shareable rubric. This Skill turns heuristic evaluation into a repeatable, high-signal review that you can run directly in Claude.

## What This Is
- A Claude Skill that operationalizes heuristic evaluation into prompts, checklists, and output templates.
- Based on the “Nielsen Evolved: 10 Design Heuristics” article (see Reference) and classic Nielsen heuristics.
- Optimized for quick audits of product specs, wireframes, prototypes, or live interfaces.

## Why Use It
- Standardize reviews: consistent language, severity ratings, and recommendations.
- Faster feedback: get a prioritized list of issues and concrete fixes in minutes.
- Shareable outcomes: paste results into PRDs, design docs, or issue trackers.

## What’s Included
- Heuristic prompts and checklists tuned for modern UI/product patterns.
- Scoring rubric with severity guidance.
- Output templates for concise audit, full report, and optional JSON.

Note: This Skill is a folder of plain text/Markdown prompts and guides. Claude will ingest the folder as a Skill. No code or build steps required.

## How To Use In Claude
- Follow the official guide: https://support.claude.com/en/articles/12512180-using-skills-in-claude
- Quick steps:
  - In Claude, open Skills and create a new Skill.
  - Upload this repository as a ZIP or select the folder.
  - Name it (e.g., “Heuristic Evaluation”).
  - Start a new chat, type “@” and select the Skill to invoke it.
  - Provide the artifact to evaluate (link, screenshots, text, figma export, or spec).

## Recommended Prompts
- “Evaluate this onboarding flow against the 10 heuristics. Prioritize top 5 issues with specific fixes.”
- “Heuristic review of this settings page for accessibility, error prevention, and recognition vs. recall.”
- “Rate severity and impact, then give one concrete fix per issue. Include quick wins.”
- “Produce a concise audit for an exec readout (<= 10 bullets, plain language).”
- “Output a full report with per-heuristic findings, evidence snippets, and suggested experiments.”

Tip: Paste or attach the artifact (screens, copy, flow, or link). If the artifact is large, specify scope (e.g., “checkout step 2 only”).

## Heuristics Covered
This Skill follows modernized interpretations of Nielsen’s 10 usability heuristics (as evolved in the linked article), including:
- Visibility of system status
- Match between system and the real world
- User control and freedom
- Consistency and standards
- Error prevention
- Recognition rather than recall
- Flexibility and efficiency of use
- Aesthetic and minimalist design
- Help users recognize, diagnose, and recover from errors
- Help and documentation

The prompts emphasize contemporary considerations (e.g., clarity, inclusivity, progressive disclosure, trust/transparency) where relevant.

## Scoring & Severity
- Per-heuristic score: 1 (poor) to 5 (excellent)
- Issue severity:
  - Critical: blocks task success or breaks trust
  - Major: high friction; likely to cause errors or abandonment
  - Minor: noticeable friction; slows users or adds confusion
  - Nit/Polish: low-level wording or visual issues
- Overall score: averaged or weighted by severity (configurable in prompts)

## Output Formats
Choose one when invoking the Skill:

- Concise Audit
  - Overall score
  - Top 5 issues (each with evidence, severity, and recommended fix)
  - 3–5 quick wins

- Full Report
  - Overview and scope
  - Per-heuristic findings (score, evidence, implications, recommendations)
  - Prioritized issue list with suggested experiments or acceptance criteria

- JSON (optional, for tooling)
  - summary
  - overall_score (0–100)
  - heuristics[]: id, name, score (1–5), finding, severity, recommendation
  - top_issues[]: title, severity, impact, fix
  - positives[]: what’s working well

Example JSON key names are documented in the prompts; adjust to match your pipeline or issue templates.

## Good Inputs
- Clear product goal and primary user/task
- Screenshots or links (Figma/prototype/live)
- Any constraints (compliance, platform, tone)
- Known pain points or metrics you care about

## Scope & Limitations
- This is a heuristic evaluation tool, not a replacement for usability testing.
- Best used to quickly surface likely issues and generate strong first-pass recommendations.
- For accessibility, this Skill flags likely issues but does not replace WCAG audits.

## Customizing The Skill
- Edit heuristics emphasis: change the prompt section listing heuristics to stress those you care about (e.g., accessibility, error prevention).
- Tweak severity definitions: align with your team’s risk model.
- Adjust output template: match your PRD, design review, or issue tracker format.
- Add product-specific checklists: platform conventions, tone, or domain constraints.

## Attribution
- Classic reference: Nielsen’s 10 usability heuristics

## License
All rights reserved.

## Changelog
- 0.1.0 — Initial public release of the Heuristic Evaluation Skill (prompts, rubric, templates).

