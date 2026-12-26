# homebrew-shield

Homebrew tap for [shield](https://github.com/chinmaymjog/shield-go), a git
pre-commit hook that scans staged changes for secrets (gitleaks +
trufflehog) before they're committed.

The `Formula/shield.rb` file in this repo is generated and pushed
automatically by [goreleaser](https://goreleaser.com) whenever a new tag is
released from the [shield-go](https://github.com/chinmaymjog/shield-go)
repo. Don't hand-edit it — changes will be overwritten on the next release.

## Install

Needs macOS or Linux (`amd64`/`arm64`), `git` and [Homebrew](https://brew.sh).

```sh
brew tap chinmaymjog/homebrew-shield
brew trust chinmaymjog/homebrew-shield
brew install chinmaymjog/homebrew-shield/shield
shield install
```

`brew trust` is required once by newer Homebrew versions; skip it if yours says
it is an unknown command. `shield install` sets git's global `core.hooksPath`,
replacing any value you already had. The first commit afterwards downloads
gitleaks and trufflehog.

To check it works, follow
[Check that it works](https://github.com/chinmaymjog/shield-go#check-that-it-works).

## Upgrade

Use the full name: plain `shield` also names an unrelated cask.

```sh
brew update
brew upgrade chinmaymjog/homebrew-shield/shield
shield install
```

## Uninstall

Run `shield uninstall` first, while `shield` is still installed. If you skipped
it and every commit now fails, run
`git config --global --unset core.hooksPath && rm -rf ~/.sourceguard-shield`.

```sh
shield uninstall
brew uninstall chinmaymjog/homebrew-shield/shield
brew untap chinmaymjog/homebrew-shield
```

## More

[shield-go](https://github.com/chinmaymjog/shield-go) covers configuration,
false positives, [troubleshooting](https://github.com/chinmaymjog/shield-go#troubleshooting)
and what shield does not catch.

## What CI tests

[The end-to-end workflow](.github/workflows/e2e.yml) installs the formula on
disposable macOS and Ubuntu runners, blocks a real commit, upgrades and
uninstalls. The credential it commits is a random fake, so only gitleaks is
exercised, not trufflehog's live verification. It taps the checkout rather than
GitHub, and the upgrade step has no newer version to move to.
