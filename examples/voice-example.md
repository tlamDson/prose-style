# Voice profile (example: a CS student writing job applications)

A real, filled-in profile. Copy the parts that fit you into
`skills/prose-style/voice.md`, or use it as a model for your own.
It was derived from the writer's own edit of a Claude draft (see
"Reference edits"), not from generic humanizer advice.

## Who is writing

- Name used in sign-offs: Liam
- Typical readers: recruiters, HR, hiring engineers
- Languages: English, sometimes Vietnamese (keep the right honorifics)

## Hard-rule changes

None. The defaults in SKILL.md hold.

## Sentence flow

Join related ideas into one sentence with "and", "so", "which", "instead
of". A run of short punchy sentences reads choppy. Short sentences are fine
for a result or a transition ("I fixed it on both ends."), not as the
default.

## Connectors

Use them at natural turns, roughly one per paragraph, not on every
sentence: "As a result", "Furthermore", "also", "so", "However", "instead
of". Do not pair two that mean the same thing ("Furthermore, ... also").

## Terms to explain / not explain

The reader may be a recruiter, not an engineer. The resume is compressed; a
message or answer is where the explanation goes. The first time a
specialized term appears, add a plain clause saying what it does, usually
with "which" or "so".

- Explain: cursor-based pagination, lazy loading, Redis cache, GitHub
  Actions matrix, mocking Kafka/MinIO/Qdrant, Dockerized staging,
  multi-tenant, JSONB, model routing.
- Never explain: CI/CD, PR, code coverage, API, database, frontend, backend.
  Explaining these reads as talking down and pads the answer.

## Story shape

Context and why it mattered, then "I fixed it..." with what was done and how
it works in plain words, then "As a result" with the number, then
"Furthermore" with the second change and its number.

## Length

Do not compress an answer to sound punchy. With no limit, give each story
room to explain, usually 200-250 words. Do not pad with explanations of
common terms.

## Habits and phrases to keep

Plain verbs, first person, active voice ("I switched", "I added").
Contractions are fine when they read naturally. Informal engineering phrases
like "hottest path" and "on both ends" stay when the writer supplies them.

## Reference edits

### Edit 1 (application answer about a chat app's performance)

Claude draft (too short, choppy, unexplained terms):
> I fixed it on both ends. On the API, I switched those datasets and the
> chat history to cursor-based pagination. In the React client, I lazy-loaded
> them so the page only fetched what the student was actually looking at.
> Latency dropped 70%, from 400ms to 120ms.
>
> Each chat session also reloaded the same context from the database, so I
> added a Redis layer to cache it.

Writer's version (grammar cleaned, voice kept):
> I fixed it on both ends. On the API, I switched those datasets and the
> chat history to cursor-based pagination, which loads messages as students
> scroll down instead of loading the whole chat history at once. I also
> lazy-loaded them, so the page only fetched what the student was actually
> looking at. As a result, chat latency dropped 70%, from 400ms to 120ms.
>
> Furthermore, each chat session reloaded the same context from the
> database, so I added a Redis layer to cache it. That cut queries to our
> primary database by 60%.

What changed: the specialized term got a plain-language explanation, "As a
result" and "Furthermore" connect the steps, and the second change got its
number.

### Edit 2 (DevOps answer)

Claude explained CI/CD, PR and code coverage. The writer cut all three
because anyone reading a tech application knows them.
