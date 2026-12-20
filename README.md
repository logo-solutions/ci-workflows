# ci-workflows

Workflows GitHub Actions réutilisables (`workflow_call`) : sécurité du dépôt,
lint des scripts et workflows, scan, SBOM et signature des images.

| Workflow | Ce qu'il fait | Bloquant par défaut |
|---|---|---|
| `securite.yml` | gitleaks sur les commits nouveaux + Trivy `fs` (vulnérabilités, secrets, mauvaises configurations) | oui |
| `lint-ops.yml` | shellcheck (niveau `error`) sur les `*.sh` suivis + actionlint | oui |
| `image.yml` | par image : Trivy (vulnérabilités), CIS Docker Benchmark 1.6.0, SBOM SPDX (Syft), signature et attestation cosign sans clé | non |
| `autotest.yml` | ce dépôt s'applique ses propres workflows | — |

## Utilisation

Voir [`templates/ci-appel-exemple.yml`](templates/ci-appel-exemple.yml).

```yaml
jobs:
  securite:
    uses: logo-solutions/ci-workflows/.github/workflows/securite.yml@v1
  lint-ops:
    uses: logo-solutions/ci-workflows/.github/workflows/lint-ops.yml@v1
```

Référencer un tag (`@v1`) ou un SHA de commit, jamais `@main`.

### Entrées

**securite.yml**

| Entrée | Défaut | Rôle |
|---|---|---|
| `bloquer` | `true` | échec si Trivy trouve un problème de la sévérité donnée |
| `severite` | `HIGH,CRITICAL` | sévérités Trivy prises en compte |
| `historique` | `false` | gitleaks relit tout l'historique |
| `ignorer` | `""` | chemins exclus du scan Trivy (virgules) |

gitleaks bloque toujours : un secret détecté se révoque d'abord, puis se purge.

**lint-ops.yml**

| Entrée | Défaut | Rôle |
|---|---|---|
| `severite_shellcheck` | `error` | `error`, `warning`, `info` ou `style` |
| `exclure` | `""` | motif `grep -E` de chemins ignorés |

**image.yml**

| Entrée | Défaut | Rôle |
|---|---|---|
| `images` | (obligatoire) | références d'images, une par ligne |
| `signer` | `true` | signature et attestation SBOM cosign |
| `bloquer` | `false` | échec sur vulnérabilité de la sévérité donnée |
| `bloquer_cis` | `false` | échec sur contrôle CIS en FAIL |
| `severite` | `HIGH,CRITICAL` | sévérités Trivy prises en compte |

Permissions à donner au job appelant : `contents: read`, `packages: write`,
`id-token: write`.

Vérifier une image signée :

```sh
cosign verify ghcr.io/OWNER/mon-app@sha256:... \
  --certificate-identity-regexp 'https://github.com/OWNER/.+' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Modèles

- [`templates/dependabot.yml`](templates/dependabot.yml) → `.github/dependabot.yml`
- [`templates/pull_request_template.md`](templates/pull_request_template.md) → `.github/pull_request_template.md`

## Choix

- Actions tierces épinglées par SHA complet ; binaires (gitleaks, Trivy,
  actionlint, shellcheck) téléchargés avec vérification SHA-256.
- Pas de SARIF : le téléversement vers code scanning exige GitHub Advanced
  Security sur les dépôts privés. Rapports en artefacts et dans le résumé du job.
- CIS-CAT demande une licence CIS SecureSuite ; le contrôle
  `docker-cis-1.6.0` de Trivy couvre la section 4 (images) du benchmark.

## Versions

Modifier un workflow : PR, `autotest` vert, puis déplacer le tag `v1`
(changement compatible) ou créer `v2` (changement incompatible).
