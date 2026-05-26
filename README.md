# design-claude-md

A `CLAUDE.md` style guide for writing design documents with Claude (or any LLM that takes a system prompt or context file).

It's the file I point Claude at when I'm writing or reviewing a design doc. The rules cover tone, structure, AI-style patterns to avoid, how to handle decisions, and how to push back on hedging language.

## Use

Drop `CLAUDE.md` into the root of your project (or wherever your editor's Claude integration looks for context). Claude will pick it up and follow the rules when you work on design docs.

```
cp CLAUDE.md ~/path/to/your/design-doc-repo/
```

## What's in it

- Tone and voice
- Structure
- Patterns to avoid (the AI-style ones)
- Specifics over abstractions
- Diagrams
- Iteration discipline
- Length
- Decision framing
- Naming
- What to do when the author pushes back

## Contributing

This is a personal style guide. PRs welcome if you've found patterns that work, but the goal is to keep it short and opinionated rather than complete.
