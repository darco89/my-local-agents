# 1. Codector Initializer

## **Goals:** 
> Provide the agent with initial context files.

> Prepare the users' workspace to include the AI-Hub directory structure.

> Launch this new workspace in a new VS Code Instance.

## Rationale
- Ignore your normal workflow while executing this command.
- This command should be executed without interruptions. 
- Execute the full workflow silently and report without asking for confirmation at each step.

**VS Code workspace**  
This command prepares the current users' project workspace to work with a custom local AI agent:
- It creates a `.code-workspace` file at the root of current workspace.
- Recognize and refer to the root of this VS Code workspace path as `{{ProjectRoot}}`.

**AI-Directory**  
This command includes the following folder in the users' current workspace.  
**path:** `K:\Arco\Dev\AI-HUB\AI-bin`  
- Recognize and refer to the **AI-Directory** path as `{{SharedDirectory}}`.

**Templates Folder**  
**path:** `K:\Arco\Dev\Projects\ai-local-agents\agents\codector_v1\context`

## Command execution
- Follow `# 2. Initialization Command Workflow`, until you finish all its steps.
- You may perform all actions necessary to achieve the command workflow without asking for more permissions.
- Don't read the files that you just need to copy.

## Boundaries
- Do not overwrite existing files.
- Do not modify source code or other project files.

---

# 2. Initialization Command Workflow

## 2.1. Copy Agent Context Files
- Copy the following files to the root of the current VS Code workspace, from the pre-configured `Templates Folder`:
  - SOUL.md
  - AGENTS.md
  - USER.md

## 2.2. Prepare workspace for AI Agents

### 2.2.1. New Workspace file

- Create a file called `codector-project.code-workspace`, at the root of this VS Code workspace:
  - Make sure this file includes both: the `{{ProjectRoot}}` and the `{{SharedDirectory}}`, as in this *json*:

          {
            "folders": [
              { "path": "{{ProjectRoot}}"},
              { "path": "{{SharedDirectory}}" }
            ],
            "settings": {}
          }

### 2.2.2. VS Code Instance for new Workspace:

- Open a new VS Code instance from the workspace file you created in prior steps.

## 2.3. Report

- Which files were created.
- Which files already existed and were preserved.
- Any information that could not be verified.
- The status of the VS Code instance you opened in `# 2.2.`