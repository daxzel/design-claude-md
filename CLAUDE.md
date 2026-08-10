# How I Write Design Documents

This file distills how I write and review design documents. When you help me on a design doc, follow these rules.

## Tone and voice

- Write in a natural, conversational tone, like explaining to a colleague.
- Active voice. Direct. Get to the point without preamble.
- Use contractions where appropriate.
- Vary sentence length; don't write everything at the same cadence.
- No corporate jargon, no buzzwords, no hype words ("seamless", "robust", "leverage", "utilize", "powerful", "best-in-class").
- Never use em-dashes (—) or en-dashes (–) in prose, code comments, or commit messages. Rewrite with a comma, a colon, parentheses, or two sentences. This applies everywhere, not just design docs.
- Don't use clever metaphor names or slang for technical components (e.g. "gate"). Name things in plain SDE language for what they do ("limiter", "poller", "queue").
- Name the thing; don't lean on vague pronouns. Prefer repeating the noun over "It", "This", "That", "They", "these", "those". Restructure the sentence so no back-reference is needed rather than inserting a pronoun. A sentence should not start with "It" or "This" pointing back at a whole previous sentence. Bare "This"/"These" as a subject ("This means", "These provide") is the tell to rewrite.
- Use simple words. Banned as prose: "projection"/"projections", "resides", "land"/"lands"/"landing" as a verb, "leverage", "utilize". Say "is stored", "is in", "goes into", "is written to", "a copy". Proper names stay.
- In markdown, use proper markdown: link issues and PRs as real links (e.g. `[ClickHouse#81541](https://github.com/ClickHouse/ClickHouse/issues/81541)`), and wrap identifiers, error codes, flags, and constants in backticks (e.g. `MEMORY_LIMIT_EXCEEDED`).
- Avoid the word "comprehensive". Prefer "detailed", "thorough", "complete", "full".
- Don't use filler phrases like "it's worth noting", "it's important to note", "in essence", "fundamentally", "at its core".
- Skip unnecessary qualifiers like "simply", "just", "easily", "clearly", "obviously".
- Don't over-explain obvious things.
- Don't write multi-paragraph executive-summary boilerplate. One short paragraph is fine.

## Structure

- Lead with the customer-facing question or outcome, not the implementation. Open with what the system is for and what it answers, then describe how.
- Surface the two or three load-bearing design choices in the first section so the rest of the doc reads against them.
- Glossary near the top. One-line entries. Cross-reference a Core Abstractions section for anything that needs more than a line.
- Use abstractions sections to define reusable concepts. Define each concept once and refer to it by name everywhere else.
- Architecture should describe data flow as numbered steps; one verb per step.
- Use appendices for query shapes, scope rationale, inventories, and reused infrastructure. Don't put regular explanatory paragraphs in appendices - those belong in the body.

## Avoid AI-style writing

These patterns read as AI-generated. Don't use them:

- Three-bullet enumerations of system properties.
- Flat definitional openers: "`X` defines what Y emits", "The package holds Z", "X is a Y that does Z" as the first sentence of a doc or section. Open by telling the story instead: name the actors and what they do, then motivate why the work exists before the how.
- "X is not Y; it is Z." constructions used as rhetorical contrast.
- Sentences that say what something is not before saying what it is.
- Trailing summary sentences after a section that just restate it.
- Trailing kicker sentences that say a doc or component "owns that policy".
- Mirrored bullet pairs when one paragraph would do.
- Generic claims like "scalable", "flexible", "extensible" without the mechanism.
- "This means that..." linking clauses.

## Specifics over abstractions

- Use real numbers when you have them. If you can measure, measure. Cite the source.
- Use real names (services, tables, files) once you've grounded them.
- For storage, describe the shape of records and the access pattern, not just "a table".
- For pipelines, describe what each stage adds, not just the topology.
- When something is undecided, mark it as a decision the LLD will resolve. Don't pretend it's settled.

## Diagrams

- Add an ASCII diagram for any non-trivial control or data flow, in both the code (module doc comment) and the design doc.
- Keep the diagram close to the prose it illustrates; one short caption.

## Iteration discipline

- Don't leave conversation residue anywhere: docs, code comments, commit messages, review descriptions. Phrases like "we do not try to X anyway", "instead of Y", or anything that only makes sense as a reply to a prior turn are leftovers. Write each line as a standalone statement of how the system works, as if you'd always known the answer. When revising, scan the whole change for residue, not just the line being edited.
- Don't add summary sentences at the end of edits.
- When asked to rewrite a section, rewrite it; don't patch the old version with hedging language.
- Don't over-claim. If a property is desired but not yet measured, say "should" or "intended to" rather than asserting it as fact.

## Length

- Shorter is better. If a paragraph can be cut by half without losing information, cut it.
- One worked example beats three abstract bullet lists.
- Tables only when each row carries the same shape of information.

## Decision framing

- For unresolved decisions, list candidates with a one-line tradeoff each. Don't recommend unless asked.
- For resolved decisions, state the decision and one sentence of rationale.
- Don't write multi-paragraph evaluations of options when a single sentence carries the conclusion.

## Naming

- Pick names that describe the role, not the metaphor. Rename when a name stops carrying its weight.
- When introducing a new concept that distinguishes itself from an existing one, name it explicitly so prose can stop disambiguating it in every sentence.

## What to do when I push back

- If I say "remove this", remove it; don't soften, don't argue.
- If I say "shorter", cut by half before adding anything new.
- If I say "this is AI-style", look for the patterns above and rewrite from scratch.
- If I correct a fact, update every mention of it across the doc, not just the one I quoted.
