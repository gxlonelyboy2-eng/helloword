# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal/empty repository (initialized with only a `README.md`). There are currently no application services, dependencies, or build systems.

### Available system tooling

- **Node.js**: v22 (via nvm)
- **Python**: 3.12
- **Git**: 2.43

### Development notes

- No package manager lockfile exists yet. When application code is added, use the lockfile convention to determine the correct package manager (`package-lock.json` → npm, `yarn.lock` → yarn, `pnpm-lock.yaml` → pnpm).
- No lint, test, or build commands are configured. These should be added alongside application code.
- The update script (`SetupVmEnvironment`) is intentionally a no-op (`echo 'No dependencies to install'`) since there are no dependencies. Update it when a dependency file is introduced.
