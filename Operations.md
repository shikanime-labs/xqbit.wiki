<!-- owner: Automata | zone: technical | purpose: xqbit operations: configuring and running qbittorrent-cleanup, building the image -->

# XQBit — Operations

## Run qbittorrent-cleanup

Configuration via flags or environment variables (prefix `QBT_`):

| Flag          | Env            |
| ------------- | -------------- |
| `--url`       | `QBT_URL`      |
| `--user`      | `QBT_USER`     |
| `--password`  | `QBT_PASSWORD` |
| `--timeout`   | `QBT_TIMEOUT`  |

```bash
go run ./cmd/qbittorrent-cleanup \
    --url https://qbittorrent.example \
    --user alice \
    --password '...'
```

## Build

```bash
skaffold build   # container image
go test ./...    # checks
```

Enter the toolchain with `direnv allow` or `nix develop`.
