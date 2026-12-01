# ClickHouse Homebrew Tap

Official Homebrew tap for [`clickhousectl`](https://github.com/ClickHouse/clickhousectl) (`chctl`) — the CLI for ClickHouse and Postgres, local and in ClickHouse Cloud.

> Looking for the ClickHouse database server/client binary? It is available in official Homebrew via `brew install --cask clickhouse`.

## Installation

```bash
brew install clickhouse/tap/clickhousectl
```

Using the fully qualified `clickhouse/tap/clickhousectl` name satisfies Homebrew 6.0+ tap trust automatically.

Both `clickhousectl` and the shorter `chctl` symlink alias are installed on your `PATH`.

### Supported Platforms

- **macOS**: Apple Silicon (`arm64`) and Intel (`x86_64`)
- **Linux**: ARM64 (`aarch64`) and x86_64 (`x86_64`)

## Upgrade & Uninstall

```bash
brew upgrade clickhouse/tap/clickhousectl
brew uninstall clickhouse/tap/clickhousectl
```

## Brewfile

```ruby
tap "clickhouse/tap", trusted: true
cask "clickhousectl"
```

## How Releases Work

`Casks/clickhousectl.rb` is auto-generated on each release from [`ClickHouse/clickhousectl`](https://github.com/ClickHouse/clickhousectl) using [`homebrew/clickhousectl.rb.tmpl`](https://github.com/ClickHouse/clickhousectl/blob/main/homebrew/clickhousectl.rb.tmpl) and [`scripts/update-homebrew-cask.py`](https://github.com/ClickHouse/clickhousectl/blob/main/scripts/update-homebrew-cask.py).

Archives are downloaded from `builds.clickhouse.com` and verified against the release `SHA256SUMS`.

Do not edit `Casks/clickhousectl.rb` directly — update the template in `ClickHouse/clickhousectl` instead.

## Documentation & Issues

- Documentation & usage: [ClickHouse/clickhousectl](https://github.com/ClickHouse/clickhousectl)
- Bug reports & feature requests: [ClickHouse/clickhousectl/issues](https://github.com/ClickHouse/clickhousectl/issues)
