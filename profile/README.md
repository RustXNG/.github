<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RustXNG/RustXNG/main/static/logo-wordmark-light.png">
    <img src="https://raw.githubusercontent.com/RustXNG/RustXNG/main/static/logo-wordmark.png" alt="RustXNG" width="420">
  </picture>
</p>

<p align="center">
  Self-hosted metasearch and web extraction infrastructure for humans and AI agents, written in Rust.
</p>

<p align="center">
  <a href="https://xng.sahen.site/">Website</a> ·
  <a href="https://github.com/RustXNG/RustXNG">Repository</a> ·
  <a href="https://crates.io/crates/rustxng">crates.io</a> ·
  <a href="https://github.com/orgs/RustXNG/packages/container/package/rustxng">Container Image</a> ·
  <a href="https://github.com/RustXNG/RustXNG/releases">Releases</a>
</p>

---

## Flagship Project

**[RustXNG/RustXNG](https://github.com/RustXNG/RustXNG)** merges results from independent search providers into one ranked list, fetches and extracts page content as structured Markdown and records, optionally searches a local Tantivy index (including Wikipedia dumps), and exposes both an HTTP API and a read-only MCP server (`stdio` and Streamable HTTP).

- **Single binary**: No external database or search index required to start (`standard`, `clean`, and `full` profiles).
- **Content API**: `/search`, `/scrape`, `/crawl`, `/map`, `/extract`, and `/mcp`.
- **Privacy and SSRF defenses**: Loopback binding by default, no phone-home, `robots.txt` compliance, and public-address validation on every fetch and redirect.
- **Official distributions**: Prebuilt release binaries (Linux, macOS, Windows), `cargo install rustxng --locked`, and multi-arch GHCR images (`linux/amd64`, `linux/arm64`).

## Community and Governance

- **Documentation**: [Website (EN / JA)](https://xng.sahen.site/) · [Docs Index](https://github.com/RustXNG/RustXNG/blob/main/docs/README.md) · [README (日本語)](https://github.com/RustXNG/RustXNG/blob/main/README.ja.md) · [README (한국어)](https://github.com/RustXNG/RustXNG/blob/main/README.ko.md)
- **Questions and ideas**: [GitHub Discussions](https://github.com/RustXNG/RustXNG/discussions)
- **Bug reports and feature requests**: [GitHub Issues](https://github.com/RustXNG/RustXNG/issues)
- **Security vulnerabilities**: [Private vulnerability reporting](https://github.com/RustXNG/RustXNG/security/advisories/new) ([SECURITY.md](https://github.com/RustXNG/RustXNG/blob/main/SECURITY.md))
- **Contributing and governance**: [CONTRIBUTING.md](https://github.com/RustXNG/RustXNG/blob/main/CONTRIBUTING.md) · [GOVERNANCE.md](https://github.com/RustXNG/RustXNG/blob/main/GOVERNANCE.md) · [MAINTAINERS.md](https://github.com/RustXNG/RustXNG/blob/main/MAINTAINERS.md)
