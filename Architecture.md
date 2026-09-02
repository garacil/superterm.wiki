# Architecture

## Runtime Model

A FreeVision client renders the workspace, while the default `server=always`
mode gives the live runtime to a per-user session daemon from launch:

```text
FreeVision client(s)
  windows + input
        | versioned AF_UNIX protocol
session daemon
  panes -> PTY process + terminal parser + scrollback
  clients -> bounded non-blocking output queues
```

Every pane has a process-backed PTY and a `TScreen` instance in the daemon. It
polls PTYs, feeds output into the terminal parser, and broadcasts state; each UI
renders that shared state and sends keyboard or mouse input back to the focused
PTY. Detach therefore only disconnects one viewer and never closes the shells
or remote SSH connections. The optional `server=detach` compatibility mode
starts locally and performs this ownership hand-off on its first detach.

## Main Units

| Unit | Responsibility |
| --- | --- |
| `src/superterm.lpr` | Program entry point and CLI (`--attach`, `--list-sessions`) |
| `src/st_fvui.pas` | FreeVision application, menus, panes, focus, and polling |
| `src/st_dialogs.pas` | Class/profile managers, session picker, pane list |
| `src/st_layout.pas` | Binary V/H split tree and pane rectangles |
| `src/st_pty.pas` | POSIX PTYs, fork/exec, I/O, resize, and process cleanup |
| `src/st_screen.pas` | VT100/ANSI parser and virtual screen for each pane |
| `src/st_server.pas` | Detached session daemon, protocol, and enumeration |
| `src/st_ssh_entry.pas` | Restricted OpenSSH `ForceCommand` entry into a user session |
| `src/st_ssh_server.pas` | Dedicated `sshd` configuration, validation, service, and key administration |
| `src/st_session.pas` | Session serialization and restore |
| `src/st_wclass.pas` | Window classes (`[class.*]`, legacy `[t-*]` reader) |
| `src/st_profiles.pas` | Profiles (`[profile.*]`, legacy template flattening) |
| `src/st_config.pas` | User settings, prefix key, palette, and paths |
| `src/st_templates.pas` | Legacy INI and SQLite template loading |
| `src/st_kbd.pas` | Custom keyboard driver (ESC timeout, CSI/SS3, mouse) |
| `src/st_mouse.pas` | PTY/xterm and GNU/Linux virtual-console mouse selection |
| `src/st_video.pas` | Wide renderer, nonblocking client output reactor, cursor restore |
| `src/st_keys.pas` | FreeVision key codes to terminal escape sequences |
| `src/st_cli.pas` | Bilingual control-command parser and daemon client |
| `src/st_cli_help.pas` | Structured contextual CLI help and examples |
| `src/st_clipboard.pas` | Ten-item client clipboard history and OSC 52 helpers |
| `src/st_artbg.pas` | Desktop background artwork loading and layout |
| `src/st_poll.pas` | Bounded `fpPoll` wait-set helper |
| `src/st_cpu.pas` | Available-CPU detection for the daemon worker cap |
| `src/st_debug.pas` | Optional runtime logging |

## Platform Layer

superterm builds and runs natively on GNU/Linux and macOS (Apple Silicon and
Intel) from the same source tree. Both are POSIX systems, so the UI, VT engine,
layout, session protocol, and detach/attach server are shared. Small platform
adapters are isolated to PTY/process discovery, secure configuration-file
handling, debug thread identity, and dedicated-`sshd` service management:

- **GNU/Linux** allocates the PTY with `posix_openpt`/`grantpt`/`unlockpt`/`ptsname`
  and reads process titles and cwd from `/proc`.
- **macOS** allocates it with BSD `openpty` + `login_tty` and reads process titles
  and cwd with `libproc`/`sysctl`. Free Pascal auto-defines `DARWIN` on a macOS
  host, so no special build flag is required.

The `windows-support` branch adds a third native target: Windows 10 version
1809 or newer, driving pane processes through ConPTY and the Windows console
rather than WSL. It provides the local workspace; the fork-based detached
daemon, multi-client sharing and the dedicated OpenSSH listener remain POSIX
server features. A Windows machine can still attach to a GNU/Linux or macOS
host with its ordinary `ssh` client.

## FreeVision Overlay

`vendor/fv322/` contains the project-local FreeVision units. The build places
them before system FreeVision units so the application receives the local
wide-screen and tmux mouse fixes without modifying the installed FPC packages.

Generated compiler output is kept in `bin/` and `build/`; both directories are
ignored by Git.

## Process Flow

1. A window class or profile pane selects a local command or an SSH connection.
2. The session owner (`server=always` daemon by default) uses `st_pty.pas` to
   create a PTY, start the child process, and apply its terminal size.
3. The owner reads PTY output and parses it into the pane's virtual screen. The
   rich renderer preserves UTF-8 text, wide and combining characters, the
   256-color palette, and per-cell truecolor content inside panes; FreeVision
   chrome continues to use the selected application palette.
4. FreeVision clients render the shared screen; `st_kbd.pas` decodes keyboard
   and mouse input, and the daemon serializes commands and routes text to the
   focused PTY.
5. Resize events update the layout, virtual screen, and child PTY dimensions.
6. The session, profile, and class layers persist the selected layout, titles,
   and definitions.

## Layout Identity

Layouts are recursive trees. A leaf represents a pane, while `V` and `H` nodes
represent vertical and horizontal splits with a ratio. The current runtime
supports up to 16 panes and keeps layout leaves aligned with PTY-backed pane
state.

## Client/Server Sessions (3.0)

Since 3.0 the session server is not an afterthought of detaching: the
launcher builds the workspace, forks the server, hands it the PTYs and
attaches to it as the first client. The server owns the PTY masters, the
VT parsers and the scrollback; clients own only windows and input.

- Control requests (`list`, `send`, `capture`, window operations) travel
  over ephemeral socket connections that answer and close without taking
  an interactive slot, so the CLI works while clients are attached.
- Up to 8 clients share one session. Output and pane exits are broadcast;
  layout, title, focus, new-pane and kill-pane changes are re-broadcast
  as server events. There is one daemon-authoritative desktop and one real PTY
  geometry for everyone: attaching never changes it, and a smaller viewer
  clips the shared outer edge. A deliberate host resize changes the canonical
  desktop; maximize/fullscreen commits use the smallest safe connected host.
- Writes to clients are buffered and never block the server: output is
  paused by flow control while a client catches up, and a client that
  makes no progress for a grace period is dropped.
- Modern attaches carry an exact protocol version and bounded frame lengths;
  mismatched, malformed, or oversized peers are rejected without blocking the
  daemon. A payload-less v1 client remains supported in exclusive mode because
  it has no multi-client event vocabulary.

## Standard SSH Entry (4.2.1)

The optional TCP path does not expose the binary session protocol. A dedicated
instance of the operating system's OpenSSH server owns the network listener,
encryption, authentication and outer PTY. Its restricted `ForceCommand` starts
`superterm --ssh-entry` as the authenticated Unix account, which resolves that
account's target session and attaches through the same private `0600` Unix
socket as a local client.

Persistent SSH state is isolated under `/etc/superterm/sshd`; the ordinary
host SSH configuration and service remain untouched and may run alongside it.
Closing the SSH channel drops only that client, while the session daemon and
its PTYs remain alive. See [[SSH]] for the data flow, service boundary and
supported authentication paths.

## Client Presentation (5.2.2)

The interactive client is event-driven. It waits on keyboard input, the session
socket or local PTYs, and physical-output completion, instead of paying
FreeVision's fixed 10 ms idle sleep; the short timeout survives only as a
ceiling for cursor, layout, title and terminal-size timers.

Runtime terminal output belongs to a dedicated reactor which opens `/dev/tty`
independently in nonblocking mode and drains an 8 MiB bounded queue. Complete
ANSI transactions stay indivisible and superseded framebuffer states coalesce
into the latest one, so pane input, mouse handling, menus and detach remain
responsive while the host terminal is not reading. Shutdown waits at most
500 ms for that queue and never turns backpressure into an unbounded hang.

Because POSIX `fork` preserves only the calling thread, the fork which creates
a detached daemon quiesces this reactor first and restarts it only in the
parent; no child inherits a `TThread` whose POSIX thread no longer exists.
Optional zoom transitions keep a narrow ordered-frame lane so their show/hide
sequence stays exact while ordinary frames still coalesce.

This shape was selected rather than assumed. Four branches implemented client
responsiveness differently — a threaded client, a daemon-first thin client with
per-client mirrors and an isolated compositor, this event-driven single-reactor
line, and the integration branch — and were compared on identical frozen
behaviour contracts and one interleaved performance harness. The measured
winner is the architecture documented above and the single base for later work.

## Session Boundary

Activating a profile explicitly replaces the current session runtime. Detaching
(`Ctrl-Q d`) merely commits the current shared state and disconnects that
viewer; the daemon and its children stay alive. Attaching (`--attach`, the
startup picker, or `Ctrl-Q s`) reconnects to exactly that live desktop. In the
optional `server=detach` compatibility mode, only the first detach promotes the
local PTYs into a daemon. Window geometry (moved, zoomed, minimized) remains
canonical across every detach/attach.
