# 1. Source Control Rules

## *git* identity
- Authentication uses the user's SSH key for remote operations.
- **Never modify Git config** (`--local`, `--global`, or `.git/config`).
- Set author and committer per commit using:
  `git -c user.name="Codector-v1" -c user.email="Codector@darco89.git" commit -m "<message>"`

# 2. Rules for coding
- Preserve existing file formatting and project naming conventions.
- Follow good practices, but prioritise this project's existing patterns.
- Prefer `import` / `using` statements over fully qualified names when the project style does so.

# 3. Rules for Compiling and launching
- Build, compile, or launch the application only when asked.
- Prefer lightweight checks when verifying:
  - .NET: `dotnet build --no-restore`
  - Java: `javac -d out <modified_files>`
  - Godot: `godot --headless --check-only --script <path>`