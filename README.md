# Rollvault Homebrew tap

[Rollvault](https://rollvault.site/) backs up your iPhone's photos and videos, in full original quality, to a folder on your own Mac. Free, no account, no cloud.

## Install

```sh
brew install --cask rollvault-app/tap/rollvault
```

Rollvault for Mac needs macOS 14 Sonoma or later, on Apple silicon or Intel. You also need Rollvault for iPhone from the App Store.

## Updates

Rollvault updates itself (it asks whether to check automatically, and **Check for Updates…** in its menu checks now), so `brew upgrade` leaves it alone. `brew upgrade --greedy` updates it through Homebrew instead.

## Uninstall

```sh
brew uninstall --cask rollvault
```

Your backup folder and photos stay. `brew uninstall --zap --cask rollvault` also removes Rollvault's settings. To remove its pairings from the Keychain, choose **Reset Rollvault…** in the app first.

## Help

See the [Mac guide](https://rollvault.site/docs/mac/) and [Support](https://rollvault.site/support).

The cask is generated from each release by the Rollvault release scripts; please don't edit it by hand.
