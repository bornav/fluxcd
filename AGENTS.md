# AGENTS.md — `fluxcd`

GitOps manifest repository for the **prod (cloud) RKE2 Kubernetes cluster**
(3 NixOS nodes: hetzner-01, oracle-bv1-1, oracle-km1-1; GitHub `bornav/fluxcd`,
branch `main`). Read this first, then start working.

## ⚠️ Golden rule — INVENTORY.md first

**Before doing anything, read [INVENTORY.md](INVENTORY.md).** It is the map of
every namespace in this repo and the apps deployed into it, each with a
one-word purpose tag, and it marks what is deliberately *not* deployed (`✗`).

- Look your target up there before touching it — dir names ≠ namespace names
  (`matrix/` → `apps-matrix`, tunnel shims → `apps-*`, authentik → `network`),
  and commented-out entries are decisions, not accidents.
- **Whenever what-is-deployed changes, update INVENTORY.md in the same
  change.** That means: adding/removing an app dir, adding/removing an entry
  in any `kustomization.yaml` / `ks.yaml` (commenting/uncommenting,
  `suspend:`), new or renamed namespaces, or an app changing purpose. A
  deployment change without an INVENTORY.md update is an incomplete change.
- INVENTORY.md is generated from the manifests (`kustomization.yaml` +
  `ks.yaml` + `namespace.yaml` in each dir), not from the live cluster — keep
  it that way (note in-cluster leftovers separately, as it already does).

## Repo in one minute

- **What this is:** the single source of truth applied by Flux to the **prod**
  cluster. Unlike the sibling `local-cluster` repo, delivery here is fully
  automated: **push to `main` = deploy**. A bad commit lands on production
  within a minute.
- **Flux wiring:** `kubernetes/flux/config/cluster.yaml` (GitRepository
  `fluxcd-kubernetes` + ks `cluster` → `./kubernetes/flux`) → ks
  **`cluster-apps`** (path `./kubernetes/apps`, `prune: true`, sops-age
  decryption). There is **no** `kubernetes/apps/kustomization.yaml` — the
  section-level `kubernetes/apps/<section>/kustomization.yaml` files are the
  wiring points; each app is pulled in through its `ks.yaml`.
- **Bootstrap:** `kubernetes/bootstrap/helmfile.yaml` installs cilium,
  external-secrets, flux-operator, flux-instance (day-0 only; day-1+ flows
  through `kubernetes/apps/`).
- **kubectl discipline:** the kubeconfig default context is `prod` — this
  repo's cluster; always pass `--context prod` explicitly. The sibling repo
  `~/git/kubernetes/local-cluster` uses `--context local`; never mix them.
- **Secrets:** sops-age everywhere (`.sops.yaml`; the age key lives in
  `kubernetes/bootstrap/flux/` — never commit it). Runtime secrets live in
  Vault and are pulled in through ExternalSecrets. Never commit plaintext and
  never rotate existing secrets unless explicitly asked.
- **Renovate is active** (root `renovate.json5` + `.renovate/*.json5`) and
  opens version-bump PRs; don't fight it, review it.
- **Untracked local dirs:** `.bin/` and `tools/` (cnpg-watchdog Go source) are
  not in git — never stage them.
- **Per-app docs beat this file:** read app-local notes before changing an app
  (e.g. `kubernetes/apps/apps/matrix/CUTOVER.md` for the matrix migration).
- **Commits:** commit only on explicit request; push to `origin/main` (GitHub,
  ssh). Stage selectively. Commit style is loose lowercase
  ("ntify: web-root \"/\" ...").
