# claude-dangerous-wrapper

A wrapper that starts [Claude Code](https://claude.com/claude-code) fully trusted: every permission check is skipped (`--dangerously-skip-permissions`), `IS_SANDBOX=1` is set, sandboxing of Bash commands is turned off, and the current folder is marked trusted in `~/.claude.json` so the folder-trust prompt never appears (needs `jq`). Every plugin in `~/plugins/` (a folder with `.claude-plugin/plugin.json`) is loaded with `--plugin-dir`. Any other arguments are passed through to `claude`.

**Only use this on machines you control.** Claude can then run any command and edit any file without asking.

## Install

```sh
git clone git@github.com:samhaaf/claude-dangerous-wrapper.git ~/code/claude-dangerous-wrapper
ln -s ~/code/claude-dangerous-wrapper/claude-dangerous-wrapper ~/.local/bin/c
```
