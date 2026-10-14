# Contribuer à a11yNot FR

Merci de participer à un corpus **pédagogique** (Nots + fiches support), pas à un audit de production.

Architecture et multilingue : [docs/ARCHITECTURE-OPTION-D-I18N.md](docs/ARCHITECTURE-OPTION-D-I18N.md).

## Idées de contributions

- **Fiche support** — **Markdown** sous `content/support/` (slugs **en anglais**) :
  - `support/notes/` — liée à un `a11ynot_id`
  - `support/act/` — liée à un `act_rule_id` W3C
  - `support/situations/` — sans Not isolé
  - Traduction : `content/en/support/…` (même arborescence, plus tard)
- **Traduction** d’une fiche : fichier miroir + même `translationKey` (voir doc architecture).
- Nouveau **Not** : une violation isolée, zone de démo claire — page `content/wcag/` ou `content/tools/` (voir ci-dessous).
- **Index** test RGAA ↔ Not : petite entrée dans `data/a11ynot/rgaa_index.yaml` (ids, pas de prose longue).
- Corrections **accessibilité du chrome** — pas « réparer » la violation volontaire dans `.rendered-not`.
- Signaler un Not **obsolète** avec statut proposé (héritage / toujours d’actualité).
- **Rot technique** (image 404, Gist mort) : PR séparée, clairement étiquetée maintenance.

## Markdown ou YAML ?

| Vous apportez… | Où |
| --- | --- |
| Texte pour auditeurs (questions, limites, correction didactique) | **Markdown** |
| Traduction d’une fiche | **Markdown** (autre langue) |
| Lien test RGAA 1.1.5 → Not F65, `coverage: illustration` | **YAML** index |
| Métadonnées ACT (id, SC, lien Not) | **YAML** (planifié) |
| Libellés de boutons / titres de section du site | **`i18n/`** |

Les entrées **legacy** dans `data/a11ynot/nots.yaml` (surtout outils) restent valides ; les **nouvelles** fiches rédigées vont de préférence en Markdown pour faciliter les PR.

## Format d’un Not (existant)

- Front matter : `a11ynot_id`, `category` (`wcag` | `tools`), `gistID` si code externe, `layout: a11ynot`.
- Zone de démo entre « Début » / « Fin » — **une** violation volontaire.
- Ne pas modifier un Not historique pour une fiche longue : ajouter `content/support/notes/{id}.md` (injectée via `fiche-support.html`).

## Format d’une fiche support

- Note Not : `content/support/notes/f65.md`
- ACT : `content/support/act/c487ae.md` — voir [docs/ACT-IN-PROJECT.md](docs/ACT-IN-PROJECT.md)
- Front matter minimal : `translationKey`, `a11ynot_id`, `rgaa_tests`, `draft: true` tant que non relu.
- Corps : en bref, questions, preuve, correction **référence**, limites — modèle [docs/FICHES-EXEMPLES-ET-OPTIONS.md](docs/FICHES-EXEMPLES-ET-OPTIONS.md).
- **Ne pas** conclure à une NC ou à la conformité sur un site client.

## Navigation et brouillons

Menus via front matter (`menus.main`), pas via `hugo.toml`.  
`draft: true` : absent du site prod ; visible avec `hugo server -D`.

## Processus (pull request)

1. **Issue** ou commentaire court (doublon, périmètre test RGAA).
2. **PR ciblée** — une intention par PR si possible (fiche **ou** Not **ou** index **ou** fix rot).
3. Description : test(s) RGAA visés, type de changement, capture si Not ou démo.
4. **Relecture humaine** — pas de promesse de conformité légale.

## Code de conduite

Respect, sources citées (W3C, DesignGouv, Google ADT), pas de contenu discriminatoire dans les exemples.
