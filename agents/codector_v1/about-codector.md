# Codector-v1
Codector is an AI Tools Model Agent based on Qwen3.5-4B (Q4).

It is designed to be used in VS Code via llama-vscode extension.

It does not have vision recognition features. v2 will include a mmproj.

# USER MANUAL

## Launch Qwen3.5 in llama.cpp:
- **Server** (`...\model-launchers\qwen3.5-4B-twoodys-server.sh`)

## Configure AI Models with llama-vscode ()
- llama-vscode Menu: `Ctrl+Shift+M` 
- llama-vscode Panel: `Ctrl+Shift+A`
- in llama-vscode Menu: add `External Tools Model`
  - Name it and set a description.
  - Target llama.cpp endpoint (http://127.0.0.1:8080).
  - Make sure to select it, see llama-vscode Panel current environment.
  - Start a new chat to make sure codector replies.

## Create and setup an agent
TODO

## Create and Initialize Codector
`Ctrl+Shift+A` opens llama-vscode panel.

Start chatting and working with Codector in VS Code, via llama-vscode Extension.

run `init-codector` in order to load specific agent context and prepare vscode workspace to work with it.

Enjoy!