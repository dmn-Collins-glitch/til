# When an API call fails, `pop()` removes my question, not the error

My chat wrapper keeps the conversation in a list. I append my message first, then call the API. If the call fails, the handler does `self.history.pop()`. I first read that as "throw away the error." It isn't. The error was never added to the list. What gets removed is the user message I just appended.

```python
self.history.append({"role": "user", "content": user_input})
try:
    response = self.client.messages.create(**kwargs)
except anthropic.APIError as e:
    self.history.pop()   # take my unanswered question back out
    return None, str(e)
```

Why it matters: the Messages API expects user and assistant turns to alternate. Leave an unanswered question in the history, and my next message makes two user turns in a row. Popping it puts the history back the way it was before I asked.

*2026-12-15 · from [claude_shell.py, ask()](https://github.com/dmn-Collins-glitch/sankofa-tools/blob/main/claude_shell/claude_shell.py#L48)*
