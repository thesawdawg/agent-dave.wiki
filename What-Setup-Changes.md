# What setup changes

The setup scripts prepare DAVE and connect it to the workshop’s model service. They are designed to leave your personal documents and projects alone, but they do create and update tool configuration files. They are not limited to creating new files.

## Tools and downloads

Setup checks for existing tools and installs missing workshop tools in your user account: pi, Node.js when needed, uv, and the campus-events server’s dependencies. It also downloads the fetch server. On Windows it installs a private Git Bash if needed. On macOS and Windows it can install VS Code if missing; Linux requires an existing VS Code installation or an administrator’s help.

The scripts download and run upstream installers. Those installers may create or update their own tool files and configuration. Temporary installer files are removed afterward.

## Terminal configuration

- **Mac and Linux:** setup adds a PATH entry to your existing `.bashrc` or `.zshrc` if needed, so new terminals can find pi and uv. It may create or replace command links for uv and uvx next to pi, and for VS Code on macOS.
- **Windows:** setup updates your user PATH so the installed tools can be found. The PowerShell execution-policy bypass applies only to the command used to run setup.

## Agent configuration

Setup writes the studio connection and API key to pi’s `models.json` in its agent directory, normally `~/.pi/agent/`. Existing providers other than the workshop’s `aistudio` provider are preserved when the file is valid JSON. Reconnecting updates that provider. If the existing file is invalid JSON, the connection helper attempts to save a `.bak` copy before starting a fresh configuration.

The key is stored locally so the agent can use the service. Do not share the saved configuration file. On a shared machine, use the forget-key command after the workshop.

## VS Code

Setup opens the workshop folder in a separate profile named **DAVE**. The workshop’s workspace settings turn off VS Code’s built-in AI chat in that folder. You can switch back to your normal profile through VS Code’s profile menu.

## Questions or an existing pi setup?

Ask Sawyer before running setup if you want help understanding the changes or already use pi with your own configuration. You can participate with a partner on a lab machine.

Read the scripts: [Linux/macOS setup](https://github.com/thesawdawg/agent-dave/blob/main/setup.sh), [Windows setup](https://github.com/thesawdawg/agent-dave/blob/main/setup.ps1), and [connection helper](https://github.com/thesawdawg/agent-dave/blob/main/scripts/connect.mjs).
