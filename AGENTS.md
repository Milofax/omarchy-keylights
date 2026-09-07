# Working on Key Lights

At the start of a feature, bugfix, release, or status task, read
[docs/maintenance.md](docs/maintenance.md) for the handoff, branch model,
verification commands, and publication workflow. Read [README.md](README.md)
for the user-facing behavior and interfaces.

- Develop on `main` or a feature branch based on it. GitHub's default branch is
  `plugin`, the installable payload; a fresh clone needs `git switch main`.
- Keep real lights off during development. Automated tests use fixtures;
  hardware checks should be brief, at low brightness, and end with lights off.
- Check the actual installed UI when a change concerns drag, rename, switches,
  or icon visibility; a passing source assertion alone does not establish that
  the user's installed version works.
- Keep credentials and machine-specific network details outside this public
  repository. Use the authorized secret manager when a task needs credentials.
- Before handing off completed work, update the dated status in
  `docs/maintenance.md` when the release, outstanding work, or workflow changes.

Development guidance belongs on `main`. Preserve the reviewed `plugin` commit
until publishing an intentional new release; its exact commit is the
Marketplace verification boundary.
