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
