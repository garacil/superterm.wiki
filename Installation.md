# Installation

## Requirements

Build requirements:

- Free Pascal Compiler 3.2.2 or a compatible Free Pascal 3.x release.
- Free Pascal FV, FCL, and DB units.
- GNU make.
- GNU/Linux with `/proc` and POSIX PTY support.

Test requirements:

- Python 3.
- Python package `pyte`.

Remote terminal requirements:

- `openssh-client` for SSH connections.
- `sshpass` only when password authentication is explicitly configured.

## Configure and Build

The project includes a self-contained POSIX `configure` script. It is not

```sh
./configure
make release
```

The release binary is `bin/superterm`. A debug build is available with:

```sh
make debug
```

The debug binary is `bin/superterm-debug`.

Useful overrides:

```sh
./configure --with-fpc=/usr/local/bin/fpc
./configure --with-python=/usr/bin/python3
./configure --prefix="$HOME/.local" \
  --sysconfdir="$HOME/.config/superterm"
```

Inspect the selected paths with:

```sh
make info
```

The compatibility wrapper remains available:

```sh
./compile.sh
./compile.sh -B
```

## Run

```sh
./bin/superterm
```

Optional runtime diagnostics:

```sh
SUPERTERM_DEBUG=/tmp/superterm-debug.log ./bin/superterm
```

## Test

Build the release binary and run the complete PTY/UI regression suite:

```sh
make test
```

The tests launch isolated PTYs and do not attach to, restart, or modify a
user's tmux server.

## Install System-Wide

System installation normally requires root:

```sh
./configure --prefix=/usr/local --sysconfdir=/etc
make release
sudo make install
```

For a user-local installation:

```sh
./configure --prefix="$HOME/.local" \
  --sysconfdir="$HOME/.config/superterm"
make install
```

Ensure `$HOME/.local/bin` is in `PATH` after a user-local installation.
