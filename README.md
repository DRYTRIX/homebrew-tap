# PatternSoft Homebrew tap

[Homebrew](https://brew.sh) tap for [PatternSoft](https://github.com/DRYTRIX/PatternSoft), a free,
open-source app for drafting sewing patterns from your own measurements.

## Install

```sh
brew install --cask drytrix/tap/patternsoft
```

Update it with `brew upgrade --cask patternsoft`. Works on Apple silicon and Intel Macs, macOS 10.13
or newer.

## Opening it the first time

PatternSoft isn't notarized by Apple yet, so macOS blocks it the first time:

1. Open PatternSoft once and close the warning.
2. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Or remove the quarantine flag in Terminal:

```sh
xattr -dr com.apple.quarantine /Applications/PatternSoft.app
```

## Updates

The Update workflow checks for a new PatternSoft release once a day and updates the cask by itself,
with the hashes taken from the release's checksum file.

## Problems

Report problems with the app at
[DRYTRIX/PatternSoft](https://github.com/DRYTRIX/PatternSoft/issues), and problems with installing
it through Homebrew here.
