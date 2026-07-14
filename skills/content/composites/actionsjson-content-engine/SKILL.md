---
name: actionsjson-content-engine
description: >
  Orchestrate research, voice calibration, and iterative content production for
  actions.json agents. Combines GooseWorks voice/content skills with the
  actions.json browser contract, provenance requirements, and spoken-output
  constraints.
tags: [content, social, brand]
---

# Actions.json Content Engine

Use this composite when an actions.json agent must research a topic, preserve a
person or brand voice, produce content for multiple channels, and revise it from
observed feedback. It is an adaptation layer over the upstream GooseWorks
skills; it does not copy or replace those skills.

## Upstream skills used

- `brand-voice-extractor` for company voice from published material.
- `generate-voice-guide` for a person's X or LinkedIn voice.
- `create-x-content` and `create-linkedin-content` for channel drafts.
- `content-brief-factory` for competitive and customer-language research.
- `social-kit` when a coordinated X/LinkedIn/graphic package is requested.
- `youtube-apify-transcript` whenever a relevant YouTube source exists; do not
  silently omit transcripts because they are slow.

## Actions.json operating contract

1. Use the actions.json extension and its mapped site actions for browser work.
   Do not substitute debugger or arbitrary JavaScript access when a mapped
   action exists.
2. Before using a generic primitive, record the policy exception: the mapped
   action considered, the direct tool, why it was insufficient, and whether the
   fallback is generic or debugger-level.
3. Treat the current map as part of the deliverable. Exercise the exact
   actions.json workflow used for research or publishing and retain its
   postcondition evidence.
4. Keep source URLs, retrieval dates, transcript references, and media/link
   provenance with the draft. Never present an inferred claim as a sourced one.

## Voice and spoken-agent contract

- Resolve a voice guide before drafting; if none exists, run the appropriate
  upstream voice-guide skill or clearly label the output as a neutral draft.
- Preserve the author's observed vocabulary, rhythm, banned phrases, and
  formatting rules. Do not imitate private or non-public material.
- For spoken responses, lead with the useful answer, avoid marketing jargon,
  use short sentences, and offer one next action. Put detailed research in the
  written artifact rather than reading a long report aloud.
- Keep research, draft, critique, and revision as separate artifacts so a later
  revision cannot erase the evidence behind an earlier claim.

## Iterative workflow

### 1. Intake and source plan

Record audience, channel, objective, constraints, voice-guide path, and output
location. Build a source plan covering first-party pages, reputable references,
customer language, and YouTube transcripts when applicable.

### 2. Research and provenance

Run the applicable upstream research skills. Capture raw source text or a
transcript, URL, timestamp, and a short relevance note. For browser research,
save the actions.json action name and postcondition result alongside the source.

### 3. Draft and voice check

Generate the smallest number of genuinely distinct variants. Check every draft
against the voice guide's banned phrases, format rules, and evidence ledger.
Mark unsupported claims and unresolved links instead of filling them in.

### 4. Revision loop

Collect explicit feedback (human, evaluation rubric, or observed publishing
postcondition), classify each issue as factual, voice, structure, or channel
fit, and revise only the affected artifact. Re-run the voice and provenance
checks after every revision.

### 5. Delivery

Return the final artifacts, source ledger, revision notes, and the actions.json
postcondition evidence. If publishing through a mapped site action, verify the
published state independently before claiming success.

## Failure handling

- If a source is unavailable, record the failure and continue only with an
  explicitly narrower claim.
- If a mapped action fails, diagnose the action contract before falling back.
- If a voice guide conflicts with a channel constraint, preserve the guide and
  explain the deliberate channel adjustment.
- Never report a draft as published without a verified postcondition.
