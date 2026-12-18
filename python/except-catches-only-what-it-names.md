# `except` only catches the error type it names

In my CLI wrapper for Claude, the API call is wrapped in `try / except anthropic.APIError`. I assumed that meant "anything going wrong in here is handled." It doesn't. `except` catches the type you name and its subclasses, nothing else.

I proved it by breaking my logging function on purpose. Writing to a log file can fail with `OSError` (disk, permissions, a bad path). That's a problem on my own machine, not at Anthropic, so `except anthropic.APIError` lets it fly straight past and crash the program.

```python
try:
    with open(self.log_path, "a") as f:
        f.write(line)
except OSError as e:
    print(f"[Warning: could not write to session log — {e}]")
```

The way I hold it now: name the error for the place that can fail. Network call, `APIError`. File on my Mac, `OSError`.

*2026-12-17 · from [claude_shell.py, log_turn()](https://github.com/dmn-Collins-glitch/sankofa-tools/blob/main/claude_shell/claude_shell.py#L138)*
