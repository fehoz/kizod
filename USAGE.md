# Using kizod

This usage guide shows how to run kizod on network identifiers, from a one-off spf audit check to a step in a CI job.

```sh
python -m kizod input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
