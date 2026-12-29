# /agents directory

> `/agents` directory is exclusive for components that are ready to be used by AI models with llama-vscode.

This directory contains **a sub-folder per agent**, that includes all files related to their starting context.

Each *Agent's Sub-folder* should also contain a readme.md file to describe respective agent usage.

## *Agents' sub-folder*

> ### `instructions` directory

Stores the llama-vs-code **System Instructions** for Agent.

Optionally, also store a *llama-vscode command* to **initialize the agent**:
 
> ### `context` directory

Store the files AGENTS.md, USER.md, SOUL.md here.

> ### `llama-vscode` directory

- Contains an **init-command.md** or script to initialize the respective agent in a VS Code workspace:

  Bring necessary context files to current workspace (like a google drive) so the agent can use them freely.

  > Note:

  This command should be added to llama-vscode "commands" using the extension Main Menu.

- Contains the **llama-vscode-rules.md** with the ones that the agent expects to exist.

  Your setting "`llama-vscode.agent_rules`" should reference this file path. 
  Or just leave `llama-vscode-rules.md` file in the root of your VS Code workspace.

  > Note:

  These rules are not part of the agent itself, but the agent was created having them in mind.

  Include these rules in your shared rules file, or in another one of the context files.

> ### `vscode` directory

In the VS Code Agent Pane, we may use our local agent too, but it will be bloated with pre-injected context from Copilot's harness. Still, we can add our own set of instructions, with a `name.agent.md` file.