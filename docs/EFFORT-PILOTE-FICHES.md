# Effort — pilote fiches « support pour test »

**Date :** pilote initial (3 fiches + infra minimale). Build Hugo : OK (~180 pages).

## Livré dans ce pilote

| Élément | Fichiers |
| --- | --- |
| Fiches Markdown | `content/accompagnement/nots/f65.md`, `f89.md`, `contrainte-format-identite.md` |
| Section | `content/accompagnement/_index.md` |
| Injection Not | `layouts/partials/a11ynot/fiche-accompagnement.html`, `single.html` |
| Pages standalone | `layouts/accompagnement/single.html`, `list.html` |
| i18n UI | `i18n/fr.yaml` |
| Index ids | `data/a11ynot/rgaa_index.yaml` |
| Styles | `assets/css/a11ynot.css` |
| Config | `sectionFiches` dans `hugo.toml` |

**Base Not :** aucune modification des `.rendered-not` / Gists.

---

## Effort réalisé (ordre de grandeur)

| Tâche | Durée estimée (1 dev + relecture légère) |
| --- | --- |
| Infra (partial, layouts, i18n, CSS, config) | **3–4 h** |
| Rédaction 3 fiches (dont relecture RGAA « soft ») | **2–3 h** |
| Index YAML + doc | **0,5 h** |
| **Total pilote** | **~6–8 h** |

---

## Effort restant (vers un produit « communautaire » utilisable)

| Lot | Contenu | Effort indicatif |
| --- | --- | --- |
| **A — Qualité** | Lien menu vers `/accompagnement/`, cartes listant fiches + tests ; revue auditeur des 3 fiches | **1–2 j** |
| **B — 10–15 fiches** | Priorité tests A/AA (images, contrastes, labels, focus…) ; même gabarit Markdown | **1–2 j** rédaction + **0,5 j** infra liste/index |
| **C — EN** | `content/en/guidance/…`, `[languages.en]`, `i18n/en.yaml` | **1 j** technique + coût traduction par fiche |
| **D — ACT** | 1–3 fiches ACT + encarts | **2–3 j** (rédaction + connecteur) |
| **E — CI** | Checklist CONTRIBUTING, GET demos, option Axe `expected_violations` | **1–2 j** |
| **F — Index RGAA UI** | Page générée depuis `rgaa_index.yaml` + liens DesignGouv | **1 j** |

**Horizon « utile en formation »** (A + B + E) : **~1 semaine** à temps partiel.  
**Horizon multilingue + ACT** : **+2–3 semaines** selon volume et relecteurs.

---

## Coût marginal par fiche (après pilote)

| Type | Rédaction | Revue | Technique |
| --- | --- | --- | --- |
| Overlay Not (ex. F65) | **30–45 min** | **15–30 min** | **0** (fichier MD + entrée index YAML) |
| Situation sans démo | **45–60 min** | **30 min** | **0** |
| ACT | **60–90 min** | **30–45 min** | lien metadata optionnel |

Une PR communautaire = **1 fiche + 1 entrée index** → review ciblée.

---

## Risques / dette

- Numéros tests RGAA **6.1.x** sur F89 : à valider sur DesignGouv pour la mission (fiche marquée *partiel*).
- `not-doc.html` WCAG n’utilise pas encore `nots.yaml` — doublon possible jusqu’à harmonisation **affichage** (sans toucher démos).
- Liste `/accompagnement/` : hiérarchie `nots/` — améliorer list template (récursion ou sections).

---

## Prochaine incrément suggéré

1. Entrée menu « Accompagnement » sur `_index` ou nav partial.  
2. Relecture humaine F65 + situation identité.  
3. 2 fiches supplémentaires (contraste AX_COLOR_01, label F68-*).
