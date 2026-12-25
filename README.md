# Homebrew tap for jAER

This repository is the Homebrew tap `sensorsini/jaer`. Homebrew reads [`Casks/jaer.rb`](Casks/jaer.rb) from `main`. jAER is a cask: it installs the notarized macOS DMG from the public [GitHub Release](https://github.com/SensorsINI/jaer/releases/latest).

jAER is not in the official Homebrew catalog. Users tap this repo first.

```bash
brew tap sensorsini/jaer
brew trust --cask sensorsini/jaer/jaer   # once per machine, Homebrew 6+
brew install --cask jaer
brew upgrade --cask jaer
```

Homebrew 6 and later refuse the short name until that cask is trusted. `brew install --cask sensorsini/jaer/jaer` trusts only this cask.

Maintainer notes, release steps, and the copy of the cask live in the jAER repo: [packaging/homebrew/README.md](https://github.com/SensorsINI/jaer/blob/master/packaging/homebrew/README.md). Project home: [jaerproject.org](https://jaerproject.org/). Install guide: [jaerproject.org/install](https://jaerproject.org/install/).
