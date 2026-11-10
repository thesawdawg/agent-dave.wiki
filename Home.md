# Beyond the Prompt: Build Your Own Co-Worker

Welcome! In this hands-on workshop with Sawyer Borror, you’ll build and customize **DAVE**, the Digital Assistant for Various Endeavors, using the pi coding agent.

The workshop starts at **1 p.m.** Please arrive at **12:55 p.m.** for a short setup. Sawyer will be available before the presentation to help with any issues.

## Quickstart

You can complete setup when you arrive. If you’re bringing a laptop, bring its charger. Connection details and an API key will be provided on your workshop handout; you can wait until you arrive to enter those.

### Using a lab machine

1. Find a partner. Two people per machine works well: one types, one navigates, and you swap each loop.
2. Press **Ctrl + Alt + T** to open a terminal.
3. Copy and run this command:

   ```bash
   git clone https://github.com/thesawdawg/agent-dave && cd agent-dave && ./setup.sh
   ```

4. Follow **Finish setup** below.

### Bringing a Mac or Linux laptop

Open Terminal and run:

```bash
git clone https://github.com/thesawdawg/agent-dave && cd agent-dave && ./setup.sh
```

You need Git, curl and tar; Linux also needs xz and an existing VS Code installation. Setup can install VS Code on macOS. If a prerequisite is missing, ask Sawyer for help or pair with someone at a lab machine.

### Bringing a Windows laptop

Open **PowerShell** and run these commands one at a time:

```powershell
git clone https://github.com/thesawdawg/agent-dave
cd agent-dave
powershell -ExecutionPolicy Bypass -File setup.ps1
```

**No Git installed?** Download the [starter ZIP](https://github.com/thesawdawg/agent-dave/archive/refs/heads/main.zip), extract it, and open PowerShell in the extracted folder containing `setup.ps1`. Then run:

```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
```

The execution-policy option applies to this invocation; it does not permanently change your PowerShell execution policy.

### Finish setup

1. When asked for the studio address, press **Enter** to accept `https://gpt.lib.k-state.edu`, unless your handout specifies another address.
2. Enter the API key from your handout. It stays hidden while you type.
3. Setup checks the connection and opens VS Code in a profile called **DAVE**. When you see **READY.md**, you’re ready for the workshop. Wait for the presentation before starting the agent.

Setup installs the workshop tools and configures your terminal and the agent so the tools can run, without requiring an administrator password. It is designed to leave your personal documents and projects alone. It does update terminal configuration and may update existing pi connection settings; see [What Setup Changes](https://github.com/thesawdawg/agent-dave/wiki/What-Setup-Changes) for details.

**Stuck?** Sawyer is available before the presentation. You can also use [Troubleshooting](https://github.com/thesawdawg/agent-dave/wiki/Troubleshooting). If downloading fails, ask for the offline copy or pair with a neighbor.

## During the workshop

- [Activities](https://github.com/thesawdawg/agent-dave/wiki/Activities): every exercise, its timing and what a completed result looks like.
- [Workshop worksheet](https://github.com/thesawdawg/agent-dave/blob/main/templates/my-workshop.md): record your own task, checks and result.
- [Checkpoints](https://github.com/thesawdawg/agent-dave/wiki/Checkpoints): finished files to help you catch up.
- [Examples](https://github.com/thesawdawg/agent-dave/wiki/Examples) and [Practice Kits](https://github.com/thesawdawg/agent-dave/wiki/Practice-Kits): personas, skills and sample inputs.
- [Pi CLI Reference](https://github.com/thesawdawg/agent-dave/wiki/Pi-CLI-Reference): commands and options.

## Take your work home

Before leaving, save your edited `AGENTS.md`, your custom skill folder under `.pi/skills/`, `my-workshop.md`, and your sample input and output to your own storage. Each partner needs a copy. Downloading the starter again will not recover the changes you made today.

On a shared lab machine, remove the saved workshop key after you finish:

```bash
./setup.sh --forget-key
```

On Windows:

```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1 -ForgetKey
```

Use [Build Your Own](https://github.com/thesawdawg/agent-dave/wiki/Build-Your-Own) to reconnect DAVE on your computer, [Skill Designer](https://github.com/thesawdawg/agent-dave/wiki/Skill-Designer) to create another skill, and [Resources](https://github.com/thesawdawg/agent-dave/wiki/Resources) for further reading.

Workshop by Sawyer Borror · sawyerb@ksu.edu
