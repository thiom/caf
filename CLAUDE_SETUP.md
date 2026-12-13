# Using caf with Claude Code

This setup keeps the Mac awake (even with the lid closed) while Claude Code
works on a long task, for example overnight, and lets sleep return when it is done:

1. Claude runs `caf on` when it starts a task.
2. Claude runs `caf off` when the task is done, or when it gets stuck.
3. A **Stop hook** runs `caf off` automatically at the end of every Claude
   turn, in case Claude forgets.

The parts are:

| Part | File | Purpose |
|---|---|---|
| sudoers rule | `/etc/sudoers.d/caf` | lets `caf on`/`caf off` run without a password |
| permissions | `~/.claude/settings.json` | Claude can run `caf on/off/status` without a prompt |
| instructions | `~/.claude/CLAUDE.md` | tells Claude when to run `caf on` / `caf off` |
| Stop hook | `~/.claude/settings.json` | runs `caf off` automatically when Claude stops |

The steps below are for macOS. On Linux, skip step 2: caf uses no sudo there.

---

## 1. Install caf

Run from this folder:

```sh
mkdir -p ~/.local/bin
cp caf ~/.local/bin/caf
chmod +x ~/.local/bin/caf
caf status        # should print: caf: not active, sleep is normal.
```

If you get `command not found`, add `export PATH="$HOME/.local/bin:$PATH"` to
`~/.zshrc` (or `~/.bash_profile`) and open a new terminal. See
[README.md](README.md) for details.

## 2. Allow passwordless `caf on` / `caf off` (run these yourself)

Claude has no terminal to type a sudo password into. This rule allows **only**
the three exact commands that caf needs, not sudo in general. Run these in
your own terminal (they ask for your password):

```sh
echo "$(whoami) ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1, /usr/bin/pkill -f __caf_worker__" | sudo tee /etc/sudoers.d/caf >/dev/null
sudo chmod 440 /etc/sudoers.d/caf
sudo visudo -cf /etc/sudoers.d/caf
```

The last command must print `parsed OK`. If it reports an error, remove the
file right away: `sudo rm /etc/sudoers.d/caf`. A broken sudoers file can stop
sudo from working.

Check that it works without a terminal (no password prompt should appear):

```sh
caf on </dev/null && caf status && caf off </dev/null
```

`caf <hours>` still asks for a password. This is on purpose: allowing its
root timer process without a password would allow any root command.

## 3. Pre-approve the commands in Claude Code

Add these rules to `permissions.allow` in `~/.claude/settings.json`. Add them
to the existing list rather than replacing it:

```json
{
  "permissions": {
    "allow": [
      "Bash(caf on)",
      "Bash(caf off)",
      "Bash(caf status)"
    ]
  }
}
```

Without these rules Claude would stop and wait for permission to run
`caf off`, and at night nobody would be there to approve it.

## 4. Instructions for Claude (`~/.claude/CLAUDE.md`)

Add this section to `~/.claude/CLAUDE.md`. Create the file if it does not
exist. It applies to every project:

```markdown
## Keep the Mac awake during long tasks (`caf`)

`caf` is a local tool (`~/.local/bin/caf`) that prevents the MacBook from
sleeping, even with the lid closed. The user often leaves tasks running
unattended (e.g. overnight), so:

- **Before starting any task that is more than just answering a question**
  (editing code, running builds/tests, multi-step work, research, etc.), run
  `caf on` as the first step.
- **When the task is finished** — or if you stop because you are blocked,
  need user input, or hit an unrecoverable error — run `caf off` as the last
  step before your final reply.
- A Stop hook in `~/.claude/settings.json` also runs `caf off` automatically
  whenever you end your turn, as a safety net. Still run `caf off` yourself;
  and if you continue the task in a later turn, run `caf on` again.
- Optionally run `caf status` in between to verify it is still active.
- Do not run `caf` for plain questions or short conversational answers.
- Use only `caf on`, `caf off` and `caf status` (these are pre-approved);
  never `caf <hours>`, which needs a sudo password.
- If `caf` fails (e.g. "sudo needs a password"), mention it briefly to the
  user and continue with the task; do not try to work around it.
```

## 5. Stop hook (`~/.claude/settings.json`)

Add this under `hooks.Stop` in `~/.claude/settings.json`, next to any
existing hooks:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$HOME/.local/bin/caf\" status 2>/dev/null | grep -q \"sleep disabled\" && \"$HOME/.local/bin/caf\" off >/dev/null 2>&1 || true",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

The hook runs `caf off` only if sleep is currently disabled; otherwise it does
nothing. It uses the full path, so it does not depend on `PATH`. It never
fails and never blocks Claude from stopping.

To test the command by hand:

```sh
caf on </dev/null
echo '{}' | bash -c '"$HOME/.local/bin/caf" status 2>/dev/null | grep -q "sleep disabled" && "$HOME/.local/bin/caf" off >/dev/null 2>&1 || true'
caf status        # should print: caf: not active, sleep is normal.
```

After editing `settings.json`, open `/hooks` in Claude Code once (or restart
it) so the change is loaded. `/hooks` is also where you can review or disable
the hook later.

### Check that the settings file is valid

```sh
jq -e '.permissions.allow, .hooks.Stop' ~/.claude/settings.json
```

If `settings.json` is invalid JSON, Claude Code ignores **all** of its settings.

---

## Usage

1. Give Claude a long task and leave it running. It runs `caf on` itself.
   You can also run `caf on` yourself before starting.
2. When Claude finishes, it runs `caf off`, and the Stop hook does the same as
   a backup. The Mac can sleep again.
3. In the morning, `caf status` should print `not active`.

## Limitations

- **The Stop hook fires at the end of every turn.** If Claude asks you a
  question partway through a task, `caf` turns off until Claude continues and
  runs `caf on` again. If Claude stops overnight to wait for your answer, the
  Mac can go to sleep.
- **If the session dies** (crash, killed terminal, power loss) before the Stop
  hook runs, sleep stays disabled. Run `caf off`.
- **Reboot (macOS):** `disablesleep` can stay on after a restart. Run `caf off`.
- A laptop that cannot sleep in a closed bag can get hot and drain its battery.

## Undo everything

```sh
caf off
sudo rm /etc/sudoers.d/caf
```

Then remove the three `Bash(caf ...)` rules and the `caf` Stop hook from
`~/.claude/settings.json`, and the caf section from `~/.claude/CLAUDE.md`.
