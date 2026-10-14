# Exemples de fiches et options d’architecture

**Statut :** proposition — **aucune** fiche publiée tant que le partial + contenu Markdown ne sont pas en place.

Objectif : appliquer [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) **sans modifier** le corps des pages Not (bloc `.rendered-not`, Gist, iframe, `static/a11ynot/demos/*`).

---

## Comment appliquer le plan sans « revoir » la base a11yNot

### Invariant (base gelée)

| Élément | Politique |
| --- | --- |
| `content/wcag/*.md`, `content/outils/*.md` — HTML entre Début/Fin | **Ne pas éditer** sauf rot technique avéré (404, iframe morte) — hors enrichissement produit |
| Gist IDs, `original_url`, démos `*-special.html` | Inchangés |
| Violation volontaire | Inchangée |

### Principe : **couche d’enrichissement**

Tout le plan vit **à côté** du corpus :

```
content/…/w3-f65.md          ← base (démo + gist) — gelée
content/accompagnement/nots/f65.md  ← nouveau — texte FR (EN : content/en/guidance/…)
layouts/partials/a11ynot/fiche-accompagnement.html  ← nouveau — rendu sous « Comprendre »
```

Flux page Not **existant** (`single.html`) :

1. Titre + zone `.rendered-not` (ordre actuel).
2. `not-doc.html` (existant — peut rester tel quel au début).
3. **`fiche-accompagnement.html`** (planifié) — `GetPage` vers la fiche dans `Site.Params.sectionFiches`.

Les fiches **sans Not** = nouvelles pages dans la **section localisée** (FR : `content/accompagnement/`, EN : `content/en/guidance/`, etc.) — **aucun** Not legacy touché.

Index RGAA / ACT = **data + listes Hugo** — pas de réécriture des ~82 fiches WCAG.

### Cas particulier : Nots WCAG et `nots.yaml`

Aujourd’hui, `not-doc.html` utilise **`wcag_meta`** pour `category: wcag`, et **`nots.yaml`** surtout pour `outils`. Pour F65, la richesse est déjà dans `nots.yaml` mais **non affichée** sur la fiche WCAG.

**Sans toucher `w3-f65.md` :** fiche Markdown séparée, injectée par `fiche-accompagnement.html` (langue courante via `sectionFiches`).

---

## Comparer les options de plan de fiche

### Option 1 — Blocs fixes, tout visible (7 sections)

| Avantages | Inconvénients |
| --- | --- |
| Clarté maximale ; bon pour impression / PDF | Pages longues ; chef de projet noyé ; risque a11y si trop dense |
| Pas de contenu « caché » | Peu scalable sur mobile |

**Public principal :** auditeur formé.

---

### Option 2 — Deux niveaux (recommandée pour pilote)

**Toujours visible :** en bref, à qui ça sert, limites en une phrase, lien test RGAA officiel.  
**`<details>` ou sous-titre h3 :** questions pour trancher, preuve, correction référence, ACT, titre EN.

| Avantages | Inconvénients |
| --- | --- |
| Multi-public sans menus persona | Bien rédiger les `<summary>` ; tester clavier / SR |
| Aligné VISION | Contenu essentiel doit rester **hors** du seul details |

**Public principal :** tous — défaut proposé.

---

### Option 3 — Fiche courte + page « approfondir »

Sur le Not : 3 paragraphes + lien « Fiche complète RGAA 1.1.1-test-1 ».  
Page séparée dans la section localisée (ex. FR `/accompagnement/rgaa-1-1-1/`) avec le détail.

| Avantages | Inconvénients |
| --- | --- |
| Not reste très léger | Deux URLs ; risque de dé-synchronisation |
| Bon pour index par test | Plus de navigation (rester sobre) |

**Public principal :** étudiant + référent (index test).

---

### Option 4 — Contenu Hugo + partial unique (implémentation retenue)

Une partial `fiche-accompagnement.html` + Markdown par langue ; options 1–3 = **variantes de présentation** (`mode: compact | standard`), pas trois produits.

| Avantages | Inconvénients |
| --- | --- |
| i18n native ; URLs localisées (`accompagnement` / `guidance`) | Travail template Hugo initial |
| Base Not jamais modifiée | |

**Retenu :** option **4** en technique, **2** en UX (`standard`), option **3** pour fiches situation longues si besoin.

Contributions : **Markdown** pour la rédaction (PR lisibles) ; **YAML** pour index et ids — voir [ARCHITECTURE-OPTION-D-I18N.md](ARCHITECTURE-OPTION-D-I18N.md) et [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## Schéma YAML commun (indicatif)

```yaml
# data/a11ynot/fiches/F65.yaml — planifié
id: F65
kind: not_overlay          # not_overlay | situation | act
rgaa_version_ref: "4.1.2"
rgaa_tests:
  - id: "1.1.1"
    coverage: illustration  # illustration | partiel | absent
    note: "Couvre surtout img ; pas area, svg, canvas (autres tests du critère 1.1)."
wcag_sc: ["1.1.1"]
w3_failure: F65

en_bref: >
  Image informative sans alternative textuelle dans la démo — sert à reconnaître
  le cas et calibrer les outils, pas à conclure sur un site client.

pour_qui:
  - auditeur
  - étudiant
  - référent

limites: >
  Ne couvre qu’un img sans alt. Ne tranche pas décoratif vs informatif sur votre page :
  voir les tests RGAA du thème 1.1 sur DesignGouv.

questions_terrain:
  - "L’image transmet-elle une information (sinon : test décoratif, autre cas) ?"
  - "Un nom accessible est-il disponible (alt, aria-label, texte adjacent selon cas) ?"
  - "Même information sans image (texte, icône + texte) ?"

preuve_si_constat:
  - "Capture + extrait HTML de l’img concernée sur l’URL auditée."
  - "Test lecteur d’écran ou désactivation images si pertinent."

correction_reference:
  summary: "Exemple : alt descriptif pour image informative."
  snippet: '<img src="…" alt="Description équivalente." />'
  techniques_w3c: ["H37", "G94"]
  caveats:
    - "Décoration : alt=\"\" (test RGAA 1.2.x), pas cette démo."
    - "Graphique complexe : exigences additionnelles possibles."

act_rules: []   # ex. règle image name — id hex quand connecteur en place

lien_officiel_rgaa: "https://design.numerique.gouv.fr/accessibilite-numerique/referentiel-general/"
# ancre test à compléter selon URL stable DesignGouv

reviewed_at: null
reviewer: null
```

---

## Exemple 1 — Overlay sur Not **F65** (Option 2 rendue en markdown)

*Ce bloc simule ce que verrait l’utilisateur **sous** la démo, sans changer `w3-f65.md`.*

### En bref

Une **image informative** est montrée **sans** `alt` dans la zone de démo. Sert à **reconnaître** le motif et **vérifier** qu’un outil le signale — **pas** à prouver une NC sur un autre site.

### Pour qui

Auditeur (preuve, formulation), étudiant (premier contact 1.1.1), référent (calibration outils). Chef de projet : lire *En bref* + *Limites* uniquement.

### Tests RGAA visés (réf. 4.1.2 — illustration partielle)

| Test | Lien | Couverture |
| --- | --- | --- |
| **1.1.1** (img) | [Référentiel — thème Images](https://design.numerique.gouv.fr/accessibilite-numerique/referentiel-general/) | **Illustration** de ce test |
| 1.1.2 – 1.1.8 | idem | **Absent** — autres balises |

WCAG : **1.1.1** — Failure [F65](https://www.w3.org/TR/WCAG20-TECHS/failures.html#F65).

### Questions sur le site que vous auditez

1. L’image est-elle **porteuse d’information** (RGAA) / nécessite-t-elle un équivalent ?
2. Existe-t-il une **alternative textuelle** adaptée (pas seulement un `title`) ?
3. Cas **décoratif** : autre test, autre conformité — ne pas généraliser depuis cette démo.

### Preuve à documenter (si vous concluez à un écart sur le client)

Capture, URL, extrait HTML ; test AT ou désactivation images si utile. **Votre** conclusion, pas celle d’a11yNot.

### Piste de correction (référence didactique)

```html
<img src="chart.png" alt="Évolution des ventes 2020–2024 : +12 %." />
```

Techniques W3C utiles : H37, G94. **Ne garantit pas** tous les tests du critère 1.1 ni le contexte métier.

### Limites de cette fiche

- Démo = un seul `img` ; pas de parcours, pas de CMS, pas de SVG.
- Alertes outils sur **cette page** = calibration ; résultat sur **client** = autre contexte.
- Applicabilité / NA : [méthode RGAA](https://design.numerique.gouv.fr), pas cette fiche.

---

## Exemple 2 — Fiche **situation** (sans Not) — contrainte de format nom/prénom

*Nouvelle page `content/accompagnement/contrainte-format-identite.md` (FR) — **zéro** modification des Nots.*

### En bref

Doute fréquent : un champ **impose** un format (regex, majuscules, caractères interdits). Ce n’est **pas** un micro-KO HTML isolable ; la décision dépend du **contenu**, du **message d’erreur** et des **tests RGAA** sur les formulaires.

### Pour qui

Auditeur en mission, référent (retours terrain). *Inspiré de thèmes discutés en communauté RGAA — pas une citation de mailing.*

### Tests RGAA à ouvrir sur DesignGouv (ex. 4.1.2 — à vérifier sur votre version)

| Thème | Exemples de tests à lire (numéros selon référentiel en vigueur) |
| --- | --- |
| Saisie / étiquettes | Tests sur **étiquettes**, **consignes**, ** erreurs** de saisie |
| Contenus / sens | Lisibilité, langue, compréhension des messages |

**Ne pas** mapper automatiquement à un seul Not F*.

### Questions pour trancher

1. La contrainte est-elle **justifiée** (sécurité, interop) ou **cosmétique** ?
2. L’utilisateur peut-il **comprendre** la règle **avant** erreur (consigne visible) ?
3. Le message d’erreur est-il **explicite** et **associé** au champ (programme + restitution) ?
4. Existe-t-il une **alternative** (saisie libre + normalisation côté serveur) ?

### Illustration a11yNot

**Aucune démo dédiée** (badge *situation*). Liens Nots **indirects** éventuels : formulaires, labels (ex. F68-*), si pertinents — **partiel**.

### Preuve si constat

Captures parcours complet, extrait HTML du `pattern` / `maxlength` / message d’erreur, test clavier + lecteur d’écran sur le message.

### Piste de correction ( générique )

- Assouplir la contrainte ; normaliser en back-office.
- Associer `aria-describedby` à la consigne ; `aria-invalid` + message lié au champ.
- **Validation humaine** obligatoire — pas de template « conforme RGAA » unique.

### Limites

- Pas de verdict depuis a11yNot ; pas de conseil juridique (obligations identité, etc.).
- Versions RGAA : comparer libellés **4.1** vs **4.1.2** sur DesignGouv si la mission l’exige.

---

## Exemple 3 — Fiche **ACT** (planifié) — lien non vide `c487ae`

*Page `content/accompagnement/act-c487ae.md` (FR) ou overlay — base Not F89 **non modifiée**.*

### En bref

Règle ACT : tout **lien** dans l’arbre d’accessibilité doit avoir un **nom accessible** non vide. Aide à interpréter un **failed** d’outil — **ne prouve pas** seule la conformité 2.4.4 / 4.1.2 sur le site.

### Toujours visible

- [Règle W3C c487ae](https://www.w3.org/WAI/standards-guidelines/act/rules/c487ae/) (canonique)
- `failed` → indice sur SC liés ; `passed` → **autres tests RGAA nécessaires**
- Tests RGAA typiques : thème **Liens** / **Composants** (liste à renseigner depuis DesignGouv)

### Détail (repliable en implémentation)

- Applicabilité ACT (sémantique link, arbre a11y)
- Pièges : `area` hors `map`, rôles présentation, faux positifs AT
- Not proche : **F89** (si illustration) — **partiel**

---

## Comparer les options d’**application technique**

| Option | Touche base Not ? | Effort | Contribution | Index par test RGAA |
| --- | --- | --- | --- | --- |
| **A — Enrichir seulement `nots.yaml` + partial WCAG** | Non (si partial étendu) | Moyen — unifier WCAG/outils | Déjà habitué | Possible via champs |
| **B — YAML prose + partial** | **Non** | Moyen | Abandonné au profit du Markdown i18n | — |
| **C — Section localisée seulement** | Non | Faible au début | Markdown classique | Manuel |
| **D — Mix B + C** | **Non** | Progressif | YAML sur Nots ; MD pour situations | **Recommandé** |

**Choix retenu : D** — voir [ARCHITECTURE-OPTION-D-I18N.md](ARCHITECTURE-OPTION-D-I18N.md).

| Volet D | Implémentation retenue |
| --- | --- |
| Overlay Not | **`content/accompagnement/nots/f65.md`** (FR) ; **`content/en/guidance/nots/f65.md`** (EN) — pas YAML prose |
| Situations / ACT | Même section, **slug de dossier traduit par langue** |
| Liaison Not | Partial `fiche-accompagnement.html` + `GetPage` via `Site.Params.sectionFiches` |
| Index RGAA | `data/a11ynot/rgaa_index.yaml` — **ids et coverage seulement** |
| Multilingue | Hugo `languages` + `translationKey` ; UI dans `i18n/` |

Les exemples YAML plus haut dans ce document restent **schémas indicatifs** pour les champs ; la **rédaction** vit en Markdown.

---

## Prochaines étapes (implémentation — planifié)

1. `fiche-accompagnement.html` + `content/accompagnement/nots/f65.md` (pilote).
2. `i18n/fr.yaml` (libellés de sections).
3. **contrainte-format-identite** sous `content/accompagnement/`.
4. **Ne pas** modifier `w3-f65.md` (sauf rot technique, ticket à part).

---

## Arbitré (voir architecture)

- ~~YAML vs MD pour overlays~~ → **Markdown par langue**
- ~~Slug URL unique~~ → **section localisée** : FR `accompagnement`, EN `guidance` (autres langues : même principe)
- ~~Option 1 vs 2 UX~~ → **standard (2)**
