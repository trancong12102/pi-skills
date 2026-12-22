---
name: tmux
description: Run interactive programs (REPLs, gdb, lldb) and long background jobs in tmux, where the user can watch. Use when a program needs a terminal or must outlive one command.
---

# tmux

Run them on a private socket, never on the user's own tmux server:

```bash
PI_TMUX_SOCKET_DIR="${PI_TMUX_SOCKET_DIR:-${TMPDIR:-/tmp}/pi-tmux-sockets}"; mkdir -p "$PI_TMUX_SOCKET_DIR"
SOCKET="$PI_TMUX_SOCKET_DIR/pi.sock"
tmux -S "$SOCKET" -f /dev/null new -d -s pi-python -n shell
```

- Every command passes `-S "$SOCKET"`: `kill-server` without it hits the user's tmux, and other tools find and clean sessions only in that directory.
- When you start a session, and again when you finish, print the filled-in `tmux -S <socket> attach -t <session>` for the user. Kill your sessions when you are done.
- Send text with `send-keys -l`, then a separate `Enter`. A Python REPL needs `PYTHON_BASIC_REPL=1`, or sent keys are garbled.
- To wait for output: `TMUX="$SOCKET,," ./scripts/wait-for-text.sh -t pi-python:0.0 -p '^>>>'`. The script has no socket option, so `TMUX` points it at yours.
