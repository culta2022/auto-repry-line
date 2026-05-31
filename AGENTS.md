# AGENTS.md

Guidance for AI agents working in this repository.

## Cursor Cloud specific instructions

### Repository state

As of environment setup, this repository is a **scaffold only**: a single `README.md` and no application source, dependency manifests (`package.json`, `pyproject.toml`, etc.), Docker/Compose files, or CI configuration. There is **nothing to lint, test, build, or run** until project code is added on `main` (or another branch).

### Services

| Service | Required? | Notes |
|---------|-----------|--------|
| *(none)* | — | No dev servers or backing services are defined in the repo yet. |

When you add a runnable app (API, bot worker, frontend, etc.), document how to start it here and ensure the VM **update script** (managed via `SetupVmEnvironment`) installs only dependencies—not service startup.

### Toolchain on the Cloud VM

The VM already provides common tooling (e.g. Node.js via nvm, `npm`/`pnpm`, Python 3, `git`). After dependency files exist in the repo, extend the update script with the appropriate install command (`npm ci`, `pnpm install`, `pip install -r requirements.txt`, etc.) and add concrete lint/test/dev commands below.

### Lint / test / build / run

Not applicable until manifests and scripts exist. Check `README.md`, `package.json` scripts, `Makefile`, or `CONTRIBUTING.md` once they are added.

### Gotchas

- Do not assume a monorepo or hidden packages; `main` may still be empty apart from docs.
- Re-run discovery (README, lockfiles, compose files) after pulling new commits before starting services.
