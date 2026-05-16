# AGENTS.md

## Cursor Cloud specific instructions

This repository (`1Rizqi`) is currently an empty skeleton — it contains only a `README.md` with the repo name. There is no application code, no dependency manifests, no build system, and no services to run.

### What exists
- Single `main` branch with one initial commit.
- `README.md` — repo title only.

### What does NOT exist (as of initial setup)
- No `package.json`, `requirements.txt`, `Cargo.toml`, or any dependency file.
- No source code, tests, or build configuration.
- No Docker, devcontainer, or CI/CD configuration.

### For future agents
- Once application code is added, update this file with service startup instructions, lint/test/build commands, and any non-obvious development caveats.
- The update script (`SetupVmEnvironment`) is currently a no-op (`echo "No dependencies to install"`). Update it when dependencies are introduced.
