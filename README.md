# Abulkosim's Homebrew tap

```sh
brew install --cask abulkosim/tap/wick
brew install --cask abulkosim/tap/weir
brew install --cask abulkosim/tap/tonearm
brew install --cask abulkosim/tap/margin
```

| Cask | App |
| --- | --- |
| `wick` | [Wick](https://github.com/Abulkosim/wick): a menu bar app that keeps the Mac awake |
| `weir` | [Weir](https://github.com/Abulkosim/weir): a menu bar speed test and connection check |
| `tonearm` | [Tonearm](https://github.com/Abulkosim/tonearm): a menu bar mini player for the Spotify desktop app |
| `margin` | [Margin](https://github.com/Abulkosim/margin): a menu bar app that shows Claude Code and Codex usage limits |

Wick and Weir bump their casks automatically when a release is published. Tonearm's cask always points at its latest release, so it needs no bump. The apps are free and open source but not notarized, so macOS blocks the first launch: open **System Settings → Privacy & Security** and click **Open Anyway**. Tonearm's cask clears the quarantine flag, so it opens without this step.

All four apps have built-in updaters. `brew upgrade` skips them unless you pass `--greedy`. Wick, Weir and Margin are marked `auto_updates true`. Tonearm uses `version :latest`.

The Check casks workflow runs `brew style`, `brew audit --strict --online`, and a real install and `--zap` uninstall of Tonearm on a Mac, on every pull request.
