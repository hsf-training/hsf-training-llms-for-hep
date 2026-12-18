# Sandboxing Coding Agents

:::{admonition} Overview
:class: note
**Questions**

* Why are permission prompts not enough to keep a coding agent from damaging your files?
* How can you limit what a coding agent can do on your machine?

**Objectives**

* Know which harnesses have built-in sandboxing and how to turn it on.
* Run a harness without built-in sandboxing, such as OpenCode, inside a bubblewrap sandbox.
* Know when a container or a virtual machine is worth the extra effort.
:::

A coding agent runs commands on your machine with your user's permissions. A misunderstood instruction can delete files outside the project, overwrite input data, or read your SSH keys and grid proxy. Permission prompts help, but after the hundredth prompt most people approve without reading.

Permission rules that look at the command line are also easy to get around. Suppose you deny shell commands that write outside the project directory, such as `rm` or `cp` with a path in your home directory. When the agent hits that rule, it can write a short Python script that does the same thing and run `python cleanup.py`, which looks harmless and matches none of your rules. Models do this readily, not out of malice but because they are trained to find another way when a command fails. The rule only sees the command, not what the script does.

A sandbox works at a different level: the operating system blocks the write, whether it comes from `rm`, a Python script or a compiled program. A sandbox limits what the agent's commands can do, whatever you approve: typically, it can write only inside the project directory, and it cannot see the rest of your home directory.

## Built-in sandboxing

Some harnesses ship with a sandbox:

- **Claude Code:** run `/sandbox` inside a session and choose a mode. Shell commands then can only write to the project and temporary directories, and Claude Code asks before they connect to a new host. On Linux and WSL2 this needs `bubblewrap` installed. See the [sandboxing documentation](https://code.claude.com/docs/en/sandboxing).
- **Codex:** runs commands in a sandbox by default. The `workspace-write` mode allows writes only inside the project and blocks network access; choose it with `--sandbox` on the command line or in `~/.codex/config.toml`. On Linux and WSL2 it also uses `bubblewrap`. See the [sandboxing documentation](https://developers.openai.com/codex/concepts/sandboxing).

These sandboxes are a big improvement over no sandbox, but it helps to know what they do not cover:

- **They apply to shell commands.** The harness's own tools for reading and editing files do not run inside the sandbox; what they can touch is decided by the permission settings instead.
- **Reading is mostly allowed.** The defaults restrict where commands can *write*, but commands can still read most of your files, including `~/.ssh` and your grid proxy, unless you add rules that deny them.
- **Network access is only partly restricted.** Codex blocks it by default in `workspace-write` mode, but once a host is allowed (for example to install packages or reach a code-hosting site), a command can also use it to send data out.
- **There is an escape hatch.** When a command fails because of the sandbox, the agent can ask to rerun it outside the sandbox. This needs your approval, so read the request before saying yes; Claude Code also lets you turn the option off with `allowUnsandboxedCommands` in the sandbox settings.

These sandboxes are designed to catch an agent's mistakes, not to contain an attacker, for example one who has hidden instructions in a file the agent reads. Claude Code's documentation says explicitly that its sandbox is not a security boundary. The [bubblewrap script](#bwrap-sandbox) below is stricter in one respect: it hides your home directory entirely, so there are no credentials to read.

**OpenCode has no built-in sandbox.** Its [permission settings](https://opencode.ai/docs/permissions/) decide which actions need your approval, but whatever it runs has the same access to your files and network as you do.

(bwrap-sandbox)=
## Your own sandbox with bubblewrap (Linux and WSL2)

[bubblewrap](https://github.com/containers/bubblewrap) (`bwrap`) is the tool that Claude Code and Codex use on Linux, and you can call it directly to sandbox any harness. It starts a process in a new, empty filesystem view in which you choose which directories appear and whether they are writable. It needs no root privileges or daemon. Install it with your package manager (`sudo apt install bubblewrap` on Ubuntu, `sudo dnf install bubblewrap` on Fedora).

The script below runs a command with the system directories read-only, an empty home directory, and write access only to the current directory and OpenCode's own configuration and data directories. Save it as `agent-sandbox` somewhere on your `PATH` and make it executable with `chmod +x agent-sandbox`:

```bash
#!/usr/bin/env bash
# Run a command with write access only to the current directory.
# Usage: agent-sandbox opencode
set -euo pipefail

# Directories where OpenCode keeps its settings, login and history.
oc_dirs=(
  "$HOME/.config/opencode"
  "$HOME/.local/share/opencode"
  "$HOME/.local/state/opencode"
  "$HOME/.cache/opencode"
)
mkdir -p "${oc_dirs[@]}"
oc_binds=()
for d in "${oc_dirs[@]}"; do oc_binds+=(--bind "$d" "$d"); done

exec bwrap \
  --ro-bind /usr /usr \
  --ro-bind-try /bin /bin \
  --ro-bind-try /sbin /sbin \
  --ro-bind-try /lib /lib \
  --ro-bind-try /lib64 /lib64 \
  --ro-bind /etc /etc \
  --proc /proc \
  --dev /dev \
  --tmpfs /tmp \
  --tmpfs "$HOME" \
  --ro-bind-try "$HOME/.opencode" "$HOME/.opencode" \
  --ro-bind-try "$HOME/.gitconfig" "$HOME/.gitconfig" \
  "${oc_binds[@]}" \
  --bind "$PWD" "$PWD" \
  --chdir "$PWD" \
  --unshare-all \
  --share-net \
  --die-with-parent \
  "$@"
```

Then start the agent from your project directory through the script:

```bash
cd my-analysis
agent-sandbox opencode
```

Inside the sandbox, `~/.ssh`, your grid proxy, and every other file in your home directory simply do not exist, and anything written outside the project directory and `/tmp` fails (`/tmp` is a fresh, empty directory that disappears when the agent exits). Network access is kept, since the agent has to reach the model provider. That also means a misbehaving agent could still send the files it can see to the outside world, and it can of course still break the project directory itself, so keep it under version control.

A few things to adapt:

- Every directory the agent needs must be listed. If you installed tools in your home directory (for example `uv`, conda or `nvm`), add a `--ro-bind` line for them; add a `--bind` line for a directory it should be able to write to.
- To give the agent input data that it must not modify, mount it read-only with `--ro-bind /path/to/data /path/to/data`.
- To try the sandbox, run `agent-sandbox bash` and look around: `ls ~` should show only the directories you listed, and `touch ~/test` should fail.

Patrick McCanna's [detailed write-up of Claude Code constrained by bubblewrap](https://patrickmccanna.net/a-detailed-writeup-of-claude-code-constrained-by-bubblewrap/) goes through a similar script line by line, and includes tests to check that the sandbox does what you expect.

bubblewrap only exists on Linux. On macOS, the built-in sandboxes of Claude Code and Codex use Apple's own sandbox, Seatbelt, which you can also call directly with the `sandbox-exec` command. Its rules are written in a small profile language that allows or denies access to individual paths, so a script like the one above looks quite different. The command is marked as deprecated, although it still works. Amin Roosta's write-up on [sandboxing OpenCode on macOS](https://aminroosta.github.io/tools/llm/security/macos/2026/02/25/sandboxing-opencode-on-macos.html) walks through a complete profile. If you would rather not maintain one yourself, use a harness with a built-in sandbox or run the agent in a container.

## Going further: containers and virtual machines

For most day-to-day work, the sandboxing above is enough. If you want a stronger boundary, for example to let an agent run for a long time without supervision, run the harness inside a container (Docker, Podman or Apptainer) or a dedicated virtual machine, so that it only sees the files and credentials you put there.

<!-- TODO: container (Docker) setup, to be written by another contributor. -->

:::{admonition} Key Points
:class: important

* A coding agent runs commands with your permissions. A sandbox limits what those commands can do, whatever you approve.
* Permission rules only see the command line: an agent can get around them by writing and running a script. A sandbox is enforced by the operating system, so it also covers scripts.
* Claude Code (`/sandbox`) and Codex (`--sandbox workspace-write`) have built-in sandboxes; OpenCode only has permission rules.
* On Linux, you can sandbox any harness yourself with bubblewrap: expose only the project directory as writable and hide the rest of your home directory.
* Network access is usually still allowed, so a sandbox does not stop an agent from sending out the files it can see.
* For a stronger boundary, run the agent in a container or a dedicated virtual machine.
:::
