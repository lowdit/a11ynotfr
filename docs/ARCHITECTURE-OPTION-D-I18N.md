# Architecture retenue — option D + multilingue Hugo

**Statut :** décisions prises (reprise possible plus tard). **Pas encore implémenté** en code.

---

## Décisions (figées)

| Sujet | Choix |
| --- | --- |
| Architecture fiches | **D** — overlay **contenu** sur les Nots + pages de **section localisée** pour situations / ACT |
| UX fiche | **Standard** — essentiel visible, détails en `<details>` si utile |
| **URLs publiques** | **Segment de section traduit par langue** — pas de slug FR imposé à l’EN, pas de slug EN imposé au FR |
| Base Not (démo) | **Gelée** |
| Texte traduisible | **Markdown par langue** — pas de prose dans `data/` |
| `data/a11ynot/` | **Index et ids seulement** |
| Langue par défaut | **fr** |
| Deuxième langue | **en** — `translationKey` **neutre** (ex. `fiche-not-F65`, pas `appui-not-…`) |

### Segments d’URL par langue (retenu)

| Langue | Dossier `content` | Exemple d’URL |
| --- | --- | --- |
| **fr** | `content/accompagnement/` | `/accompagnement/nots/f65/` |
| **en** | `content/en/guidance/` | `/en/guidance/nots/f65/` |

Autres langues futures : même principe (`content/de/leitfaden/`, etc.) — **nom de section dans la langue de publication**.

Le mot *appui* reste utilisable en **prose** ou en nom de partial technique (`fiche-accompagnement.html`), **pas** comme chemin URL unique pour tout le site.

---

## Site communautaire (PR GitHub)

Le dépôt est **open source** : la structure option D vise des contributions **reviewables** en pull request, sans imposer de refonte du corpus Not aux contributeurs.

| Objectif | Pour la communauté |
| --- | --- |
| Proposer une **fiche** (overlay Not, situation, ACT) | **1 fichier Markdown** (+ traduction miroir si EN) — diff lisible, relecture prose facile |
| Corriger une **démo** (rot technique) | PR sur le Not concerné — **changement séparé**, explicité dans la description |
| Enrichir un **index** (lien test RGAA ↔ Not) | **YAML data** petit, ids seulement — PR courte, peu de conflits |
| Regénérer des listes | Scripts + YAML **généré** — ne pas éditer à la main sauf doc du script |

**Processus type :** issue courte → branche → PR ciblée → relecture (pédagogie + pas de promesse de conformité). Voir [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## Markdown vs YAML — quand utiliser quoi

| Contenu | Format | Pourquoi |
| --- | --- | --- |
| Fiche d’accompagnement (texte, questions, limites, correction) | **Markdown** (`content/…/accompagnement/`) | PR communautaire, traduction par fichier, relecture humaine |
| Guide, pages éditoriales, traductions | **Markdown** | Idem |
| Libellés UI répétés (« En bref », « Limites ») | **`i18n/*.yaml`** | Chaîne courte, multilingue Hugo |
| Index RGAA : test → `a11ynot_id`, `coverage` | **`data/a11ynot/rgaa_index.yaml`** | Pas de prose ; agrégats pour listes |
| Métadonnées ACT : id hex, SC, lien Not | **`data/a11ynot/act_connector.yaml`** (planifié) | Champs structurés, pas de paragraphes |
| Listes WCAG / cartes (titres FR index) | **`wcag_meta.yaml` généré** | Script — PR sur la **source**, pas copier-coller manuel |
| **Legacy** fiches outils dans `nots.yaml` | YAML | Existant ; **nouvelles** fiches longues → Markdown ; YAML = champs courts ou migration progressive |

**Règle simple pour une PR :** si un contributeur **rédige pour des humains**, c’est du **Markdown** ; si le dépôt **relie des ids** ou alimente un **template**, c’est du **YAML** (ou front matter minimal).

---

## Principe : universel vs traduisible

| Universel (une fois) | Traduisible (par langue) |
| --- | --- |
| `a11ynot_id` (F65) | Titres, en bref, questions, limites |
| Démo HTML, Gist, static | Menus, libellés UI (`i18n/`) |
| Numéros test RGAA, Critères WCAG | Fiches situation, guide |
| ids ACT | **Segment URL de section** (`accompagnement` / `guidance`) |

---

## Hugo multilingue

### Configuration (planifié)

```toml
defaultContentLanguage = "fr"
defaultContentLanguageInSubdir = false

[languages.fr]
languageName = "Français"
weight = 1
[languages.fr.params]
sectionFiches = "accompagnement"

[languages.en]
languageName = "English"
weight = 2
contentDir = "content/en"
[languages.en.params]
sectionFiches = "guidance"
```

`sectionFiches` = nom du **dossier section** (= premier segment d’URL) **dans cette langue**.

### Lier les traductions

```yaml
# content/accompagnement/nots/f65.md (FR)
translationKey: fiche-not-F65
a11ynot_id: F65
```

```yaml
# content/en/guidance/nots/f65.md (EN, plus tard)
translationKey: fiche-not-F65
a11ynot_id: F65
```

Hugo relie `.Translations` ; les **URLs diffèrent** (`/accompagnement/…` vs `/en/guidance/…`) — comportement normal.

### Où va le texte

| Type | FR | EN (exemple) |
| --- | --- | --- |
| Overlay Not | `content/accompagnement/nots/f65.md` | `content/en/guidance/nots/f65.md` |
| Situation | `content/accompagnement/contrainte-format-identite.md` | `content/en/guidance/…` |
| ACT | `content/accompagnement/act-c487ae.md` | idem |
| Labels « En bref », « Limites » | `i18n/fr.yaml` | `i18n/en.yaml` |

---

## Option D sans toucher la base Not

```
content/wcag/w3-f65.md     ← inchangé
        ▼
single.html → not-doc.html → fiche-accompagnement.html → .Content (démo)
```

Partial **planifié** (résolution **dans la langue courante**) :

```go-html-template
{{ $id := .Params.a11ynot_id }}
{{ $sec := .Site.Params.sectionFiches }}
{{ with .Site.GetPage (printf "/%s/nots/%s" $sec (lower $id)) }}
  <section class="a11ynot-fiche-accompagnement" lang="{{ .Lang }}">
    {{ .Content }}
  </section>
{{ end }}
```

Pas de page dans la langue courante → rien affiché.

---

## Structure de dossiers (cible)

```text
content/
  wcag/ … outils/ …
  accompagnement/           # FR — URL /accompagnement/
    _index.md
    nots/f65.md
    contrainte-format-identite.md

content/en/
  guidance/                 # EN — URL /en/guidance/
    nots/f65.md

i18n/fr.yaml  ·  i18n/en.yaml
data/a11ynot/rgaa_index.yaml
```

---

## Modèle pilote F65 (FR)

Fichier : `content/accompagnement/nots/f65.md`

```yaml
---
title: "Accompagnement audit — image sans alternative (F65)"
translationKey: fiche-not-F65
a11ynot_id: F65
draft: true
rgaa_tests: ["1.1.1"]
coverage: illustration
---
```

Corps Markdown : voir [FICHES-EXEMPLES-ET-OPTIONS.md](FICHES-EXEMPLES-ET-OPTIONS.md).

---

## Pilote — ordre minimal

1. `i18n/fr.yaml`
2. `content/accompagnement/nots/f65.md`
3. `sectionFiches` + partial + `single.html`
4. `rgaa_index.yaml` (ids only)

EN : miroir sous `content/en/guidance/nots/f65.md` **après** validation FR.

---

## Liens

- [FICHES-EXEMPLES-ET-OPTIONS.md](FICHES-EXEMPLES-ET-OPTIONS.md)
- [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md)
