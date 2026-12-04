# Agent Harness TUI

A TypeScript command-line coding agent with an Ink terminal interface. The harness sends user requests and workspace tools to an OpenRouter chat-completions model, displays its progress, and asks for approval before it changes files or runs shell commands.

## Requirements

- Node.js 18 or newer
- npm
- An OpenRouter API key

## Get started

Install the dependencies:

```sh
npm install
```

Create a local environment file from the example:

```sh
cp .env.example .env
```

Set your OpenRouter key in `.env`:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

Start the TUI:

```sh
npm run dev
```

Enter a task at the prompt. The selected model is `openrouter/free`. The key is read from the environment at runtime; do not commit it or share it.

## Using the agent

The agent can inspect and search files in its workspace without approval. Before writing, editing, or deleting a file, or running a shell command, it displays the requested action and waits for your decision. Enter `y` or `yes` to approve; any other response denies the action.

The available tools are:

| Tool | Purpose |
| --- | --- |
| `read_file` | Read a UTF-8 text file |
| `list_files` | List entries in a workspace directory |
| `search_directory` | Find case-sensitive text in workspace files |
| `write_file` | Create or replace a file after approval |
| `edit_file` | Replace one exact text occurrence after approval |
| `delete_file` | Delete a file after approval |
| `run_command` | Run an approved shell command from the workspace |

The workspace is the `workspace/` directory under the directory where you start the app. File tools reject paths outside it and do not follow symbolic links for mutations. **Approved shell commands are not sandboxed**: they run with your user permissions, so review each command carefully; a command may access files outside the workspace.

Conversation messages are saved to `.agent-session.json` in the directory where you start the app and restored on the next launch. The `.env` file and session file are excluded by `.gitignore`.

## Project layout

```text
src/
  index.ts       Application setup, workspace root, and session lifecycle
  agent.ts       Model/tool loop and agent instructions
  openrouter.ts  OpenRouter API adapter
  session.ts     Local conversation persistence
  tools.ts       Workspace file and command tools
  types.ts       Shared message, tool, and hook contracts
  tui/index.tsx  Ink terminal UI and approval prompts
workspace/       Files the agent can work with
```

The TUI is the client boundary: it collects user input, displays model/tool events, and implements approval prompts. The agent loop coordinates model calls and tool execution, while the OpenRouter adapter handles provider-specific HTTP requests.

## Project commands

```sh
npm run dev       # Start the TUI
npm start          # Start the TUI
npm run typecheck  # Type-check the TypeScript source
```
