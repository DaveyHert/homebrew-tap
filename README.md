# Homebrew tap for Dishylink

```sh
brew install --cask daveyhert/tap/dishylink
```

Homebrew asks you once to trust the cask, as it does for any tap outside its own.

Updates come through `brew upgrade`. The cask installs the DMG from
[Dishylink's releases](https://github.com/DaveyHert/Dishylink/releases) and follows each new
release within about six hours.

To remove the app and its recordings and settings:

```sh
brew uninstall --zap --cask dishylink
```
