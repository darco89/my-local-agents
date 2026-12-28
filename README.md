# **ai-local-agents** - custom agents with *llama-vscode*


> **About:**

This is the first project I created to learn about agentic programming.

This is a **custom agents repository**, to keep the files used to configure local agents to my liking. Not necessarily the best configurations, but they have small models in mind.

> **llama-vscode** allows you to customize agents on top of a *raw-ish* harnass.

- This project explores customized sets of agents' instructions to work with local models, on a harnass that doesn't inject much context by itself (llama-vscode).

> **Environment Stack:** 
- Local Model with inferece by `llama.cpp` (*localhost:8080*)
- Local Custom Agent on a `llama-vscode` harnass (in ***VS Code***).

> **Agents here**:  
- **Codector_v1** is my first final result of this playground - a VS Code Assistant, available here as an example. Use it as your own assistant, or build one yourself based on its files.

> **Hints:** 

- `Ctrl+Shift+A` -> open *llama-vscode Pane*

- `Ctrl+Shift+M` -> open *llama-vscode Menu*

# How to use agents from this project

> **Checklist**  
Make sure you have your **model** already **running** with `llama.cpp`.  
Make sure you have `llama-vscode` extension installed in your **VS Code**.  
Connect your local **model** and create an **agent** with llama-vscode, via `Ctrl+Shift+M`

**1.** Choose an **agent** from this repository and get:
 - its "**instructions.md**" file content:  
   Paste the content into the System Instructions of a new llama-vscode Agent 
   (`Ctrl+Shift+M` -> `Agents..`).
 - its "**init-command.md**" file content:  
  Paste the content into a new llama-vscode command: `Ctrl+Shift+M` -> `Commands..`

**2.** With *llama-vscode Agent Pane*, set your Environment to use your local model and agent.

**3.** Create a **new conversation** window and type `/init-command`:
  - Your local agent should use llama-vscode tooling to bring the remaining context-files to your workspace, as well as the shared folders you would like.

# Voilá! Enjoy the agent!

## Creating a model with *llama-vscode*: 

This will allow you to work with your local model.

With *llama-vscode Main Menu*, create a **Tools Model** (`Ctrl+Shift+M` -> **Models...**) - Create external model, pointing to your own model's *port* running on `llama.cpp` (e.g. http://127.0.0.1:8080). 

## Creating Agents with *llama-vscode*: 

- With *llama-vscode Main Menu*, create an **Agent** (`Ctrl+Shift+M` -> **Add Agent**):
  - Give it simple **System Instructions** (via *llama-vscode* pane)
  - Assign some **Tools** for the agent to use (click the tools gizmo)
  - Start by a new conversation and test *llama-vscode tools calling* compatibility.
- Create/update the agent-context files **in the root of this project:** `AGENTS.md`, `USER.md` and `SOUL.md` (that will be the starting context of your agents sessions).

**Ready to start testing your custom agent!**

# Using and saving agent *md files*

> Add a folder under **playground** directory, for the new agent: 

- Play around with the `context files` available (`instructions`, `SOUL.md`, etc). Use tools, create (*llama-vscode*) commands, try MCPs. Store growing number of relevant .md files here.


### When happy with the agent behavior:

Separate good files from the playground dump. 

I suggest the creation of an `init command` to load the agent context into other workspaces effortlessly, along with useful directories that he can (collaboratively) work on, outside of projects' root.

3. Create an `init command` that achieves:
  - 3.1. Load the agent-context files to the root of the directory.
  - 3.2. Create a VS Code workspace file that also loads a folder where you share Agents data (inputs, outputs, reports, etc)
    This is useful so your agents have access to folders outside the main project directory (since they are limited to workspace's scope).

4. Make sure llama-vscode shared rules fit to the agent role, or change accordingly.


> by: [darco89](https://github.com/darco89)