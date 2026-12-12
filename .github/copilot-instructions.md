# General Copilot instructions

- Inspect relevant source, configuration, documentation, and tests before making changes. Derive the project stack and conventions from the repository rather than assuming them.
- Make the smallest change that fully addresses the request, and preserve existing behavior and established patterns.
- Use the repository's existing tools and commands. Run focused tests or checks for changed behavior, and clearly report checks that could not be run.
- Keep changes type-safe and handle errors explicitly. Validate inputs and avoid silent fallbacks.
- Do not add dependencies, change generated files, or modify unrelated code unless the task requires it.
- Never expose credentials, tokens, or other secrets in code, logs, tests, or documentation.
- If a missing requirement materially affects behavior or architecture, ask before choosing an approach.
