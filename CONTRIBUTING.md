# Contributing

Thanks for helping make this Linux learning material clearer and more accurate. Useful contributions include fixing a command explanation, improving a beginner instruction, correcting a fixture or solution, and reporting a broken link.

## Before proposing a change

- Keep examples scoped to the fictional practice workspace whenever possible.
- Explain command effects in plain language, especially when an example can delete, overwrite, or change access to data.
- Do not add commands that require elevated privileges unless they are necessary to teach the topic; label them clearly and explain their effects.
- Do not add personal information, credentials, API keys, environment secrets, private paths, private host names, or unrelated production material.
- Keep examples self-contained and avoid scripts that execute a collection of commands without review.
- Preserve the fictional identities and data as fictional examples.

## Review checklist

Before submitting a change, check that:

- The instructions work from the documented working directory.
- Exercise and solution numbering still match.
- Relative Markdown links point to files that exist.
- Commands are quoted correctly and their paths match the fixture tree.
- Destructive or privileged commands have a clear warning.
- No personal identifiers, host-specific paths, or secret values were introduced.

Please describe what changed and why. If a change affects command behavior or safety, include a short example that makes the effect clear.
