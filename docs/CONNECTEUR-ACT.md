# Connecteur ACT → fiches auditeur (a11yNot FR)

| Libellé | Sens |
| --- | --- |
| **Existant** | Nots WCAG / AX_* ; pas de section ACT sur le site |
| **Planifié** | Fiches ACT-FR, métadonnées `act_connector.yaml`, encarts croisés Not ↔ ACT |
| **À décider** | Chemin URL (`/act/` vs autre), liste pilote exacte (ids hex W3C) |
| **Hors périmètre** | Moteur ACT en CI, traduction intégrale des ~84 règles, verdict RGAA |

## Rôle du connecteur

Pont **documentaire** entre :

| Amont (canonique) | Aval (a11yNot FR, planifié) |
| --- | --- |
| [ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/) (W3C) | Fiches en français : intention, questions, limites, liens |
| Procédures pour **harmoniser les évaluateurs** | Support **pédagogique** — pas spec normative |

En cas d’écart, la **page W3C** et la règle ACT **font foi**. Les fiches FR ne sont **pas** une traduction officielle.

## Nature des règles ACT (limites à expliciter sur chaque fiche)

- **Informatives** pour l’audit humain : elles structurent des tests **reproductibles** entre outils, pas la grille RGAA complète.
- **Partielles** : seulement une fraction des exigences WCAG dispose de règles ACT ; l’absence de règle ACT **ne signifie pas** conformité.
- **Spécifiques** : HTML, arbre d’accessibilité, aspects DOM/CSS — une règle peut **échouer** en labo et le test RGAA sur le site réel exiger **d’autres vérifications** (contenu, parcours, NA).
- **Résultats ACT** :
  - `failed` sur un site → **indice** à confronter au SC / test RGAA ; pas conclusion d’audit seule.
  - `passed` → le SC ou test RGAA concerné **requiert en principe d’autres tests** (mapping W3C « needs further testing ») ; **ne prouve pas** la conformité du critère.
  - `inapplicable` → **ne se généralise pas** au site client sans analyse d’applicabilité.

Aucune règle ACT, outil automatique ou fiche a11yNot **ne se substitue** à l’évaluation humaine.

## Ce que le connecteur n’est pas

| Non | Pourquoi |
| --- | --- |
| Moteur de test ACT | Rôle d’axe-core, Alfa, etc. |
| Traduction intégrale des 84 règles | Dette de synchro ; risque sur failed / inapplicable |
| Preuve RGAA / conclusion NC | Supports formation et calibration |
| Remplacement DesignGouv / RGAA | Les **tests RGAA** restent la grille métier en France |

## Trois registres (ne pas confondre)

```
Tests RGAA / Critères WCAG
        │
        ├── Failure techniques (F*)     → Nots WCAG existants
        ├── ACT Rules (id hex)          → Fiches ACT-FR (planifié)
        └── Règles outils (AX_*)        → Nots outils existants
```

- **Failure (F*)** : contre-exemple historique — **existant**.
- **ACT** : procédure d’évaluation atomique — lien **plusieurs-à-plusieurs** avec tests RGAA et Critères WCAG.
- **Not** : illustration optionnelle ; peut couvrir **une partie** d’une règle ACT seulement.

## Fiche ACT-FR (planifié) — structure multi-public

Une page sobre par règle **priorisée** (pilote ~10, pas 84). **Pas** de menu par persona.

| Ordre | Bloc | Contenu |
| ---: | --- | --- |
| 1 | **En bref** | Accessible, non technique |
| 2 | **Ce que la règle ACT vérifie** | Reformulation ; lien W3C canonique |
| 3 | **S’applique quand… / N/A** | Résumé ; renvoi applicability ACT ; **NA site client = hors fiche** |
| 4 | **Échec si…** | Expectation en langage observable |
| 5 | **Outil vs manuel** | Implementation ACT ; limites techno |
| 6 | **Lien WCAG et tests RGAA** | SC + tests RGAA **pertinents** (0..n) — badge *partiel* |
| 7 | **Illustration** | Not / snippet / lien W3C / aucune |
| 8 | **Pièges** | passed ≠ conformité ; assumptions ; support AT |
| 9 | **Relecture** | Date, statut ACT (approved / proposed / deprecated) |

Sections repliables **optionnelles** pour le détail ACT (extraits failed examples) — contenu principal restant visible ou atteignable sans piège clavier.

### Métadonnées (schéma indicatif — non déployé)

```yaml
# data/a11ynot/act_connector.yaml — planifié
defaults:
  relecture_humaine: required
  act_rule_status: approved

rules:
  c487ae:
    act_title_en: "Link has non-empty accessible name"
    title_fr: "Lien avec un nom accessible non vide"
    implementation: automated
    wcag_sc: ["2.4.4", "4.1.2"]
    rgaa_tests: []   # ex. ["6.2.1"] — à renseigner avec le référentiel en vigueur
    visual:
      kind: reuse_not
      not_ids: ["F89"]
    reviewed_at: null
```

## Grille ACT (EN) → fiche auditeur (FR)

Traduire l’**intention**, pas recopier tous les test cases.

| Section ACT | Fiche FR |
| --- | --- |
| Description | Ce qu’on cherche (sans promettre couverture RGAA) |
| Applicability | Sur quels types d’éléments ; **doute → source officielle RGAA** |
| Expectation | Constats observables en audit |
| Outcome mapping | `failed` = indice de non-satisfaction du SC lié ; `passed` = **autres tests nécessaires** ; jamais « critère validé » |
| Inapplicable | Exemples ACT ; **ne pas** déduire NA client |

**Interdit :** se présenter comme spec ACT ; inventer cas ou seuils.

## Typologie visuelle (planifié)

| Classe | Signification |
| ---: | --- |
| A `reuse_not` | Not existant |
| B `not_a_creer` | Nouveau Not minimal |
| C `snippet_seul` | Extrait didactique hors `.rendered-not` global |
| D `sans_demo` | Checklist + lien W3C (parcours, contexte) |
| E `outil_only` | Calibration via Nots AX_* |

Seule `.rendered-not` reste volontairement non conforme ([guide auditeur](../content/guide-auditeur.md)).

## Présentation site (planifié, sobre)

- Lien depuis accueil / à propos vers index ACT **simple** (liste, filtres légers optionnels).
- Pages `content/act/{id}.md` + partial — **même gabarit** que les autres fiches.
- Croisement Not ↔ ACT via métadonnées, **sans** navigation parallèle complexe.

URL canonique : `https://www.w3.org/WAI/standards-guidelines/act/rules/{id}/`

## Production (planifié)

1. Sélection humaine (pilote 10).
2. Extraction métadonnées depuis [act-rules](https://github.com/act-rules/act-rules.github.io) — **sans** publication auto de traduction.
3. Rédaction et relecture auditeur ; rattachement **tests RGAA** via DesignGouv.
4. Intégration Hugo minimale.

Synchronisation : statut **deprecated** ACT → bannière sur fiche FR.

## Pilote indicatif (ids à fixer sur W3C)

Thèmes : nom accessible lien/image, contraste, labels, titres, focus, lang, id dupliqués — classes A–D selon cas.

**DoD pilote (planifié) :** 10 fiches relues ; ≥ 5 avec illustration ; 1 Not avec encart ACT ; mention limites ACT sur chaque fiche.

## Risques

| Risque | Parade |
| --- | --- |
| Surconfiance `passed` | Bloc obligatoire « passed ≠ conformité SC / test RGAA » |
| Décalage W3C | `reviewed_at` + lien canonique |
| Confusion ACT / RGAA | Tests RGAA explicitement listés ou « non couverts par cette règle ACT » |

## Licence

ACT : [W3C Document License](https://www.w3.org/copyright/document-license/). Fiches FR : licence du dépôt a11ynotfr.

## Phases

| Phase | Livrable |
| ---: | --- |
| 0 | Ce cadrage |
| 1 | 1 fiche pilote + schéma YAML |
| 2 | 9 fiches + index sobre |
| 3 | Extension à la demande |
| 4 | Import métadonnées (optionnel) |

## Existant vs planifié

| Existant | Planifié |
| --- | --- |
| Nots, `wcag_meta.yaml` | `act_connector.yaml`, encarts ACT |
| — | Index `/act/` ou équivalent **à décider** |
