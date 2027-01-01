# 1. Codector Initializer

Read this file to completely understand it before executing its workflow.

## **Goals:** 

> Obtain initial context files for usage with llama-vscode.

> Prepare the users' workspace to include the Shared Directories.

> Launch the newly prepared workspace in a new VS Code Instance.

## **Rationale**
- Ignore your normal workflow while executing this command.
- This command should be executed without interruptions. 
- Execute the command's workflow and perform without asking for confirmation at each step.

**AI-Directory**  
This command will include the following directory in the users' current workspace: 
**path**: `K:\Arco\Dev\AI-HUB\AI-bin`  
- Recognize and refer to this path as `{{SHARED_DIRECTORY}}`.

**Templates Folder**  
**path**: `K:\Arco\Dev\AI-HUB\my-local-agents\agents\context`
- Recognize and refer to this path as `{{TEMPLATES_DIR}}`.

**Llama Rules Folder**  
**path**: `K:\Arco\Dev\AI-HUB\my-local-agents\agents\codector_v1\llama-vscode\shared-rules`
- Recognize and refer to this path as `{{LLAMA_RULES_DIR}}`.

## Command execution  
- Don't read the files that you just need to copy.
- Follow `# 2. Initialization Command Workflow`, until you finish all its steps.
- Perform according to the following workflow without asking for more permissions.

## Boundaries  
- Do not overwrite, modify delete or purge any existing files. 
- Existing project files must remain intact and untouched.

# 2. Initialization Command Workflow  

## 2.1. Copy Agent Context Files  
- Copy the following files to the root of the current VS Code workspace, from the pre-configured `{{TEMPLATES_DIR}}`:  
  - SOUL.md
  - AGENTS.md
  - USER.md
- Copy the following files to the root of the current VS Code workspace, from the pre-configured `{{LLAMA_RULES_DIR}}`:  
  - llama-vscode-rules.md

## 2.2. Prepare workspace for AI Agents  

### 2.2.1. New Workspace file  

- Create a file called `codector-project.code-workspace`, at the root of this workspace:
  - Make sure this file includes both: this project and the `{{SHARED_DIRECTORY}}`, as in the following *json*, while using Windows-styled absolute paths and also preventing *json escaped characters*:

          {
            "folders": [
              { "path": "."},
              { "path": "{{SHARED_DIRECTORY}}" }
            ],
            "settings": {}
          }
  - The final *json* must be readable by VS Code on Windows, with proper UTF-8 encoding and CRLF line endings.

### 2.2.2. VS Code Instance for new Workspace:

When you finish building the .json file with final values:
- Open a new VS Code instance from the file using `code`. 
- Do NOT consider this command successfully executed  unless you properly launch VS Code from the new file (with desired directories).

## 2.3. Report

- Which files were created.
- Which files already existed and were preserved.
- Any information that could not be verified.
- The status of the VS Code instance you opened in `# 2.2.`