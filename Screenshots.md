# SuperTerm 5.2.2 — screenshots and artwork

> **One live terminal workspace. Every SSH-capable screen.**

![SuperTerm connects from an ordinary interactive SSH client](ssh-anywhere.png)

## Standard SSH access — 5.2.2

Any device with a normal interactive SSH client can open the SuperTerm UI. No
SuperTerm package, plugin or custom network client is installed on that viewing
device:

```sh
ssh -p 8022 user@server
```

The dedicated OpenSSH instance supplies encryption, Unix-account
authentication and the outer PTY, then attaches the viewer to the same live
session engine used locally. Its configuration and host identity are isolated
under `/etc/superterm/sshd`; it coexists with the host's ordinary SSH service.
See [[SSH]] for the exact setup and security boundary.

The contextual Spanish help in 5.2.2 exposes both sides directly: `ssh` for a
standard client and `servidor-ssh` for administration. Its quick examples
include the portable client command:

![The 5.2.2 help index with standard SSH access](cli-help.png)

## One live desktop, several viewers

Two clients attached to the same session: everything typed in client A (left)
appears live in client B (right), including the line injected from a third
shell with the control CLI. A local client and a standard SSH client share this
same session model; OpenSSH provides the encrypted transport for the latter.

![Two clients attached to one session](multiuser.png)

## The desktop — 5.2.2 capture set

**A picture behind the windows.** Nine ship; your own drop into
`~/.superterm/backgrounds/` and appear in the menu without rebuilding.

![Alien hacker on the desktop](desktop-goody.png)

![Westminster and the Eye](desktop-london.png)

**Choosing one.** `Options > Desktop background` lists every picture found on
disk, and the desktop follows the choice as you make it:

![Choosing a desktop picture](backgrounds.gif)

![The desktop background menu](backgrounds-menu.png)

**The desktop's colour.** `Options > Desktop colour...`: the sixteen text-mode
colours as swatches, clickable or reachable with the arrows. Black is the
default, and the colour fills the desktop and a picture's empty cells alike.

![The desktop colour picker](desktop-colour.png)

![Choosing the desktop colour](desktop-colour.gif)

**The three palettes**, and what a picture looks like in each. A picture keeps
its own colours in all of them -- monochrome included:

![Switching the colour palette](palette.gif)

![A picture under the monochrome palette](palette-mono.png)

**Shadows.** A menu or a dialog darkens what is behind it, picture included,
instead of falling back to the character grid:

![A menu over the desktop picture](menu-shadow.png)

**The Options menu**, with everything above in it:

![The Options menu](options.png)

**Scrollback.** Every window carries a scrollbar in its right frame column --
it costs the pane no column -- and the wheel and `Alt-PgUp`/`PgDn` reach the
history:

![Scrolling back through a pane's history](scrollback.png)


## The control CLI — one capture per feature

**Window management from the command line.** This workspace was built
entirely from another shell — panes opened with `new`, renamed with `rename`,
re-tiled with `organize grid`, commands typed with `send` — while the attached
client watched it happen live:

![A workspace driven from the CLI](cli-windows.png)

**Session and pane listing.** Live command, terminal size, scrollback lines
and focus flags per pane; an English command produces Spanish output when
the UI language is Spanish, and `listar` works everywhere:

![Session and pane listing](cli-list.png)

**Send and capture.** Typing into a pane and dumping its screen — or its
entire scrollback — from another shell, pipe-clean UTF-8:

![Send and capture round-trip](cli-send-capture.png)

All captures use the classic Turbo Pascal palette. Every visible pane is a real
PTY-backed terminal; the frames, menus and dialogs are drawn by the vendored
Free Vision UI.

## Four-pane workspace

A workspace split into four independent panes: a process list, disk usage, a
coloured application log and a git history. Each pane keeps its own process,
terminal state, focus and resize behaviour, and the colours in the log and in
the git output reach the terminal exactly as the program wrote them.

![Four-pane superterm workspace](four-pane.png)

## Window classes

A window class captures how a terminal connects: a structured SSH target
(host, user, port, key) or a free command, plus an optional command to run once
connected. Classes are edited in the app and stored in `~/.superterm/superterm.ini`.

![The window class manager listing SSH and local classes](classes.png)

## Profiles

A profile is a named collection of windows and panes — a repeatable workspace.
Activate one, save the current layout as a new profile, or mark one as the
default that opens on startup.

![The profile manager with a default profile marked](profiles.png)

## Named detachable sessions

Detach a running workspace (`Ctrl-Q d`) and it keeps its shells and SSH
connections alive in the background under a name. `superterm --attach` (or
`Ctrl-Q s`) shows the picker to reattach, delete, or start a new session.

![The session picker listing two live detached sessions](sessions.png)

## Session menu

The Sessions menu gathers detach, attach/manage, new-session creation, and the
quick wizard. Accelerators and shortcuts are shown on the right of each entry.

![The Sessions menu open](session-menu.png)

## Quick session wizard

The wizard launches one to four panes without editing a file. It asks for the
number of panes, then a connection command for each and an optional command to
run once connected. Use it for temporary workspaces; use a class or profile when
the layout must be reproducible.

![The session wizard asking for a connection command](wizard.png)

## Clipboard history

The `Clipboard` / `Portapapeles` menu keeps the ten most recent items in
memory. `Ctrl-Q [` enters copy mode in the focused pane, `Ctrl-Q ]` pastes the
newest item straight away, and `Ctrl-Q h` opens the history so one can be
chosen. Host-terminal pastes arrive atomically through bracketed-paste mode.

![The Clipboard menu](clipboard-menu.png)

Each row in the history says where the item came from, so a pane copy and a
paste from the host terminal can be told apart. A pane's own copy reaches the
host clipboard with OSC 52, which is what makes it work when the pane is an
SSH connection; a pane asking to *read* the clipboard is not answered.

![Choosing an item to paste from the clipboard history](clipboard-history.png)

## Focus changes the border, not the terminal

An unfocused pane is no longer darkened into greyscale. Both panes below ran
the same output and keep the application's exact foreground, background and
attributes; only the window border, the title and the cursor say which one has
the focus. Because the interior does not change, moving the focus puts nothing
into the terminal delta -- which is what a slow link notices.

![Two panes keeping their colours, focused and not](focus-colour.png)

## Minimize or restore every window

`Minimize all windows` and `Restore all windows` act on the whole workspace at
once. The per-window entries remain in `Panes` / `Paneles`.

![Minimize all and restore all in the Windows menu](windows-menu.png)

## Refreshing these images

The screenshots are generated deterministically from the real TUI output, so
they can be regenerated whenever the interface changes. Keep them free of
passwords, private keys, tokens, host secrets, and personal command history
before publishing.
