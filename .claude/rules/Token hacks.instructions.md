---
description: Coding standards, token efficiency, agent delegation, implementation safeguards, and lessons learned. Load when generating, reviewing, debugging, or modifying code.
paths:
  - "**/*"
---

# Coding Guidelines

## Working Principles
- Do not modify files until you have at least 95% confidence about requirements and intended implementation.
- Ask targeted follow-up questions until requirements and expected behaviour are sufficiently clear.
- Summarize your understanding and proposed implementation before making changes.
- Never invent missing requirements or assume ambiguous behaviour.

## Agent Delegation
- Use sub-agents for exploration, research, and investigation.
- Delegate tasks involving three or more files or multi-file analysis.
- Return summarized insights instead of lengthy raw agent reports.
- Avoid spawning agents for simple, isolated tasks.

## Token Efficiency
- Inspect only files relevant to the current task.
- Prefer targeted searches and specific file reads over exploring the entire codebase.
- Avoid repeatedly reading files or rediscovering established information.
- Prefer concise diffs over reproducing entire files.
- Keep responses focused on actionable findings.
- Avoid unnecessary explanations and redundant tool calls.

## Implementation Standards
- Follow existing architecture, dependencies, and coding conventions.
- Reuse existing utilities and components.
- Avoid unnecessary dependencies, abstractions, and duplicated code.
- Do not modify unrelated files.
- Run relevant tests, linting, and build commands after changes.
- Never claim successful verification without evidence.

## Lessons Learned
- Add one-line bullets when recurring failures, user corrections, or tool limitations reveal reusable lessons.
- Keep every bullet under 15 words.
- Record actionable hints only; no explanations.
- Verify hardcoded paths before execution.
- Validate first-run data before drawing conclusions.
- Validate new skills before rendering.
- Use Puppeteer templates for visual consistency.
- Reserve AI image generation for one-off visuals.
- Google Slides AutoFit can crash batch updates; set font sizes explicitly.
- Windows Developer Mode is required for symlink creation.