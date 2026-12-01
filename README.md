# Multi-Model AI Gateway

A Rust gateway and browser interface for routing chat requests to local MLX and configured hosted model backends on Apple Silicon. It also includes optional Apple Foundation Models integration, local developer tools, and a repository graph subsystem.

## Requirements

- macOS on Apple Silicon for the documented local MLX and Apple model integrations
- Rust toolchain
- Python 3.10+ and MLX-LM for local MLX inference
- Provider credentials only for the hosted backends you configure

## Quick start

```sh
cargo run --release -- serve
open http://127.0.0.1:8788
```

The gateway binds to loopback by default. Check `/health` and `/api/status`. The API key is read from the macOS Keychain or `NVIDIA_API_KEY`; do not commit credentials.

## Architecture and limitations

The Rust service serves an OpenAI-compatible API and browser UI, selects among configured local and hosted backends, and optionally invokes local tools. See [architecture](docs/ARCHITECTURE.md), [operations](docs/OPERATIONS.md), and [testing](docs/TESTING.md). Hosted model availability, provider pricing, and free-tier terms can change. Apple Foundation Models and MLX features require compatible Apple hardware/software and their separate runtime dependencies. Local tools run with the current user's permissions; keep the gateway on trusted loopback access. The graph is a local source index with approximate relationships, not a complete semantic analysis.

## Development and validation

```sh
cargo fmt --all -- --check
cargo check --all-targets
cargo test
```

See [docs/TESTING.md](docs/TESTING.md) for additional project checks.

## License

MIT. See [LICENSE](LICENSE). Third-party components and downloaded model weights may have separate terms.
