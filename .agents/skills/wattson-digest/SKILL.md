---
name: wattson-digest
description: Run and supervise the WATTSON vault digest - the structural + semantic pass that commits the user's vault changes, tags notes and proposes atoms - plus the 30-second digest watcher, the vault backup push-check, and extraction-proposal listing. Use when asked to run a digest, start/stop/check the watcher, check the vault backup remote, or list or show pending proposals.
compatibility: Needs the wattson repo with py/.venv set up, the live vault at vault-runtime/vault-data as a git repo with a backup remote, the vault-runtime container running, and the model endpoint reachable for semantic passes.
---

# Run vault digests

The vault (`vault-runtime/vault-data`) is a git repo. A digest commits
uncommitted vault changes as the user (`sync:`), runs the semantic pipeline
on changed notes, writes `99_Machine/digest/<stamp>.json` (source of truth)
and `.md` (Knap-rendered), commits as the agent (`agent:`), and pushes the
backup remote.

Attribution rule: any vault change an agent makes must be committed by that
agent with an `agent:` prefix BEFORE a digest runs. Whatever is uncommitted
at digest time is attributed to the user.

## Commands (repo root)

```sh
just digest               # newest pending marker in 99_Machine/digest/requests/, else a manual digest
just digest-structural    # no model calls
just push-check           # push the backup remote only if it is >10 min behind
just digest-watch         # background 30 s poller (pid /tmp/wattson-digest-watch.pid)
just digest-stop
just proposal list
just proposal show <id>   # --json for the raw envelope
```

Useful flags on `scripts/vault_digest.py`: `--max-notes N` caps the
semantic pass (rest carry over), `--request <marker>` targets one marker.
A file lock (`/tmp/wattson-vault-digest.lock`, override with
`WATTSON_DIGEST_LOCK`) makes concurrent runs exit quietly, so a second run
returning nothing is normal while the watcher is mid-digest.

## Watcher health

- `kill -0 $(cat /tmp/wattson-digest-watch.pid)` succeeds.
- `tail -50 vault-runtime/digest-watch.log` shows no repeating tracebacks.
- The watcher is a nohup loop, not a service: it does not survive a pod or
  host restart. After a restart, start it again and say so.

## Failure handling

- Model errors in the semantic pass: rerun with `just digest-structural` so
  user changes still get committed, report the model error, and run the
  `wattson-verify` model check.
- `PUSH FAILED` in the output: report it with the remote name. Don't
  force-push, rewrite vault history, or change the remote.

## Approval

Proposals are the user's decisions:

- `just proposal accept <id>` and `just proposal reject <id>` only on the
  user's explicit yes for that proposal id. Show them `proposal show <id>`
  first.
- Ask before editing or deleting any note, marker or digest file by hand.

## Never

- `git push --force`, `reset --hard` or rebase in the vault repo.
- Commit vault content to the wattson code repo.
