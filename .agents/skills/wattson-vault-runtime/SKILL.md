---
name: wattson-vault-runtime
description: Build, start, stop, inspect and query the WATTSON vault runtime - full Obsidian desktop under Xvfb in a Docker container with the obsidian CLI and a noVNC view. Use when asked to (re)start the vault container, check that Obsidian or its CLI is up, read container logs, run an obsidian CLI command against the vault, or rebuild the image.
compatibility: Needs a Docker daemon on the dev pod/host where the vault-runtime container runs, just, and the wattson repo. Image builds need --network=host.
---

# Operate the vault runtime

ADR 0001 (`docs/decisions/0001-vault-runtime.md`) is the source of truth.
The runtime is Obsidian 1.13.7 (pinned .deb) under Xvfb, with the
`obsidian` CLI talking to the running app and noVNC on port 6080.

## Commands (repo root)

```sh
just vault-build          # docker build --network=host -t wattson-vault-obsidian:latest vault-runtime
just vault-up             # (re)creates container wattson-vault-obsidian, --network=host
just vault-logs           # last 120 lines
just vault-cli <args>     # e.g. just vault-cli sync:status  (no single quotes in args)
just vault-down           # stop + remove the container (volumes kept)
```

`vault-up` removes any existing container first, then runs with:
- bind mount `vault-runtime/vault-data` -> `/data/vault` (the live vault)
- named volume `wattson-vault-state` -> `/data/state`
- named volume `wattson-vault-profile` -> `/home/ubuntu/.config/obsidian`

## Health check

1. `docker ps --filter name=wattson-vault-obsidian` shows it Up.
2. `just vault-logs` shows Xvfb, x11vnc, noVNC and Obsidian starting with no
   crash loop.
3. `just vault-cli vaults` lists the vault; `just vault-cli sync:status`
   reports sync state.

## Gotchas (all learned on this host)

- Docker builds and runs need `--network=host`: bridge egress is filtered
  (apt and Obsidian's sync API return 400 otherwise).
- Obsidian and its CLI need `--no-sandbox` (no unprivileged namespaces);
  the just recipes already pass it.
- The CLI only works while the desktop app is running; if it errors, check
  the container is up before anything else.
- A stale `/tmp/.X99-lock` segfaults Xvfb; `entrypoint.sh` clears it. If
  Xvfb still dies, read the entrypoint before changing anything.
- The profile volume is pre-seeded (`obsidian.json` with `cli: true`) so the
  vault opens without the trust dialog. Losing that volume brings the
  dialog back.
- Keep `.obsidian/daily-notes.json` in the vault or `daily:*` resolves to
  the vault root.
- Obsidian 1.13.7 API drift: `getBacklinksForFile` returns empty; use
  `resolvedLinks`. Prefer CLI subcommands over `eval`; `eval` is the escape
  hatch.
- noVNC behind the Olares pod preview proxy: open the shim page
  `/__preview/6080/wattson-vnc.html`, not bare `vnc.html`.
- The in-container Obsidian update check fails; that is cosmetic.

## Approval

Ask the user first, and run only on their yes:

- `docker volume rm wattson-vault-profile` or `wattson-vault-state`, or any
  delete under `vault-runtime/vault-data/` (that is the user's vault).
- Pointing the container at a different vault, or signing Obsidian Sync in
  with the user's account. Only one sync mechanism may touch a vault.
- `eval` that writes to the vault.

## Never

- Commit anything under `vault-runtime/vault-data/` (gitignored: user notes).
- Put Obsidian credentials in the repo, the image or these skills.
