# workflows

Workflows GitHub Actions réutilisables de la plateforme commune (Odoo Ops, dépôt privé `why-not-infra/infra`).

Ce dépôt est public pour une seule raison : GitHub refuse qu'un dépôt d'une autre organisation appelle un workflow réutilisable privé. Il ne contient aucun secret ni adresse interne : les secrets restent dans le dépôt qui appelle, l'adresse d'Odoo Ops arrive en paramètre (`ops_url`), et Odoo Ops n'est joignable que par Tailscale.

## build-release.yml

Construit l'image Docker d'un projet, la pousse sur `ghcr.io/<organisation du dépôt appelant>/<projet>` (étiquettes `sha-<commit>` et nom de branche), lance au besoin les tests Odoo dans l'image, puis déclare la version à Odoo Ops avec le jeton OIDC de GitHub.

```yaml
jobs:
  release:
    permissions:
      contents: read
      packages: write
      id-token: write
    uses: why-not-infra/workflows/.github/workflows/build-release.yml@main
    with:
      project: mon-projet
      ops_url: ${{ vars.OPS_URL }}
    secrets: inherit
```

Le mode d'emploi complet (création du projet dans Odoo Ops, secrets Tailscale, modèles de `release.yml`) est dans `github/README.md` du dépôt `infra`.
