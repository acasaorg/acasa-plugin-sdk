# acasa plugin SDK

The Go SDK and the Protobuf contracts for acasa plugins.

> **Not started.** This repository holds no code yet, only its rules and checks. The SDK moves here from `sdk/` in the `acasa` repository when plugin authors outside the project depend on it. Until then it is developed there, so that one change stays one pull request.

## What is planned

- A plugin is a separate process that serves gRPC on a Unix socket, as its own systemd unit
- The first public contract is remote access. It stays `remote_access.v1alpha1` until a second provider runs on it
- Settings forms and status cards are described with JSON Schema, so a plugin always matches the design of acasa

Plugins run without a sandbox, and may ask to run as root. The install screen will say so.

## Commands

Install [mise](https://mise.jdx.dev), then:

```bash
mise install
make check   # workflows, links and leaked secrets
```

## Contributing

Read the [contribution guide](https://github.com/acasaorg/.github/blob/main/CONTRIBUTING.md). All docs are in [docs/README.md](docs/README.md).

## Licence

[Apache-2.0](LICENSE)
