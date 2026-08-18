# platform-ops

Platform engineering operations repository: Ansible, Flux GitOps, cluster manifests,
helper scripts, runbooks, and project-level agent skills.

## Layout

```
ansible/
  inventories/    # Ansible inventory per environment
  playbooks/      # Site and task playbooks
  roles/          # Reusable Ansible roles
  molecule/       # Role tests
flux/
  clusters/
    base/         # shared base kustomizations
    prod/         # production cluster
    dev/          # development/lab cluster
  sources/        # GitRepository / HelmRepository definitions
  apps/           # application manifests consumed by Flux
runbooks/         # markdown ops runbooks
scripts/          # helper shell/python scripts
pi/skills/        # project-local pi skills
docs/             # architecture and decision records
```

## Conventions

- No plaintext secrets. Encrypt with `sops` + `age` or fetch via 1Password CLI.
- KUBECONFIG files live outside this repo; use `direnv` per directory.
- Ansible playbooks run `--check --diff` before applying.
- Flux changes are built and reconciled through the Flux CLI.
