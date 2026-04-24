# /nope

A Claude Code skill that breaks the guess-fail-guess cycle. When Claude suggests something wrong, `/nope` forces it to stop guessing and research the correct answer from authoritative sources before responding.

Based on [ryanthegentry's nope.md](https://gist.github.com/ryanthegentry/80e5be7d6a4eddb37e6b123c53178f7c), streamlined.

## Install

```bash
# Copy to Claude Code commands
cp nope.md ~/.claude/commands/nope.md
```

Then type `/nope` whenever Claude gets something wrong.

## What it does

1. Identifies what was wrong (from context, screenshots, errors)
2. Researches the correct answer via web search (mandatory — no guessing)
3. Delivers the fix with evidence links
4. Fixes stale local context files that caused the error

## License

MIT
