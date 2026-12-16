# Contributing

Follow the Nuxt Layers development protocol, the architecture document hierarchy and the applicable accepted decisions and standards, identified in [RESOURCES.md](RESOURCES.md). Retrieve the current accepted architecture revision before work.

The owning repository's public contract and approved conceptual design establish its scope. Apply the governing acceptance gates, protected-branch pull request process and owner-authorised verification and release requirements. Do not claim acceptance from incomplete evidence. AI contributions follow the same requirements as human contributions; tests and builds are executed by CI or the owner under the governing protocol.

Report security issues privately through the applicable repository security reporting process. Never commit secrets or private data.

## Repository-specific requirements

This repository handles authentication, so these additions apply:

- **Read first:** [AGENTS.md](AGENTS.md) for the local rules and [docs/threat-model.md](docs/threat-model.md) before changing server code. Security review takes precedence in every pull request.
- **Contract:** a change to public behaviour updates [CONTRACT.md](CONTRACT.md), and where affected [docs/contracts.md](docs/contracts.md), the threat model, [STORAGE-REGISTER.md](STORAGE-REGISTER.md) and [PLAN.md](PLAN.md), in the same pull request.
- **Signed commits:** commits to `master` must be signed, or a maintainer squash-merges.
- **Dependencies:** add one only when necessary and say why. It must be maintained, MIT-compatible and free of install scripts unless approved under `allowBuilds` in `pnpm-workspace.yaml`. Commit `pnpm-lock.yaml`.
- **Security issues:** see [SECURITY.md](SECURITY.md); never in public issues or pull requests.
