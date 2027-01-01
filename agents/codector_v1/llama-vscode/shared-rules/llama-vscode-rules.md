<!-- Rules exclusively for the llama-vscode extension. Other AI agents ignore this file. -->
# Compiling & Launching
- Do not launch or run the application unless asked.
- Prefer lightweight builds/checks for verification when needed, like:
  - .NET: `dotnet build --no-restore`
  - Java: `javac -d out <modified_files>` 
  - Godot: `godot --headless --check-only --script <path>`
