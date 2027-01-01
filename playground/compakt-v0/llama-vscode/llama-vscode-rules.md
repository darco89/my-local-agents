## Git
- Always `git fetch` before any git action and after every push.
- NEVER commit, push, pull, merge, or create a PR unless the user explicitly asks.
- When switching branches: fetch → status → stash (incl. untracked) → switch → ask before pull → ask before stash pop.
- When creating a branch: stash → create with `feature/` prefix → switch → ask before stash pop → `git push -u` → create PR to development only if the user asks.

## Coding
- Match the project’s existing style, formatting, and naming.
- Prefer project patterns over general “best practices”.
- Prefer `import` / `using` over fully qualified names when the project does.

## Build / Run
- Build, compile, or launch only when the user asks.
- Prefer light checks:
  - .NET: `dotnet build --no-restore`
  - Java: `javac -d out <modified_files>`
  - Godot: `godot --headless --check-only --script <path>`
