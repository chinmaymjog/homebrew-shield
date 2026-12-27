# homebrew-tap

Homebrew tap for [sievehook](https://github.com/chinmaymjog/sievehook), a git
pre-commit hook that scans staged changes for secrets (gitleaks +
trufflehog) before they're committed.

The `Formula/sievehook.rb` file in this repo is generated and pushed
automatically by [goreleaser](https://goreleaser.com) whenever a new tag is
released from the [sievehook](https://github.com/chinmaymjog/sievehook)
repo. Don't hand-edit it — changes will be overwritten on the next release.

The formula was called `shield` before v0.4.0. To switch, follow the
[rename note](https://github.com/chinmaymjog/sievehook#readme).

## Install

Needs macOS or Linux (`amd64`/`arm64`), `git` and [Homebrew](https://brew.sh).

```sh
brew tap chinmaymjog/tap
brew trust chinmaymjog/tap
brew install chinmaymjog/tap/sievehook
sievehook install
```

`brew trust` is required once by newer Homebrew versions; skip it if yours says
it is an unknown command. `sievehook install` sets git's global `core.hooksPath`,
replacing any value you already had. The first commit afterwards downloads
gitleaks and trufflehog.

To check it works, follow
[Check that it works](https://github.com/chinmaymjog/sievehook#check-that-it-works).

## Upgrade

```sh
brew update
brew upgrade chinmaymjog/tap/sievehook
sievehook install
```

## Uninstall

Run `sievehook uninstall` first, while `sievehook` is still installed. If you skipped
it and every commit now fails, run
`git config --global --unset core.hooksPath && rm -rf ~/.sievehook`.

```sh
sievehook uninstall
brew uninstall chinmaymjog/tap/sievehook
brew untap chinmaymjog/tap
```

## More

[sievehook](https://github.com/chinmaymjog/sievehook) covers configuration,
false positives, [troubleshooting](https://github.com/chinmaymjog/sievehook#troubleshooting)
and what sievehook does not catch.

## What CI tests

[The end-to-end workflow](.github/workflows/e2e.yml) installs the formula on
disposable macOS and Ubuntu runners, blocks a real commit, upgrades and
uninstalls. The credential it commits is a random fake, so only gitleaks is
exercised, not trufflehog's live verification. It taps the checkout rather than
GitHub, and the upgrade step has no newer version to move to.
