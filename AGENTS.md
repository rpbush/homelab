# AGENTS.md

## What this repo is

A fork of [ChristianLempa/homelab](https://github.com/ChristianLempa/homelab): the upstream
author's personal homelab documentation and configs (Docker Compose files, Kubernetes/Helm
manifests, Ansible playbooks, Terraform/Packer for Proxmox, DNS configs). This fork has no
local commits yet; every commit comes from upstream.

## Rules

- **Track upstream; keep local changes minimal.** Do not restructure, rename, reformat or
  "modernise" upstream files. Upstream versions, hostnames and domains are the upstream
  author's own; leave them as they are unless a change was asked for.
- **Keep local changes apart.** Make each local change in its own commit on a branch, and open a PR
  against `main` on this fork. Don't push directly to `main`. Prefer adding new files over editing
  upstream ones, so merging from upstream stays conflict-free. Never open PRs against upstream
  unless asked: upstream does not accept contributions (see README).
- **No secrets.** Never commit real credentials, `.env` files, `*.tfvars`, Terraform state or
  `helm-credentials.yaml`. `.env`, `*.auto.tfvars`, Terraform state and `helm-credentials.yaml`
  are gitignored; a plain `terraform.tfvars` is not. Use `.env.example`-style placeholders.
  This is a public repository.
- **CI workflows are upstream's.** `.github/workflows/*` run on upstream's self-hosted runners
  with upstream's secrets and deploy to upstream's infrastructure. Do not enable, trigger or
  adapt them for this fork without the owner's say-so.

## Verifying changes

There is no build or test suite. Validate only what you touched, e.g.
`docker compose -f <dir>/docker-compose.yaml config` for Compose files, or a YAML lint.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
