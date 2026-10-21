<!-- owner: Automata | zone: technical | purpose: xqbit repo layout and the qbittorrent-cleanup tool -->

# XQBit — Architecture

## Layout

Go module with vendored dependencies.

- `cmd/qbittorrent-cleanup/` — the one tool today, with `main.go` and
  `main_test.go`. It removes `missingFiles` torrents and resumes recoverable
  errored torrents by talking to the qBittorrent WebUI API
- `skaffold.yaml` — container image build
- `flake.nix` — devenv shell
- `.github/workflows/` — cleanup, commands, integration, nix, release,
  skaffold, triage, update automations
- `vendor/` — vendored Go dependencies such as fsnotify
