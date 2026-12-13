# caf

A small command-line tool that keeps your laptop awake for a given number of
hours — **even with the lid closed**. Works in any directory once installed.

Plain `caffeinate` (macOS) does not prevent sleep when the lid is closed on
battery power. `caf` does.

## Usage

```sh
caf 3        # prevent sleep for 3 hours, even with the lid closed
caf 1.5      # decimals work too (90 minutes)
caf on       # prevent sleep indefinitely, until 'caf off' or 'caf <h>'
caf status   # show whether caf is active and until when
caf off      # cancel immediately and restore normal sleep
```

Running `caf <h>` again while it is active replaces the previous timer.
`caf <h>` also replaces an indefinite `caf on` with a timer, and `caf on`
replaces a running timer with indefinite mode.

Example:

```
$ caf 2
caf: sleep disabled for 2 h (until 19:30 (Dec 12)), even with the lid closed.
     Cancel: caf off   |   Status: caf status
```

## Installation

### macOS

Requirements: macOS with `sudo` rights (the tool uses `pmset`, which needs root).

```sh
mkdir -p ~/.local/bin
cp caf ~/.local/bin/caf
chmod +x ~/.local/bin/caf
```

Make sure `~/.local/bin` is on your `PATH`. If `caf status` says
`command not found`, add this line to `~/.zshrc` (default shell) or
`~/.bash_profile` (bash) and open a new terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Alternatively install system-wide: `sudo cp caf /usr/local/bin/caf`.

`caf <h>` and `caf off` ask for your password via `sudo`; `caf status` does not.

### Linux

Requirements: a distribution using **systemd** (Ubuntu, Fedora, Debian, Arch,
etc.). No root needed — `systemd-inhibit` normally works for a logged-in
desktop user. If it is refused, your polkit policy does not allow inhibiting
the lid switch.

```sh
mkdir -p ~/.local/bin
cp caf ~/.local/bin/caf
chmod +x ~/.local/bin/caf
```

Most distributions already have `~/.local/bin` on `PATH`. If not, add this to
`~/.bashrc` (or `~/.zshrc`) and open a new terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Verify with `caf status`.

## How it works

| | macOS | Linux |
|---|---|---|
| Mechanism | `pmset -a disablesleep 1` | `systemd-inhibit --what=sleep:idle:handle-lid-switch` |
| Timer | root background process runs `pmset -a disablesleep 0` after *h* hours | inhibitor process exits after *h* hours |
| `caf on` | `disablesleep` stays on, no timer process | inhibitor runs `sleep infinity` |
| Needs sudo | yes | no |

The end time (or `indefinitely`) is stored in `/tmp/caf.until` for `caf status`.

## Caveats

- **macOS, reboot:** if the machine restarts before the timer ends, the
  background process is gone but `disablesleep` may stay on. The same applies
  to `caf on`, which by design stays on until you run `caf off`. (On Linux the inhibitor simply disappears on reboot.)
- A laptop that cannot sleep in a closed bag can **get hot** and drain the
  battery. Use with care.
- The display may still turn off; that is expected — only system sleep is
  blocked.

## Uninstall

```sh
caf off
rm ~/.local/bin/caf
```
