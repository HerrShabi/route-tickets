# route-tickets

A small skill for Claude Code: each ticket says which model should do it and whether it needs a person. Strong-model tickets run in one batch, fast-model tickets in the next, and the build or release happens once at the end.

In my own use this reduced costs dramatically. Your savings will depend on your mix of tickets.

## Install

```sh
git clone https://github.com/HerrShabi/route-tickets ~/.claude/skills/route-tickets
```

## Use

Split your work into tickets (any tracker, including plain Markdown files), then run `/route-tickets`.

## License

MIT, see [LICENSE](LICENSE).
