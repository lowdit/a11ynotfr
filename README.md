# a11yNot FR

Reprise française et évolution du corpus [a11yNot](https://a11ynot.com/) (~2016), en site Hugo **dédié** et **open source**.

## État actuel

- **Corpus WCAG 2.0 + outils** migré depuis le blog (~100+ fiches).
- **Communauté auditeurs** : accès par critère WCAG, guide, contributions open source ([lowdit/a11ynotfr](https://github.com/lowdit/a11ynotfr)).
- **Identité visuelle** : palette teal / bleu-vert (`assets/css/a11ynot.css`).
- **Blog** : [`docs/MIGRATION.md`](docs/MIGRATION.md) — annonce sur `/a11ynot/`, menu → site FR.

## Objectifs produit

1. **Moderniser** la présentation (listes en cartes, navigation cohérente, fiches auditeur).
2. **Publier** comme les autres sites Hugo du workspace (GitHub Pages ou hébergeur statique).
3. **Ouvrir** les contributions (Nots, libellés FR, métadonnées WCAG) — voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Développement local

Thème **higo** via symlink (comme le blog) :

```bash
cd a11ynotfr
ln -sf ../../higo themes/higo   # une fois
hugo server -D
```

En **CI / production** : `config/production/hugo.toml` utilise `theme = ["github.com/lowdit/higo"]` + `hugo mod get` dans le workflow Pages.

## Relation avec bertrandkeller.github.io

Voir [`docs/MIGRATION.md`](docs/MIGRATION.md) — corpus canonique ici, annonce sur le blog.

## Connecteur ACT (plan)

Pont entre les [ACT Rules W3C](https://www.w3.org/WAI/standards-guidelines/act/rules/) et les fiches auditeur / Nots : [`docs/CONNECTEUR-ACT.md`](docs/CONNECTEUR-ACT.md).

## Qualité des démos et corrections

Procédure de test (rot vs violation volontaire), pistes de correction, liens audit-kit et index RGAA : [`docs/QUALITE-DEMOS-ET-CORRECTIONS.md`](docs/QUALITE-DEMOS-ET-CORRECTIONS.md).

## Vision aide à l’audit

Repositionnement auditeur (doute, parcours débutant, liste RGAA Renater) : [`docs/VISION-AIDE-AUDIT.md`](docs/VISION-AIDE-AUDIT.md).
