# An API error and a `stop_reason` are different kinds of "it didn't work"

An API error means the request failed: bad key, rate limit, network. The SDK raises an exception and there's no response to read. `stop_reason` is on a response that succeeded. It tells you why the model stopped writing.

The one that caught me is `"max_tokens"`. The call works, no exception is raised, and the text is simply cut off mid-thought. A `try / except` never sees it. You have to check for it yourself:

```python
if response.stop_reason == "max_tokens":
    self.history.pop()
    return None, [], "Response cut off: hit max_tokens before finishing."
```

`"end_turn"` is the normal finish. Anything else is worth a look before trusting the text.

*2026-12-15 · from [claude_shell.py, ask_with_search()](https://github.com/dmn-Collins-glitch/sankofa-tools/blob/main/claude_shell/claude_shell.py#L76)*
