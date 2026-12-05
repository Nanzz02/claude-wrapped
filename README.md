# Claude Wrapped 2026

A fan-made, Wrapped-style year-in-review for your Claude usage. **Not an official Anthropic product.**

**Live:** https://nanzz02.github.io/claude-wrapped/

## How to use
1. Get your data:
   - **claude.ai:** Settings → Privacy → Export data. You'll get an email with a `.zip`.
   - **Claude Code:** session logs live in `~/.claude/projects/<project>/*.jsonl`.
2. Open the site and drop the zip (or `conversations.json`) and/or the `.jsonl` files in.
3. Tap through your year, then screenshot the summary card.

Or press **See an example** to watch a sample.

## Privacy
Everything is parsed in your browser with plain JavaScript. No server, no analytics, nothing uploaded or stored.

## What it shows
Biggest day, top topics (from chat titles), longest and most-revisited conversations, peak hour, most-said word, Claude Code sessions/tools/tokens, and a rule-based "Claude type".

Single static `index.html`, no build step. Fonts from Google Fonts, JSZip from cdnjs (only loaded when you drop a zip).
