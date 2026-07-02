> [!IMPORTANT]
> **Maddox Render has been discontinued (July 2026).** The Maddox API service is
> offline, so this CLI no longer functions for API-backed commands (offline ZPL
> linting still works). This repository is archived and preserved for reference;
> the final release is `cli-v0.4.0`. Thank you to everyone who tried it.

# homebrew-tap

The Homebrew tap for the official **Maddox API CLI** (`maddox`).

```sh
brew install maddox-llc/tap/maddox
maddox --version
```

## Contents

- `Formula/maddox.rb` — the formula. Its download URLs point at the release assets
  in the distribution repository,
  [`Maddox-LLC/Maddox-CLI`](https://github.com/Maddox-LLC/Maddox-CLI/releases).

The formula is generated rather than edited by hand: on each release,
`scripts/bump-homebrew-formula.sh` (in the source monorepo) rewrites the `version`
and each `sha256` from the release's `SHA256SUMS` and pushes the result here. The
canonical template lives at `packaging/Formula/maddox.rb` in the source repository.

## Installing without Homebrew

```sh
curl -fsSL https://get.maddoxapi.dev | sh
```
