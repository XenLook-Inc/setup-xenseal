# setup-xenseal

GitHub Action that installs [XenSeal](https://github.com/XenLook-Inc/xenseal),
a CLI for post-quantum file signatures (RFC 10073 ML-DSA-65 + Ed25519), and can
verify seals in the same step. Works on Linux (x86_64, arm64), macOS (Apple
silicon, Intel) and Windows runners.

## Verify release files in CI

```yaml
- uses: XenLook-Inc/setup-xenseal@v1
  with:
    verify: |
      dist/app.tar.gz
      dist/app.zip
    public-key: keys/release.pub
```

The step fails if any file's seal (`FILE.xenseal.json`) is missing, does not
match the file, or was made with a different key.

## Only install

```yaml
- uses: XenLook-Inc/setup-xenseal@v1
- run: xenseal sign -k "$RUNNER_TEMP/release.key" dist/app.tar.gz
```

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `version` | latest release | Tag to install, e.g. `v0.1.0`. Pin it for reproducible builds. |
| `verify` | empty | Files to verify, one per line. |
| `public-key` | empty | Signer's `.pub` file. Required with `verify`. |

Output `path`: full path of the installed binary.

## How it installs

The action runs the same `install.sh` / `install.ps1` that XenSeal publishes,
bundled in this repository at the tagged version. It downloads the release
archive for the runner, checks it against the release's `SHA256SUMS`, and puts
it in `$RUNNER_TEMP`. Nothing runs as root. Pin the action to a commit SHA if
your policy requires it.

XenSeal has not had a third-party security audit; see its
[Security section](https://github.com/XenLook-Inc/xenseal#security).

---

© 2026 XenLook. Licensed under MIT or Apache-2.0, at your option.
