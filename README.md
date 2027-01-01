# **my-local-agents** 


> **About:**

Custom agents configuration and initialization files repository.  
Keeps the files used to configure local agents to my liking, or yours - if you are willing to contribute.  
Not necessarily the best configurations, but the ones I have been using and work for me.

- This project explores customized sets of agents' instructions and context, to work with small local models, on different harnesses.

> **Agents here**:  
- **Codector** is my first custom agent - designed to be a VS Code Assistant. Available here as an example to follow.  
Use it as your own assistant, or build one yourself based on its files.

> **Environment Stack:** 
- Local Model with inference by `llama.cpp` - in my case: running on local WSL2's virtual Ubuntu.
- Local Custom Agent on the harness of your choice - in my case: running on Windows host.

# Using this repository

> Add a folder under **playground** directory, for your new agent. 

### Use this folder while optimizing your agent:
- save .md files (context files) that yielded good results here, as baselines' backups.
- keep on experimenting with the .md's you use in the actual projects you have, while keeping your "good versions" safe here.
- Play around with the `context files` available (`instructions`, `SOUL.md`, etc). 
- Store growing number of relevant .md files here.

### When happy with the agent behavior:

- Separate good files from the playground dump:  
Create a new agent sub-folder in this repository with the good ones. 

- I suggest an `init-command.md` to be included, to load the full agent context into any workspace effortlessly, along with useful directories that he can (collaboratively) work on, outside of projects' root. E.g., create an `init-command.md` that achieves:
  1. Load the agent-context files to the root of the directory.
  2. Create a VS Code workspace file (`.code-workspace`) that also loads a folder where you share Agents data (inputs, outputs, reports, etc)
    This is useful so your agents have access to folders outside the main project directory (since they are limited to workspace's scope).
  > *see `codector-init-command.md`*

Cheers!

> by: [darco89](https://github.com/darco89)