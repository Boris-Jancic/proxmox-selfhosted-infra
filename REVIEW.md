# Review instructions

This document is written in ASD-STE100 Simplified Technical English.

This document tells Code Review what to find in a pull request, the severity to use and what to skip. The project rules are in `CLAUDE.md`. Code Review reads `CLAUDE.md` too. A change that breaks a rule in `CLAUDE.md` is a finding.

## 1 Severity

### 1.1 Important

Use Important only for a change that causes one of these results:

- A secret, a token or a password goes into the repository, a log or a PR text. The repository is public.
- A playbook run fails, or a second run with no change in the inputs shows `changed`.
- An operator cannot get access to a node or a guest. Examples: a firewall rule that blocks SSH or port 8006 from Caddy, a broken Caddyfile, a broken tunnel.
- Data is lost, or a guest is deleted or replaced.
- `/etc/pve` becomes read-only, or pmxcfs does not start.
- A service gets more access than before. Examples: a new port open to the LAN or to the internet, a firewall source that is wider than necessary, a Caddy route to an admin UI.
- `tools/cluster-mcp` can write to the cluster.

All other findings are Nit at most. This includes style, names, the order of tasks and refactors.

### 1.2 Nits

Report a maximum of five Nits in one review.

## 2 Do not report

- Findings that CI finds: `yamllint --strict`, `ansible-lint` (profile `production`), `ansible-playbook --syntax-check`, gitleaks, `ruff` and `pytest` in `tools/cluster-mcp`.
- The `var-naming[no-role-prefix]` and `role-name` rules. `.ansible-lint` skips them on purpose.
- Files in `docs/images/` and other binary files.
- The live state of the cluster. Code Review cannot see the nodes. Do not guess what is on them.

## 3 Always check

### 3.1 Secrets and public data

1. Make sure that `group_vars/all/secrets.yml` is not in the diff.
2. Make sure that `group_vars/all/secrets.yml.example` has only placeholder values.
3. Make sure that defaults, templates and docs do not contain a token, a password or a tunnel ID.
4. Make sure that new docs and PR text do not show more internal hostnames, IP addresses or attack surface than `inventory.yml` already shows.
5. Make sure that `.gitleaks.toml` and `.pre-commit-config.yaml` do not become less strict.

### 3.2 Play types

1. Make sure that `playbooks/provision/` plays talk only to the Proxmox API (`community.proxmox`, localhost connection). Node-local steps must use `pve_node_host`.
2. Make sure that `playbooks/platform/` and `playbooks/services/` plays only run roles over SSH.
3. Make sure that a play does not do both.

### 3.3 Idempotency

1. Make sure that each `command` and `shell` task has `creates:`, `removes:` or `changed_when:`.
2. Make sure that a command gated by `when:` has `changed_when: true`.
3. Make sure that `tasks/install.yml` is gated with `creates:` or `when:`, so that a second run is cheap.
4. Make sure that each `notify:` is equal to a handler name. The match is case-sensitive. Handler names start with a capital letter.

### 3.4 Proxmox nodes

1. Make sure that tasks do not use `template`, `copy` or `lineinfile` on a file in `/etc/pve`. Pmxcfs rejects these writes. Use the staging file and `cp` pattern from `roles/pve_firewall/tasks/pve_file.yml`.
2. Make sure that backups do not go to the `local` storage. Backups go to the `backups` storage.
3. If a diff changes `pve_node` of a guest, make sure that the PR tells the operator to migrate the guest first. A VM on pve-worker must have `vm_storage: local-lvm`.
4. Make sure that a new VM has a CPU type of x86-64-v2 or higher.
5. Make sure that a change does not stop the two-node cluster from getting quorum.

### 3.5 Firewall and access

1. If a diff adds a port or a new client of a port, make sure that `firewall_in` of the host in `inventory.yml` has a rule for it.
2. Make sure that each new rule uses the smallest source. The app port of a public service accepts only `caddy`, `+monitors` and `+management`. Use `source: lan` only for a LAN-only service with no Caddy route. Do not accept a source that is wider than `lan`.
3. Make sure that `pve_fw_admin_cidrs` stays empty and that port 8006 on the nodes stays open only to Caddy.
4. Make sure that Portainer, Grafana, Prometheus and Alertmanager do not get a Caddy route.

### 3.6 New service

If a diff adds a service, make sure that it has all of these:

1. A host entry in `inventory.yml` with `ctid`, `ansible_host`, resources and `pve_node`. A host that runs Docker has `lxc_docker_host: true`.
2. An inventory group under `children:`.
3. A role with the shape of `roles/pihole/`. A role that uses Docker has `role: docker` in `meta/main.yml`.
4. A playbook in `playbooks/services/` that `playbooks/site.yml` imports.
5. A `firewall_in` entry on the host.
6. A `caddy_routes` entry on the `caddy` host, if the service is public. Routes use `http://` site addresses on port 80.
7. A row in the service map in `CLAUDE.md` and in `README.md`.

### 3.7 Versions

If a diff changes the version of `ansible`, `ansible-core`, `proxmoxer` or a collection, make sure that all of these files change in the same PR:

- `README.md`
- `CLAUDE.md`
- `requirements-ci.txt`
- `requirements.yml`

### 3.8 cluster-mcp

1. Make sure that the client in `tools/cluster-mcp` sends only GET requests.
2. Make sure that the PR does not add a write tool.
3. Make sure that a new tool has a test.

### 3.9 GitHub workflows

1. Make sure that each workflow has `permissions: contents: read` or less.
2. Make sure that no workflow uses a self-hosted runner.
3. Make sure that workflow steps do not put an untrusted value such as a PR title in a `run:` script directly. Use an `env:` variable.

### 3.10 Docs

1. Make sure that new or changed docs are in ASD-STE100 Simplified Technical English, with the shape of `docs/monitoring.md`.
2. If a diff changes how a role or a playbook operates, make sure that the related doc in `docs/` and `CLAUDE.md` change too.

## 4 Evidence

1. Give a `file:line` reference for each claim about how a role or a template operates. Do not guess from a variable name.
2. Before you report a missing variable, look in `defaults/main.yml` of the role, in `group_vars/all/main.yml` and in `inventory.yml`.
