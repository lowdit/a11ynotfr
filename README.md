# a11yNot FR

Reprise française et évolution du corpus [a11yNot](https://a11ynot.com/) (~2016), en site Hugo **dédié** et **open source** ([lowdit/a11ynotfr](https://github.com/lowdit/a11ynotfr)).

## Proposition (recentrée)

**ACT W3C**, **fiches auditeur** et **failures illustrées (Nots)** pour **comprendre**, **calibrer un outil** et **rédiger une preuve** — **sans** conclure sur un site audité.

| Pilier | URL | Rôle |
| --- | --- | --- |
| Support | `/support/` | **Fil principal** : ACT, notes, situations |
| Canon | W3C | **WCAG** + **[ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/)** |
| Nots | `/wcag/`, `/tools/` | Démos **annexe** (corpus historique, gelé) |
| Référentiels | `/reference/` | **Lookup** RGAA, RAWeb, RAAM → ressources |

Cadrage : **[docs/PROPOSITION-PROJET.md](docs/PROPOSITION-PROJET.md)** · WCAG / ACT / RGAA : **[docs/CADRAGE-WCAG-RGAA-ACT.md](docs/CADRAGE-WCAG-RGAA-ACT.md)**.

## État actuel

- Corpus WCAG 2.0 + outils migré ; navigation par cartes, menu `a11ynot-nav` sur les pages du site.
- Couche **Support** pilote (fiches ACT avec aperçu visuel, notes F65/F89, situation formulaire).
- Index **RGAA** partiel (`data/a11ynot/rgaa_index.yaml`) → [reference/rgaa/](content/reference/rgaa/_index.md).
- Blog : annonce sur `/a11ynot/` — voir [docs/MIGRATION.md](docs/MIGRATION.md).

## Développement local

Thème **higo** (symlink ou module en CI) :

```bash
cd a11ynotfr
ln -sf ../../higo themes/higo   # une fois
hugo server -D
```

Production : `config/production/hugo.toml` + workflow GitHub Pages.

## Documentation

| Sujet | Fichier |
| --- | --- |
| **Proposition projet** | [docs/PROPOSITION-PROJET.md](docs/PROPOSITION-PROJET.md) |
| **Formation (écosystème Lowdit)** | [docs/FORMATION-ECOSYSTEME-LOWDIT.md](docs/FORMATION-ECOSYSTEME-LOWDIT.md) |
| **WCAG en français simple (proposition)** | [docs/WCAG-FRANCAIS-SIMPLE.md](docs/WCAG-FRANCAIS-SIMPLE.md) |
| Vision auditeur | [docs/VISION-AIDE-AUDIT.md](docs/VISION-AIDE-AUDIT.md) |
| ACT | [docs/CONNECTEUR-ACT.md](docs/CONNECTEUR-ACT.md), [docs/ACT-IN-PROJECT.md](docs/ACT-IN-PROJECT.md) |
| Fiches / architecture | [docs/ARCHITECTURE-OPTION-D-I18N.md](docs/ARCHITECTURE-OPTION-D-I18N.md) |
| Contributions | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Consignes agents | [AGENTS.md](AGENTS.md) |

## Relation avec bertrandkeller.github.io

Corpus canonique **ici** ; le blog ne garde qu’une page d’annonce.
