<!-- owner: Automata | zone: technical | purpose: xqbit operations: running qbittorrent-cleanup and building the image -->

# XQBit — Operations

The canonical doc is
[`docs/qbittorrent-cleanup.md`](https://github.com/shikanime-labs/xqbit/blob/main/docs/qbittorrent-cleanup.md)
— jobs, the full flag/env table, the WebUI endpoints, and exit behaviour.

## Quick start

```bash
go run ./cmd/qbittorrent-cleanup \
    --url https://qbittorrent.example \
    --user alice \
    --password '...'
```

Flags also read from the environment with the `QBT_` prefix (`QBT_URL`,
`QBT_USER`, `QBT_PASSWORD`, `QBT_TIMEOUT`, `QBT_JOB`). `--job` is repeatable
and scopes a run to the named jobs; `QBT_JOB` takes whitespace-separated
names (commas are not split).

## Build

```bash
skaffold build   # container image
go test ./...    # checks
```

Enter the toolchain with `direnv allow` or `nix develop`.
