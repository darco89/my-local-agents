# Codector
Codector is an AI Agent that I use for coding assistance, based on small local AI Models.

***

# `copilot-github` directory
> WIP!  

**For global configuration**  
This file should match the path `%USERPROFILE%\.copilot\agents\name.agent.md` - you might have to create the folder "agents", as it doesn't exist by default.

**Per-project (workspace)**:  
Use `.github/agents/name.agent.md` in your project root

> The copilot-github profile was not really prepared or tested, but worked as POC.

***

# `copilot-vscode` directory

> WIP!  

This file should be pasted in: <?>

In the VS Code Agent Pane `(Ctrl+Shift+A)`, it will be bloated with pre-injected context from Copilot's harness. 
Still, we can add our own set of instructions, with a `name.agent.md` file.

> The copilot-vscode profile was not really prepared or tested, but worked as POC.

***

# `llama-vscode` directory

Create and Initialize Codector in *llama-vscode*:
- Press `Ctrl+Shift+A` to open *llama-vscode Agent Pane*.
- Create a new agent for Codector and set its *System Instructions*.
- Select or create an environment with *Codector* chosen as your agent.
- Start a new conversation:
  Type `/init-codector` in order to load *Codector* and prepare VS Code workspace to work with it.


## **commands**

Contains the `codector-init-command.md` to initialize Codector:
- This should be added to *llama-vscode commands* using the extension's Main Menu.
- When executed, brings necessary context files and "eventual shared folders" to current workspace.

## **instructions**

Paste `codector-instructions.md` content in *llama-vscode* Agent's System Instructions. It contains the *llama-vs-code* ***System Instructions*** for Agent:
 - Identifies Codector
 - Defines agent behavior and workflow for the project.  
 
## **shared-rules**

Contains the **`llama-vscode-rules.md`** with the ones that Codector expects to exist.

This file path should be referenced in the VS Code setting "`llama-vscode.agent_rules`". Or just leave `llama-vscode-rules.md` file in the root of your VS Code workspace and it will ignore the settings' path.
  
> **Note**  
These rules are shared among agents used by llama-vscode (only this extension's).

***

# `opencode` directory

> WIP!  

Providing one simple and another more complex examples to configure Codector in Opencode. These are "global settings" config examples.

***

# `t3code` directory
> WIP! 

In our setup, T3 code uses our Ubuntu's OpenCode agents, therefore we use Opencode's context files, commands, etc.

### Enjoy codector!