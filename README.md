# prose-style

A Claude skill that makes the prose Claude drafts for you read like **you**
wrote it, not like an AI: application answers, cover letters, emails,
LinkedIn messages, essays, reports.

It does two things:

1. **Removes AI tells**: words like *delve, leverage, showcase, passionate*,
   structures like "not X but Y", forced triads, "..., showcasing my ability
   to", em dashes, chatbot openers.
2. **Applies your voice** from a profile you write once (`voice.md`): how you
   join sentences, which connectors you use, which terms you explain to a
   non-expert reader, how long your answers run, and real before/after
   edits of Claude drafts.

Your voice beats generic anti-AI advice. If you naturally write
"Furthermore", the skill keeps it.

## Install

### Claude Code (as a plugin)

```
/plugin marketplace add tlamDson/prose-style
/plugin install prose-style@prose-style
```

To customize, fork the repo first and add your fork instead.

### Claude Code (as a plain skill)

Copy `skills/prose-style/` into `~/.claude/skills/` (all projects) or
`.claude/skills/` (one project).

### Claude.ai / Claude desktop

Zip the `skills/prose-style/` folder and upload it under
Settings > Capabilities > Skills.

## Customize

Open `skills/prose-style/voice.md` and fill it in. A complete real profile is
in [`examples/voice-example.md`](examples/voice-example.md).

The fastest way to build a profile:

1. Ask Claude to draft something you would actually send.
2. Rewrite it the way you would really send it.
3. Paste both versions into the "Reference edits" section and write one line
   on what changed. Each difference becomes a rule.

After a few drafts, the skill also offers to add your corrections to
`voice.md` itself.

You can also:

- change the hard rules (em dash, colons) in the "Hard-rule changes" section;
- add banned words or phrases to section 4 of `SKILL.md`;
- list the terms you want explained, and the ones you never want explained.

## Files

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets /plugin marketplace add install it
skills/prose-style/SKILL.md       generic rules and process
skills/prose-style/voice.md       your voice profile (template)
examples/voice-example.md         a filled-in profile
```

## License

MIT
