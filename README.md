# usmansaleem10/tap

Homebrew tap for [Worktree Stacks](https://github.com/usmansaleem10/worktree-stacks), a macOS menu bar app that runs a local dev stack per git worktree, side by side.

```bash
brew update
brew trust usmansaleem10/tap
brew install --cask usmansaleem10/tap/worktree-stacks
```

To update, refresh the tap first: Homebrew keeps a local copy of it and only refreshes it about once a day, so without `brew update` it can keep installing the previous version.

```bash
brew update
brew upgrade --cask worktree-stacks
```

Remove with `brew uninstall --cask worktree-stacks` (add `--zap` to also remove its settings and logs).
