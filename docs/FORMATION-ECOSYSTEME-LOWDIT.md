# a11yNot en formation — rapport écosystème Lowdit

| Statut | Contenu |
| --- | --- |
| **Fait (constat)** | État du dépôt a11ynotfr, docs repogo/sligo/lowdit-brand lues en mars 2026 |
| **Proposition** | Répartition des rôles, parcours pilote, ajouts minimaux |
| **Décision humaine** | Validation de la répartition ; création formation Sligo/Repogo ; mapping RGAA 11.10.1 |

Document demandé pour cadrer **a11yNot** face à **Sligo** (séance) et **Repogo** (print), sans modifier ces dépôts ni les démos historiques.

---

## 1. Rôle actuel d’a11yNot et public principal

### Rôle (existant, validé dans le dépôt)

**a11yNot FR** est une **source de référence pédagogique spécialisée** en accessibilité numérique pour l’**audit et la formation** :

- **Support** : **ACT** W3C, notes auditeur, situations — fil principal éditorial.
- **Nots** : failures illustrées (corpus ~2016, gelé) — démo / calibration en **annexe**.
- **Référentiels (optionnel)** : lookup **RGAA**, **RAWeb**, **RAAM** (`rgaa_index.yaml`, etc.).
- **Canon** : **WCAG** + **[ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/)** ; lien RGAA via **techniques / ACT**, pas navigation parallèle des grilles.

Sources internes : [PROPOSITION-PROJET.md](PROPOSITION-PROJET.md), [CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md), [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md), [auditor-guide.md](../content/auditor-guide.md).

### Public principal

| Public | Usage typique |
| --- | --- |
| **Auditeur / reviewer** | Calibration outil, comparaison avec un type d’échec, formulation de preuve |
| **Formateur** | Illustration d’un critère ou d’une règle ACT ; amorce de discussion |
| **Étudiant / référent** | Comprendre un mécanisme (nom accessible, alternative image) |
| **Chef de projet** | Vocabulaire et limites (via « En bref », disclaimers) |

**Responsabilité finale** : l’humain sur le **site réel** (preuves, NA, conclusion) — rappelé sur toutes les fiches Support.

---

## 2. Utilité pour un formateur

### Exploitable dès maintenant

| Ressource | Lien type | Usage en séance |
| --- | --- | --- |
| Liste WCAG par critère | `/wcag/` | Parcours « un critère → plusieurs Nots » |
| Not + fiche injectée | ex. `/wcag/w3-f89/` + note | Démo outil + discussion nom de lien |
| Fiches ACT | `/support/act/c487ae/`, `/support/act/23a2a8/` | `failed` / `passed`, limites ACT vs WCAG complet |
| Notes Support | `/support/notes/f65/`, `f89/` | Questions, RGAA optionnel, renvois W3C |
| Situation | `/support/situations/identity-field-format/` | Cas sans faux micro-KO |
| Protocole | [Guide auditeur](../content/auditor-guide.md) | Étapes observation → outil → manuel → preuve |
| Index RGAA partiel | `/reference/rgaa/` | Pont test FR → WCAG → ressources site |
| Parcours d’exemples | Accueil « Exemples à parcourir » | Fil conducteur en 15–20 min |

### Ce qui manque pour **enseigner** un parcours complet

| Manque | Gravité | Où le combler |
| --- | --- | --- |
| **Objectifs pédagogiques** explicites par module | Moyen | **Sligo** (`part`, `statement`, `steps`) + 1 page **a11yNot** « Parcours formateur » |
| **Consignes d’atelier** (durée, groupe, matériel) | Moyen | **Sligo** notes / **Repogo** `workbook` |
| **Exercices notés + corrigés formateur** | Fort pour examen | **Repogo** (`exam`, `exam_key`) — spec déjà dans [repogo/docs/VISION.md](../../repogo/docs/VISION.md) |
| **Quiz interactifs** avec feedback | Fort en salle | **Sligo** (`quiz`) |
| Cas ACT **inapplicable** documentés | Moyen | **a11yNot** (1 case par fiche ACT pilote, ex. `alt=""` décoratif) |
| **Travail sur site réel** (collecte preuve) | Fort | Hors dépôt : mission, audit-kit ; **a11yNot** = modèle de formulation seulement |
| Couverture ACT / WCAG | — | **2 règles ACT** seulement ; ~100 Nots WCAG 2.0 — ne pas simuler un cours exhaustif |

### Répartition recommandée (proposition — non validée formellement)

Alignée avec [repogo/docs/VISION.md](../../repogo/docs/VISION.md) (couplage `formation:`) et [lowdit-brand/brand/PRODUITS.md](../../lowdit-brand/brand/PRODUITS.md) (« a11ynotfr : pédagogie manuelle des Nots »).

| Dépôt | Rôle | Contenu typique |
| --- | --- | --- |
| **a11yNot FR** | **Référence stable** : vérité des contre-exemples, fiches ACT/notes, limites, liens officiels WCAG/ACT/RGAA | Nots, Support, index RGAA partiel, **questions de raisonnement**, énoncés d’exercices *sans* barème |
| **Sligo** | **Mise en scène** : progression, comparaisons, demos live, **quiz** | Présentation `formation: a11ynot-audit-init` miroir des URLs a11yNot |
| **Repogo** | **Supports imprimables** : polycopié, TD, sujet, **corrigé formateur** | `document: workbook` / `exam` / `exam_key`, `sligo_ref` + liens `a11ynot_ref` |
| **Auditeur** | **Décision et preuve** | URL client, captures, tests manuels, grille contractuelle |

**Contradictions / écarts constatés**

| Source | Dit | Écart |
| --- | --- | --- |
| Prompt externe | « exercices courts et **corrigés** » sur a11yNot | **Non implémenté** ; corrigés = plutôt **Repogo** (`exam_key`) pour ne pas mélanger référence publique et barème formateur |
| [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) (ancien libellé) | Index « par test RGAA » comme priorité navigation | **Partiellement fait** (`rgaa_index.yaml`) ; navigation principale reste **WCAG/ACT** ([PROPOSITION-PROJET.md](PROPOSITION-PROJET.md) recentre) |
| Repogo VISION | Types `exam`, `workbook` **cible** | **Pas encore** de formation accessibilité miroir a11yNot en repo repogo (feuille de route) |

**Recommandation** : valider explicitement que **a11yNot ne publie pas les corrigés d’examen** (évite double maintenance et confusion « référence » vs « évaluation »). Les corrigés vivent en **Repogo** (accès restreint côté site si besoin).

---

## 3. Fiches ACT — suffisance pédagogique

### Existant

| Règle | Fiches | Test cases sur site | Inapplicable |
| --- | --- | --- | --- |
| **c487ae** | Nom accessible lien non vide | 1 failed, 1 passed | **Non** documenté sur site |
| **23a2a8** | Image avec nom accessible | 1 failed, 1 passed | **Non** (pourtant central pour 1.1.1 vs décoratif) |

**Points forts** : aperçu visuel + code W3C + note en langage audit + lien Not + sections **Limites** + disclaimer.

**Manques** pour le raisonnement :

- Pas de cas **inapplicable** (ex. lien avec `role="presentation"`, image décorative `alt=""`).
- Pas de slide « **needs further testing** » après `passed` (obligatoire pédagogiquement).
- **Deux règles** ≠ couverture ACT (~80+ règles) ni WCAG — **à afficher clairement** (déjà partiellement sur `/support/act/`).

**Verdict** : suffisant pour **amorcer** une séance outils + nom accessible ; **insuffisant** seul pour un module formation complet.

---

## 4. Parcours pilote court (≈ 90 min, ressources existantes)

| Étape | Objectif | Activité | Ressource a11yNot |
| --- | --- | --- | --- |
| 1 | Distinguer démo pédagogique vs preuve client | Discussion + lire disclaimer | [Guide auditeur](../content/auditor-guide.md), [Support](/support/) |
| 2 | Relier critère WCAG ↔ alerte outil | Lancer axe/WAVE sur Not F89 | [/wcag/w3-f89/](/wcag/w3-f89/), [note f89](/support/notes/f89/) |
| 3 | Comprendre une règle ACT (`failed` / `passed`) | Comparer aperçu + code ; verbaliser nom accessible | [/support/act/c487ae/](/support/act/c487ae/) |
| 4 | Second axe : image et `alt` | Not F65 + ACT 23a2a8 ; **limites** (décoratif vs informatif) | [/wcag/w3-f65/](/wcag/w3-f65/), [/support/act/23a2a8/](/support/act/23a2a8/) |
| 5 | RGAA ≠ WCAG terme à terme | Lire une ligne du tableau RGAA ; ouvrir lien officiel | [/reference/rgaa/](/reference/rgaa/) |
| 6 | Situation sans micro-KO | Questions sur formulaire | [/support/situations/identity-field-format/](/support/situations/identity-field-format/) |
| 7 | **Audit réel** | Consignes : 1 page externe, capture, 1 test manuel, **sans** conclure depuis a11yNot | Hors site (URL choisie par formateur) |

**Sligo (à créer, hors ce dépôt)** : slides `compare` (outil vs manuel), `steps` (protocole guide auditeur), `quiz` (passed ACT = conformité ? → non).

**Repogo (à créer)** : feuille d’exercices étape 7 + corrigé formateur (barème observation / preuve, pas NC simulée).

---

## 5. Ajouts minimaux proposés (a11yNot uniquement)

Sans toucher aux `.rendered-not` historiques :

| Ajout | Type | Priorité |
| --- | --- | --- |
| Page **`content/formateur.md`** (ou section guide) : objectifs du parcours pilote + liens Sligo/Repogo *à venir* | Doc | P1 |
| Bloc **« Après un passed ACT »** (2–3 phrases) sur chaque fiche ACT | Contenu | P1 |
| **1 cas inapplicable** par fiche ACT pilote dans `act_test_cases.yaml` | Données + shortcode | P2 |
| Encart **« Couverture ACT »** sur `/support/act/_index.md` (2 règles, lien catalogue W3C) | Contenu | P1 (fait partiellement) |
| **`docs/INTERFACES-SLIGO-REPOGO.md`** : champs `formation:`, `a11ynot_ref`, `sligo_ref` | Doc interface | P2 |
| Exercices **énoncés seuls** (Markdown) dans `docs/formation/` — pas de corrigé public | Doc | P3 |

**Hors a11yNot** (documenter seulement) : deck Sligo + workbook Repogo liés par `formation: a11ynot-audit-init-v1`.

---

## 6. Schéma — chaîne pédagogique

```mermaid
flowchart TB
  subgraph sources["Sources normatives (officielles)"]
    WCAG["WCAG W3C"]
    ACT["ACT Rules W3C"]
    RGAA["RGAA FR (option)"]
    EN["EN 301 549 (option EU)"]
  end

  subgraph a11ynot["a11yNot FR — référence pédagogique"]
    NOT["Nots .rendered-not"]
    SUP["Support: notes, ACT, situations"]
    REF["reference/ index partiel"]
  end

  subgraph sligo["Sligo — séance"]
    DECK["Slides: steps, compare, quiz"]
  end

  subgraph repogo["Repogo — print"]
    WB["workbook / exam"]
    KEY["exam_key formateur"]
  end

  subgraph humain["Auditeur / apprenant"]
    SITE["Site réel audité"]
    PREUVE["Preuves + conclusion"]
  end

  WCAG --> NOT
  WCAG --> SUP
  ACT --> SUP
  RGAA -.-> REF
  EN -.-> WCAG

  NOT --> DECK
  SUP --> DECK
  REF --> DECK

  DECK --> WB
  SUP --> WB
  WB --> KEY

  DECK --> SITE
  WB --> SITE
  SITE --> PREUVE

  PREUVE -->|"Décision humaine"| PREUVE
```

*Les flèches pointillées RGAA/EN : ponts optionnels, pas équivalence terme à terme avec WCAG.*

---

## 7. Verdict usage en formation

| Question | Réponse |
| --- | --- |
| a11yNot utilisable en formation ? | **Oui**, comme **banque de cas** et **référence** (fiabilité des contre-exemples, disclaimers, liens W3C). |
| Suffisant seul pour un cours ? | **Non** — manquent progression, quiz, imprimables, atelier site réel structuré → **Sligo + Repogo**. |
| Risque de sur-promesse ? | **Oui** si on laisse croire que 2 ACT + index RGAA partiel = référentiel complet → **garder les encarts de couverture**. |

---

## 8. Prochaines étapes (priorité)

1. **Décision humaine** : valider répartition a11yNot / Sligo / Repogo (corrigés côté Repogo).
2. **a11yNot P1** : encarts couverture ACT + section « passed ≠ conformité » ; page formateur avec parcours pilote (lien vers ce doc).
3. **Sligo P1** : deck pilote 7 étapes, `quiz` sur passed/failed ACT.
4. **Repogo P2** : workbook + exam_key miroir (spec VISION existante).
5. **a11yNot P2** : cas ACT inapplicable ; vérifier mapping **RGAA 11.10.1** ↔ 3.3.2 sur [critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) (**à vérifier** — entrée index communautaire).
6. **Interface** : documenter `formation:` + URLs stables a11yNot pour les decks.

---

## 9. Décisions humaines requises

- Valider ou infirmer : **corrigés d’exercices hors a11yNot** (Repogo privé / restreint).
- Lancer ou non une **formation Sligo** `a11ynot-audit-init-v1` (identifiant, calendrier).
- Politique **RGAA** : le test **11.10.1** dans `rgaa_index.yaml` est-il le bon ancrage pour la situation formulaire ? (**à vérifier** contre source officielle).
- Niveau d’ambition **ACT** : combien de règles supplémentaires indexer avant de promouvoir « formation ACT » ?

---

*Rapport rédigé dans a11ynotfr uniquement ; repogo, sligo, lowdit-brand non modifiés.*
