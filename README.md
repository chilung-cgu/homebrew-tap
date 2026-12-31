# homebrew-tap

Homebrew Cask tap for [AgyAcct (`agy-acct`)](https://github.com/chilung-cgu/agy-acct) — multi-account switcher CLI, quota monitor, offline usage stats, and native macOS menu bar app for Antigravity.

## Install (macOS — App + CLI)

```sh
brew install --cask chilung-cgu/tap/agy-acct
```

Installs both `/Applications/AgyAcct.app` and the `agy-acct` CLI on your `PATH`.

### First-Launch Note (macOS Gatekeeper)

`AgyAcct.app` is ad-hoc signed without paid Apple Developer notarization. Either install with `--no-quarantine`:

```sh
brew install --cask --no-quarantine chilung-cgu/tap/agy-acct
```

or clear quarantine once after installation:

```sh
xattr -dr com.apple.quarantine /Applications/AgyAcct.app
open /Applications/AgyAcct.app
```
