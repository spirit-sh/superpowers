# Install the belt CLI

| System | Command |
|---|---|
| macOS, Linux, Git Bash | `curl -fsSL https://cli.inference.sh \| sh` |
| Windows PowerShell | `irm https://cli.inference.sh/install.ps1 \| iex` |
| Homebrew | `brew install inference-sh/tap/belt` |
| Node.js | `npx @inferencesh/belt` |
| Scoop | `scoop bucket add inference https://github.com/inference-sh/scoop-bucket && scoop install belt` |

Then run `belt login`.

## Installer behaviour

1. Detects OS and architecture.
2. Downloads the binary from dist.inference.sh.
3. Verifies the SHA-256 checksum. If cosign is installed, also verifies the Sigstore signature.
4. Places the binary in PATH.

It needs no elevated permissions. It starts no background process. It sends no telemetry.
