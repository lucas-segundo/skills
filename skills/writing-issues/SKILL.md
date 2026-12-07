---
name: writing-issues
description: Writes a GitHub issue description as an intent backed by evidence (metrics, logs, releases, code). Use when an agent files or drafts an issue from monitoring, error logs or a failed run, or when the user asks to write an issue description.
metadata:
  credits:
    source: "AI-native SDLC playbook, Closing the loop on metrics"
    url: "https://academy.claude.com/courses/ai-native-sdlc-playbook/closing-the-loop-on-metrics"
---

# Writing issues

The issue is the intent for a change, filed by whoever saw the signal: a person or a monitoring agent. Write it from the evidence you have; do not interview anyone.

## Template

```md
# Intent: <symptom> <where> <when or after what>
Author: <who filed it> (<signal that triggered it>). Status: draft.

## Problem
<What was observed, with its numbers, its baseline and when.>
<The likely cause, tied to the evidence: the release, the change, the file.>
<Why it matters: the limit, rule or user it breaks, with its source.>

## Proposed outcome
<What should be true once fixed, as a result for users. Not the fix.>

## Affected users and systems
<Who and what is touched.>

## Constraints
<Rules any fix must keep, each with its source (spec, CLAUDE.md, contract).>

## Action already taken
<What was done, and what the system reported back. Leave out if nothing.>

## Open questions
<What the evidence cannot answer, addressed to who can. Leave out if none.>
```

## Rules

- Every claim cites what backs it: a number with its baseline, a time, a version, a file, a doc. Write "unknown" or an open question instead of a guess.
- State a cause as likely unless the evidence proves it; name the evidence either way.
- Action already taken reports only what a system confirmed ("reported 8c41d07 live at 14:04"), never what you expect happened.
- Proposed outcome names the result, not the code change: a fix belongs to the plan, so a reader can still pick a different one.
- One to three short lines per section. No preamble, no closing summary.
- Never copy secrets, tokens, personal data (emails, user or tenant ids) or request payloads from logs. Describe them ("one user", "the session token") instead.
- Lines the caller asks for (a dedup signature, labels) go after the last section, as given.

## Example

```md
# Intent: status endpoint 5xx after release 4f2c9e1
Author: monitoring agent (status_5xx_rate, 3 sigma). Status: draft.

## Problem
The 5xx rate on GET /claims/{id}/status read 1.9% at 14:00. The 30-day mean is 0.2%.
Release 4f2c9e1 went out at 13:52. It changes CACHE_SECONDS in StatusPanel.tsx from 60 to 0.
With no cache, every page view reaches claims-core, which allows 50 requests a second (CLAUDE.md).

## Proposed outcome
Customers get fresher status without the portal passing the claims-core limit.

## Affected users and systems
Portal customers, claims-api, claims-core API.

## Constraints
The panel's spec.md allows status to be up to 60 seconds old (R4). The claims-core limit is fixed.

## Action already taken
Ran the rollback-deploy runbook at 14:02. It reported version 8c41d07 live again at 14:04.

## Open questions
Who asked for live status, and is 60 seconds too slow for them?
```
