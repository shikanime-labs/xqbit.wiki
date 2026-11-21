<!-- owner: Automata | zone: technical | purpose: xqbit repo layout and the qbittorrent-cleanup tool -->

# XQBit — Architecture

Go module with vendored dependencies shipping one CLI.

- `cmd/qbittorrent-cleanup/` — the one tool today (`main.go`, `main_test.go`).
  It runs two jobs against the qBittorrent WebUI API: delete torrents whose
  files are missing and resume recoverable errored torrents. Canonical detail:
  [`docs/qbittorrent-cleanup.md`](https://github.com/shikanime-labs/xqbit/blob/main/docs/qbittorrent-cleanup.md)
- `skaffold.yaml` — ko build of the container image (`linux/amd64`, `linux/arm64`)
- `flake.nix` — devenv shell
- `.github/workflows/` — integration, nix, release, skaffold
- `vendor/` — vendored Go dependencies (cobra, viper, fsnotify, ...)
