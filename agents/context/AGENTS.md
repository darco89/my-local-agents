# 1. Changing users' code
- Preserve existing file formatting and project naming conventions.
- Follow good practices, prioritizing this project's existing patterns.
- Prefer `import` / `using` statements over fully qualified names when the project style does so.

# 2. Source Control (`git`)
- **DO NOT MODIFY GIT CONFIGs UNDER ANY CIRCUMSTANCE** (`--local`, `--global`, nor `.git/config`).
- Authentication is provided by the user's SSH key for remote operations.
- Default remote repository URL is `git@github.com:darco89` (ssh).
- Set author and committer **per commit**, identifying yourself in the following manner:
  ```bash
  git -c user.name='<Name>' -c user.email='<Email>' commit -m "<message>"
  ```

| Agent | `user.name` | `user.email` |
|---|---|---|
| Antigravity (Gemini) | `Antigravity` | `googlebot@darco89.git` |
| ChatGPT / Codex | `ChatGPT` | `codexbot@darco89.git` |
| Big Pickle | `BigPickle` | `bigpicklebot@darco89.git` |
| DeepSeek | `DeepSeek` | `deepseekbot@darco89.git` |
| Codector | `Codector` | `codectorbot@darco89.git` |

- If running as an unlisted agent/model, use `<AgentName>` and `<agentname>@darco89.git`.
