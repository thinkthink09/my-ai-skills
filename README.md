# alan-skill

A collection of Claude Code skills for deep thinking and explanation.

## Skills

### `/alan-debate`
Runs a structured adversarial debate on hard questions. A Host–Proposer–Challenger
triangle surfaces hidden assumptions, stress-tests arguments across multiple layers,
and synthesises a defensible position with a quality checklist before concluding.

Best for: strategic decisions, architecture trade-offs, policy questions, anything
where a confident first answer might be wrong at a deeper level.

### `/alan-fable`
Explains any complex concept — algorithm, theorem, academic framework — as a short
fable. A concrete story with characters, conflict, and resolution that makes the core
idea memorable without requiring domain expertise.

Best for: graduate/doctoral-level concepts that need to be communicated clearly to
a non-specialist audience. Also triggered automatically by `/alan-debate` when the
synthesis references complex methodology.

## Installation

Add to `~/.claude/settings.json`:

```json
"extraKnownMarketplaces": {
  "alan-skill": {
    "source": {
      "source": "github",
      "repo": "thinkthink09/my-ai-skills",
      "ref": "main"
    }
  }
}
```

Then install via the Claude Code marketplace.
