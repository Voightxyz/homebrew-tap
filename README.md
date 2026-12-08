# Voight Homebrew tap

[Homebrew](https://brew.sh) formulae for [Voight](https://voight.xyz), on macOS and Linux.

```bash
brew install voightxyz/tap/voight
```

Then:

```bash
voight run
```

Update with `brew upgrade voight`. A copy installed with Homebrew points `voight update` to that command, so brew always knows which version you have.

## voight

Opens the coding agent you already use (Aider, Claude Code, Codex, Crush, Goose, Oh My Pi, OpenCode, Pi), connected to Voight, with one command. Source, releases and documentation: [Voightxyz/cli](https://github.com/Voightxyz/cli).

The formula installs the same signed release archives as `curl -fsSL https://voight.xyz/install | sh`.

## How the formula stays current

[`update.yml`](.github/workflows/update.yml) runs every hour. When Voightxyz/cli has a newer release, it:

1. downloads the macOS and Linux archives and checks them against the release's `SHA256SUMS`;
2. checks each archive's build provenance (`gh attestation verify`), which must come from that repository's release workflow;
3. regenerates [`Formula/voight.rb`](Formula/voight.rb) with [`scripts/formula.sh`](scripts/formula.sh) and pushes it;
4. installs it with brew on macOS and Linux, runs it, and audits it.

The formula is generated, so do not edit it by hand: change `scripts/formula.sh`.

## License

Apache-2.0
