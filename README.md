# homebrew-tap

Homebrew tap for [SolidPing](https://solidping.io), self-hostable uptime monitoring.

```bash
brew install solidping/tap/solidping          # the server
solidping serve

brew install solidping/tap/solidping-client   # only the CLI, `sp`
sp --help
```

The formulae install the release binaries from
[solidping/solidping](https://github.com/solidping/solidping/releases) (macOS and Linux,
arm64 and amd64). A daily workflow bumps both to the latest release. Renovate's homebrew
manager is disabled: it only handles a single top-level `url` and breaks these
per-platform formulae.
