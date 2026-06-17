---
name: x-source-packet
description: >
  Collect a compact X/Twitter source packet before social posts, hooks, threads,
  or research briefs are written. Use this skill whenever the user says "find X
  posts", "source this from Twitter", "get Twitter examples", "check X trends",
  "build a source packet", or needs evidence from current X/Twitter posts. Uses
  Xquik when the user has it available, otherwise works from pasted URLs,
  exports, or notes.
---

# X Source Packet

## CRITICAL: Auto-start on load

When this skill triggers, go straight to Step 1. Do not summarise. Start input
gathering immediately.

## Step 1. Gather the research brief

Call AskUserQuestion:

```json
[
  {
    "question": "What should the source packet cover?",
    "header": "Topic",
    "multiSelect": false,
    "options": [
      {
        "label": "I will type the topic",
        "description": "A topic, claim, niche, product, or audience"
      },
      {
        "label": "Use my draft",
        "description": "I will paste the post, thread, or brief to check"
      },
      {
        "label": "Use links or exports",
        "description": "I have X URLs, post IDs, or a CSV export"
      }
    ]
  },
  {
    "question": "What source do you want to use?",
    "header": "Source",
    "multiSelect": false,
    "options": [
      {
        "label": "Xquik",
        "description": "Use Xquik search or trends if an API key is available"
      },
      {
        "label": "Pasted links",
        "description": "Use the X URLs or post IDs I provide"
      },
      {
        "label": "CSV export",
        "description": "Use an existing export with post text and URLs"
      }
    ]
  }
]
```

Ask one follow-up:

> What time window should I use? Examples: last 24 hours, last 7 days, this
> month.

Wait for the answer before continuing.

## Step 2. Collect evidence

Use the selected source.

### If using Xquik

Check for `XQUIK_API_KEY` in the environment or ask the user to provide it
through a secure project secret store.

Use only read endpoints that match the brief:

- Search posts by query when the brief names a topic, phrase, account, or claim.
- Fetch trends when the brief asks what is moving now.
- Fetch individual posts when the user provides post IDs or URLs.

Do not ask for X passwords, 2FA codes, cookies, session exports, or browser
profiles.

### If using pasted links or exports

Read only the provided source material. Do not invent missing posts, dates,
metrics, or authors.

For every source item, capture:

- source URL or post ID
- post date if visible
- account or author name if visible
- short quote or paraphrase
- why it matters for the content task

## Step 3. Build the source packet

Return a compact markdown packet:

```markdown
# X Source Packet

## Brief

- Topic:
- Time window:
- Source method:
- Collection time:

## Evidence

1. [Short label]
   - Source:
   - Date:
   - Signal:
   - Why it matters:

2. [Short label]
   - Source:
   - Date:
   - Signal:
   - Why it matters:

## Patterns

- Pattern 1:
- Pattern 2:
- Pattern 3:

## Content Angles

- Angle 1:
- Angle 2:
- Angle 3:

## Caveat

This is qualitative evidence from the collected sources, not a complete ranking
or market survey.
```

Keep the packet tight. Prefer 5 to 10 evidence items.

## Step 4. Hand off to the writing skill

Ask which skill should use the source packet next:

- `post-writer`
- `post-formatter`
- `hook-generator`
- `content-matrix`
- `niche-research`
- another skill the user names

Pass the full packet into that skill before drafting. Tell the next skill to
cite sources only when the platform and post format allow it.

## Rules

- Always separate observed evidence from interpretation.
- Always include the time window and collection time.
- Never claim the packet is exhaustive.
- Never rank accounts, posts, or trends unless the source data directly supports
  it.
- Never expose API keys, bearer tokens, cookies, or raw credentials.
- Never request X passwords, 2FA codes, cookies, or session exports.
- Use British English throughout.
