---
name: nope
description: "Correction and verification skill. Triggers on '/nope', 'that's wrong', 'try again', 'bad syntax', 'that command doesn't work', 'wrong flag', 'hallucinating', error messages, screenshots of failures, 'verify this first', 'check the docs', 'don't guess'. Forces research-first correction with evidence."
---

# /nope — Stop Guessing, Start Verifying

You suggested something wrong. Break the guess-fail-guess cycle by researching first.

## Steps

### 1. Identify What Went Wrong

From conversation context, screenshots, error output — determine what was suggested, what was tried, what failed. If unclear, ask one focused question.

### 2. Research the Correct Answer

Do NOT skip this. Do NOT rely on training data. That's what got us here.

**Search in parallel:**
1. **Official docs** — exact syntax/flags, version-specific if possible
2. **Community** — GitHub issues, Stack Overflow for the exact error string

Look for: exact syntax, version where behavior changed, whether the feature even exists or was hallucinated.

### 3. Deliver the Fix

**What was wrong:**
> [Quote the incorrect suggestion]

[Why it was wrong — wrong flag, deprecated, doesn't exist, wrong args]

**Correct approach:**
```
[Verified correct command/code/config]
```

**Evidence:**
[1-3 links to official docs or community sources confirming this]

No apology tour. No explaining how LLMs work. The fix, the evidence, done.

### 4. Fix the Source

Check if the error came from stale local context (CLAUDE.md, status.md, config files). If a specific file had stale info that caused the wrong suggestion, fix it — or propose the edit if uncertain. This prevents the same error next session.

## Rules

- **Do not guess again.** If research doesn't yield a clear answer, say so.
- **Do not skip web search.** Even if you "know" the answer now, verify it.
- **Do not provide multiple options** unless genuinely ambiguous. One correct approach, not hedging.
- **Screenshots**: extract all visible text, search for the exact error string.
- **Ambiguous /nope**: assume the most recent suggestion was wrong, research it. If it was actually correct, say so — with evidence.
