# Consignes — a11ynotfr

Site Hugo **autonome** et **canonique** pour a11yNot en français. Le blog `bertrandkeller.github.io` ne garde qu’une page d’annonce (`/a11ynot/`).

Méthode commune : [`../lowtech-dev-method/`](../lowtech-dev-method/).

## Intention

- **Nots** : démos d’échec isolées (corpus gelé) + couche **Support** (`content/support/`) : ACT W3C, notes, situations — **sans verdict** sur un site client.
- **Canon** : critères **WCAG** + règles **ACT** ; **RGAA** et autres grilles = index optionnels (`reference/`, YAML).
- **Contributions** via GitHub (Markdown fiches, métadonnées `data/a11ynot/`).
- Chrome du site accessible ; zones `.rendered-not` volontairement défectueuses.

Proposition recentrée : [`docs/PROPOSITION-PROJET.md`](docs/PROPOSITION-PROJET.md).

## Zones

| Zone | Usage |
|------|--------|
| `content/` | Pages et fiches Not |
| `data/a11ynot/` | Métadonnées (WCAG, outils, libellés FR) |
| `layouts/a11ynot/` | Présentation (listes en cartes, fiches) |
| `assets/`, `static/a11ynot/` | Styles d’intégration, démos, assets hérités |
| `scripts/` | `build_a11ynot_*.py`, `convert_a11ynot_jekyll.py` (chemins adaptés à ce dépôt) |

## Migration (terminée)

Historique : voir [`docs/MIGRATION.md`](docs/MIGRATION.md). Ne pas réimporter le corpus dans le blog.

## Exécution IA

- Incrément approuvé dans `lowtech-dev-method/prompts/NEXT.md` ou demande explicite sur ce dépôt.
- Pas de commit, push, publication sans accord humain.
- Qualité web : [`../lowtech-dev-method/WEB-QUALITY.md`](../lowtech-dev-method/WEB-QUALITY.md).
