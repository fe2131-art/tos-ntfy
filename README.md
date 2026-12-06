# ntfy for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [ntfy](https://ntfy.sh/) — a
simple HTTP-based publish-subscribe notification service — for TerraMaster
NAS devices running TOS 7.0+.

ntfy lets any script or service send push notifications to your phone or
desktop with a single HTTP PUT/POST request — ideal for backup results,
download completions and other NAS task alerts, hosted entirely on your
own device.

## Package contents

The submitted package (`ntfy-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development Guide,
Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `ntfy-fe2131art.lang` | Multilingual listing text (26 languages) |
| `ntfy-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`binwiederhier/ntfy:v2.38.3` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It runs the server as the
non-root user `1000:1000`, uses no privileged mode and no host networking,
and stores all data under the TOS application data root
(`DockerAppData/ntfy-fe2131art/`):

- `cache/` — the message cache database (`cache.db`)
- `attachments/` — cached file attachments

Web UI port: **18082** (host) → 80 (container). A health check against
ntfy's own `/v1/health` endpoint is configured.

Separate packages are provided per architecture (the only difference is
the `platform` field in `config.ini`, as required by the TOS Developer
Platform):

- `ntfy_x86_64.tar.gz` — for x86_64 TNAS models
- `ntfy_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS built-in
  Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. In the web UI, subscribe to a topic of your choice (for example
   `nas-alerts`).
4. Send a test notification from any device on your network:

   ```bash
   curl -d "Backup finished" http://<your-nas-ip>:18082/nas-alerts
   ```

The server runs with its default open configuration, which is designed
for trusted home networks: anyone who can reach the port can publish and
subscribe. Do not expose the port to the internet without additional
access control.

## Building the package

```bash
python3 build_packages.py --app ntfy --publisher "<your registered developer name>"
```

This regenerates `dist/ntfy/<platform>/ntfy-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://github.com/binwiederhier/ntfy —
documentation: https://docs.ntfy.sh/

## License & attribution

ntfy is developed by Philipp C. Heckel and contributors. The ntfy server
is licensed under the **Apache License, Version 2.0**. The full upstream
license text is included in this repository as `upstream-LICENSE.txt`;
the upstream source code is available at
https://github.com/binwiederhier/ntfy. (Some mobile-app assets in the
upstream repository are covered by the GPL-2.0; this package ships only
the Apache-2.0 server image.)

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the Apache License, Version 2.0 as well. "ntfy" is the name of the
upstream open-source project; this package is a community packaging of it
for TerraMaster TOS and is not an official ntfy project release.
