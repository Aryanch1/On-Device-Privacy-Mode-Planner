---
name: On Device Privacy Mode Planner
description: "Plans an on-device privacy mode: which AI tasks run locally, what may go to cloud with consent, and the visible indicator."
author: Aryanmouli Cherupalli
---

# On Device Privacy Mode Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Plans an on-device privacy mode: which AI tasks run locally, what may go to cloud with consent, and the visible indicator.

## How to trigger this skill

**Command style**

- `/on-device-privacy-mode-planner`
- `/on-device-privacy-mode-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use On Device Privacy Mode Planner for this"
- "Plans an on-device privacy mode: which AI tasks run locally, what may go to cloud with consent, and the visible indicator."
- "Run /on-device-privacy-mode-planner on my details"

**Help style** - hear what this skill does without running it:

- `/on-device-privacy-mode-planner help`
- "What does /on-device-privacy-mode-planner do?"
- "Explain the On Device Privacy Mode Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. AI tasks you use
2. device capability in plain words
3. data you never want in cloud

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort tasks local-only, cloud-with-consent, cloud-ok.
2. Match local tasks to device capability honestly.
3. Design the mode indicator user always sees.
4. Write consent prompt wording for cloud exceptions.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ON DEVICE PRIVACY MODE PLANNER RESULT
Task privacy classes: <...>
Local fit notes: <...>
Mode indicator: <...>
Consent wording: <...>
```

## Honesty rules

- Never claim on-device when a task actually calls a cloud model; label every route.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: summarise notes, transcribe voice, draft emails, image generation. Phone is mid-range. Journal never cloud.

Output:

```
ON DEVICE PRIVACY MODE PLANNER RESULT
Task privacy classes: Journal summarise and transcription local-only; email drafts cloud-with-consent; image generation cloud-ok
Local fit notes: Transcription local at slower speed; long notes summarise in chunks
Mode indicator: Persistent shield icon plus Local only label on private screens
Consent wording: Prompt: This draft would use cloud AI. Send text only, no journal data? Yes / Keep local
```
