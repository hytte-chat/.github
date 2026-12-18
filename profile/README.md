<p align="center">
  <img src="https://raw.githubusercontent.com/hytte-chat/hytte/main/docs/assets/banner.png" alt="hytte — a warm little cabin for your team" width="100%">
</p>

<p align="center">
  <a href="https://hyttechat.com"><img alt="Website" src="https://img.shields.io/badge/web-hyttechat.com-a3be8c?style=flat-square&labelColor=2e3440"></a>
  <a href="https://docs.hyttechat.com"><img alt="Docs" src="https://img.shields.io/badge/docs-docs.hyttechat.com-88c0d0?style=flat-square&labelColor=2e3440"></a>
  <a href="https://github.com/hytte-chat/hytte/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/hytte-chat/hytte?include_prereleases&style=flat-square&color=ebcb8b&labelColor=2e3440"></a>
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-a3be8c?style=flat-square&labelColor=2e3440">
</p>

**hytte** (Norwegian for *cabin*) is a self-hosted, end-to-end encrypted team chat ecosystem written in Go. No external database, no runtime dependencies, and no third-party accounts — every message, file, poll, and webhook payload is encrypted and signed on the client before it ever touches the server.

---

## The Ecosystem

| Repository | What it does | Install |
| --- | --- | --- |
| **[hytte](https://github.com/hytte-chat/hytte)** | The core server & web app in a single static Go binary. Embedded UI, pure-Go SQLite, built-in TLS/Let's Encrypt, Cloudflare tunnels, Web Push PWA, 2FA/passkeys, and an admin panel. | `go install hyttechat.com/hytte@latest` |
| **[hytte-tui](https://github.com/hytte-chat/hytte-tui)** | End-to-end encrypted terminal client built with Bubble Tea & Lip Gloss. Vim-style navigation, inline images/GIFs (Kitty, Sixel, iTerm2), encrypted local search, and OS keyring support. | `go install hyttechat.com/hytte-tui@latest` |
| **[hytte-bot](https://github.com/hytte-chat/hytte-bot)** | End-to-end encrypted CLI & webhook bridge. Post from CI/cron or bridge GitHub, GitLab, Forgejo/Gitea, Alertmanager, and Grafana webhooks into channels without the server seeing plaintext. | `go install hyttechat.com/hytte-bot@latest` |

---

## Spin it up in 10 seconds

```sh
go run hyttechat.com/hytte@latest --tunnel
```

Or use the install script (Linux, macOS, FreeBSD — verifies checksums and cosign signatures):

```sh
curl -fsSL https://hyttechat.com/install.sh | sh
hytte --tunnel
```

Or run with Docker:

```sh
docker run -d --name hytte -p 8000:8000 -v hytte-data:/data ghcr.io/hytte-chat/hytte:latest
```

---

## End-to-End Encrypted, Everywhere

- **Zero-knowledge by default:** Channels, private channels, DMs, files, and polls are encrypted and signed client-side using **X25519**, **Ed25519**, **AES-256-GCM**, and **Argon2id**.
- **Shared Go E2E SDK:** The web app, `hytte-tui`, and `hytte-bot` all speak the same cryptographic protocol, with trust-on-first-use (TOFU) identity pinning and safety numbers.
- **No lock-in:** Everything is MIT-licensed, self-contained, and ships as signed static binaries.

---

## Resources

- **Documentation:** [docs.hyttechat.com](https://docs.hyttechat.com/)
- **Security Model:** [docs.hyttechat.com/security/model](https://docs.hyttechat.com/security/model/)
- **Website:** [hyttechat.com](https://hyttechat.com/)
- **Reporting Security Issues:** Please report vulnerabilities privately via [`SECURITY.md`](https://github.com/hytte-chat/hytte/blob/main/SECURITY.md).
