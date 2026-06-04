# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

This is a **placeholder repository** (`no-purpose`). It currently contains only `README.md` and has no application code, package manifests, services, or CI configuration.

When real application code is added, update this file with product-specific dev, lint, test, and run instructions.

## Cursor Cloud specific instructions

- **No dependency install step** is required on VM startup. The update script is a no-op (`true`).
- **No services** need to be started for development or end-to-end testing until application code exists.
- **Lint / test / build**: not configured in this repo. Do not assume `npm`, `pytest`, or similar commands exist until lockfiles and scripts are added.
- **Development workflow today**: clone or pull, edit files, commit. Verify changes with `git status` and `git log`.
- **Tooling on the Cloud VM**: Node.js (via nvm), npm, pnpm, and Python 3 are available system-wide for future use; they are not wired to this repo yet.
