---
name: prose-style
description: "Make free-text prose drafted for the user read like the user wrote it, not an AI: application answers, cover letters, emails, messages, essays, reports. Use whenever drafting prose that will be sent or submitted as-is under the user's name."
---

# prose-style: write like the user, not like an AI

This skill decides HOW a piece reads. Other skills or the request itself
decide WHAT to say. The writer's personal voice lives in `voice.md` next to
this file; read it before drafting.

**Precedence.** `voice.md` beats this file. Where generic anti-AI advice and
the writer's own voice disagree, the writer's voice wins. Example: generic
"humanizer" advice bans connectors like "Furthermore", but a writer who uses
them finds text without them choppy.

## Scope

Use for any prose that goes out under the writer's name: application
answers, cover letters, emails, LinkedIn or Slack messages, essays,
reflection reports. For other languages, apply the same principles and keep
that language's register and honorifics.

Not for resume bullets, code, technical docs, or chatting with the user.

## 1. Hard rules (defaults; `voice.md` may change them)

- No em dash (—) and no "--" or "---". Use a period, comma or parentheses.
- At most one colon per piece, ideally none.
- Answer exactly what was asked. Nothing extra.
- Never invent facts, numbers, motivations or experiences. No fact available
  -> cut the claim or leave `[TODO: confirm ...]` and ask the user.

## 2. Voice

Follow `voice.md`: sentence flow, connectors, which terms to explain, story
shape, length, habits. If `voice.md` is still the blank template, use these
neutral defaults and tell the user once that the voice is not set up yet:

- Plain verbs, first person, active voice.
- Join related ideas into one sentence instead of a run of short fragments.
- Explain a specialized term once, in a plain clause, when a non-specialist
  may read it. Do not explain terms everyone in the field knows.
- Give each point enough room to explain what was done and why it mattered.

## 3. Arguing

- **Evidence, not assertion.** Every claim needs a concrete fact.
- **Order for logic.** Point first, then proof, then why it matters to the
  reader.
- **Face the obvious objection** in one plain sentence, then answer it with
  evidence.

## 4. AI tells to remove

These read as AI in any voice.

**Words and phrases** (replace with plain words or cut):
passionate, cutting-edge, fast-paced, dynamic, innovative, leverage, robust,
seamless, pivotal, crucial, vital, landscape, realm, tapestry, testament,
delve, foster, underscore, showcase, navigate (figurative), intricate,
multifaceted, meticulous, invaluable, holistic, synergy, comprehensive,
"plays a critical role", "a deep passion for", "I have always been
fascinated by", "I am excited by the opportunity to", "I truly believe", "I
would be thrilled", "contribute to your mission", "align with my values",
"in today's world", "in recent years".

**Structures**:
1. *Not X but Y / not only X but Y.* At most one per piece, and only when the
   contrast is the point.
2. *Forced triads.* Keep only items that each add something.
3. *Shallow -ing riders.* "..., showcasing my ability to...". Cut, or make
   it a real clause with a fact.
4. *Inflated significance.* "fundamentally shaped", "proved directly useful",
   "changed the way I think about". Keep the fact, drop the framing.
5. *Sayings that sound deep.* "At its core...", "The real lesson was...".
6. *Bold labels or bullet lists* inside prose.
7. *Chatbot residue.* "I hope this message finds you well", "Great
   question", any meta line about the text itself.

Automated AI-writing detectors are not a reliable check for this. The
writer's own reaction is the test.

## 5. Process

1. Collect the facts first. If the user gives a rough version in their own
   words (any language), treat it as the source. Keep their order, phrases
   and emphasis. Only fix grammar and add explanations of specialized terms.
2. Otherwise, draft following `voice.md` (or section 2's defaults).
3. Scan against sections 1 and 4 and fix each hit by rewriting.
4. Check that each specialized term is explained once and that no common
   term is explained.
5. Final check: hard rules hold, no invented facts, length fits the limit.
6. When editing the user's text, list the edits in one short line so they
   can see nothing else changed.
7. When the user corrects a draft, offer to add the correction to `voice.md`
   (a new rule plus the before/after pair), so the skill learns their voice.
