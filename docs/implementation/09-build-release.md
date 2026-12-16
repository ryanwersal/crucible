# Build and Release

## GoReleaser

[GoReleaser](https://goreleaser.com) handles cross-compilation, packaging, and publishing.

### .goreleaser.yaml

```yaml
version: 2

builds:
  - main: ./cmd/crucible
    binary: crucible
    env:
      - CGO_ENABLED=0
    flags:
      - -trimpath
    ldflags:
      - -s -w
      - -X main.version={{.Version}}
      - -X main.commit={{.Commit}}
      - -X main.date={{.CommitDate}}
    mod_timestamp: "{{.CommitTimestamp}}"
    goos:
      - linux
      - darwin
      - windows
    goarch:
      - amd64
      - arm64

archives:
  - format: tar.gz
    format_overrides:
      - goos: windows
        format: zip
    name_template: >-
      {{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}

checksum:
  name_template: checksums.txt

changelog:
  sort: asc
  filters:
    exclude:
      - "^docs:"
      - "^test:"
      - "^ci:"
```

### Version embedding

```go
// cmd/crucible/main.go
var (
    version = "dev"
    commit  = "none"
    date    = "unknown"
)
```

Access via a `version` subcommand:

```go
func NewVersionCmd(info BuildInfo) *cobra.Command {
    return &cobra.Command{
        Use:   "version",
        Short: "Print version information",
        Run: func(cmd *cobra.Command, args []string) {
            fmt.Fprintf(cmd.OutOrStdout(), "crucible %s (commit: %s, built: %s)\n",
                info.Version, info.Commit, info.Date)
        },
    }
}
```

## Reproducible Builds

Checklist:
1. **`-trimpath`** — removes local filesystem paths from the binary.
2. **`{{.CommitDate}}`** not `{{.Date}}` — build timestamp is deterministic from git history.
3. **`mod_timestamp: "{{.CommitTimestamp}}"`** — file modification times in archives are deterministic.
4. **`CGO_ENABLED=1`** — macOS builds link the system frameworks used by native resources.
5. **Pin Go version** in `go.mod` (`go 1.27.5`) and `.mise.toml`, which CI uses.

## Development Build

```bash
# Quick local build
go build -o crucible ./cmd/crucible

# With version info during development
go build -ldflags "-X main.version=dev-$(git rev-parse --short HEAD)" -o crucible ./cmd/crucible

# Test GoReleaser config without publishing
goreleaser check
goreleaser build --snapshot --clean
```

## CI and release checks

Both [CI](../../.github/workflows/ci.yml) and the [release workflow](../../.github/workflows/release.yml)
run on macOS with the tools pinned in [`.mise.toml`](../../.mise.toml).
They run `go mod tidy` and fail if `go.mod` or `go.sum` changes, then run
`mise run lint`, `mise run test` (with the race detector), and `mise run vuln`.
For version tags, the release workflow runs `goreleaser release --clean` only
after all checks pass.

## `go fix` Modernizers

Go 1.26's rewritten `go fix` includes dozens of modernizers that safely refactor code to use newer features. Run periodically:

```bash
go fix ./...
```

## Install Methods

Support multiple install paths for ease of adoption:

```bash
# Go install (for Go developers)
go install github.com/user/crucible/cmd/crucible@latest

# Homebrew (via GoReleaser tap)
brew install user/tap/crucible

# Direct binary download
curl -sSL https://github.com/user/crucible/releases/latest/download/crucible_$(uname -s)_$(uname -m).tar.gz | tar xz
```
