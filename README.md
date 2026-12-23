# Homebrew tap for Dishylink

```sh
brew tap daveyhert/tap
brew trust --cask daveyhert/tap/dishylink
brew install --cask dishylink
```

Homebrew asks you to trust a cask from any tap outside its own before it will install it.

Updates come through `brew upgrade`. The cask installs the DMG from
[Dishylink's releases](https://github.com/DaveyHert/Dishylink/releases) and follows each new
release within about six hours.

To remove the app and its recordings and settings:

```sh
brew uninstall --zap --cask dishylink
```
