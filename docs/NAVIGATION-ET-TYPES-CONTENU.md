# Navigation et types de contenu — a11yNot FR

Document de **référence** pour ne pas confondre Not, Support (notes, ACT, situations) et index RGAA. Complète **[CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md)**.

En cas de doute sur le site : **ce fichier** + page [Support](../content/support/_index.md) + [Guide auditeur](../content/auditor-guide.md).

## Une règle simple

| Question | Réponse |
| --- | --- |
| Où commence-t-on ? | **Support** (ACT, note, situation) ou **critère WCAG** — pas « Not d’abord » par défaut. |
| WCAG vs RGAA sur le site ? | **WCAG + ACT** = canon ; **RGAA** = **lookup** test → ressources (mission France). |
| Lien WCAG ↔ RGAA ? | **Techniques** (failures Fxx) et **ACT** — pas deux grilles naviguées en parallèle. |
| Not et note Support ? | **Une** note Markdown, **deux URLs** ; contenu auditeur **identique** sur Not (section intégrée) et page Support. |
| Situation pour chaque test RGAA ? | **Non** — seulement sans Not/ACT/note adaptés. |
| Verdict sur le client ? | **Jamais**. |

## Ordre d’audit (hors site)

Les référentiels WCAG et RGAA ne sont **pas** ordonnés pour le passage d’audit. En pratique : **thème métier** (formulaires, nav…) ou **familles ACT**. a11yNot doit **aider** ces parcours (cible : pages thème ACT), pas imposer la numérotation RGAA ou l’ordre des principes WCAG.

## Les types de contenu Support (+ Not annexe)

### 1. Fiche ACT (`support/act/`) — priorité cible

- **Quoi :** règle **ACT** W3C, test cases, lien vers failure / Not si utile.
- **Quand :** calibration, méthode, **unité de test** plus stable qu’un numéro de test RGAA ou qu’un seul critère WCAG.
- **Rappel :** une règle ACT peut recouper **plusieurs** guidelines WCAG.

### 2. Note Support (`support/notes/`)

- **Clé :** `a11ynot_id` (ex. F65) quand une failure existe.
- **Quoi :** questions sur le **site audité**, preuve, rappel RGAA **optionnel**.
- **URL seule** ou section sous le Not — **même texte** ; ne pas ouvrir les deux si vous êtes déjà sur le Not.

### 3. Situation (`support/situations/`)

- **Quoi :** cas **sans** micro-démo HTML honnête.
- **Quand :** index ou analyse indique **pas** de Not pertinent.

### 4. Révision (`support/revisions/`) — pilote

- **Quoi :** fiche **critère WCAG** (souvent 2.2), gabarit [PROTOCOLE-VERIFICATION-FICHE.md](PROTOCOLE-VERIFICATION-FICHE.md), **sans** Not obligatoire.
- **Quand :** authentification, parcours multi-étapes, sujets où une démo `.rendered-not` serait **trompeuse**.
- **Pas** un moteur « une page par critère WCAG » — contributions au fil de l’eau.

### 5. Not (WCAG ou Outils) — annexe « démo »

- **Quoi :** **failure** illustrée (zone `.rendered-not`) + « Comprendre cet exemple ».
- **Quand :** **voir** la faute, **calibrer** axe/WAVE — **après** ou **à côté** de la fiche ACT/note, pas comme hub obligatoire.
- **Corpus** conservé ; **navigation** en retrait progressif (liste WCAG, lien depuis note/ACT/index RGAA).

## Parcours avec un test RGAA (France, optionnel)

1. **[Grille officielle](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/)** (contractuel).
2. **[Index a11yNot](../content/reference/rgaa/_index.md)** — lookup, pas parcours complet du RGAA sur le site.
3. **Décision :**

```
Test RGAA (officiel)
   │
   ├─ ACT / note listée(s) ? ──► Ouvrir Support (fil principal)
   │                              └─ « Démo Not » si besoin de voir/calibrer
   │
   ├─ Situation seule ? ──► Ouvrir situation
   │
   └─ Rien ? ──► WCAG/ACT W3C ou grille officielle
```

4. **Couverture** (`rgaa_index.yaml`) : `illustration` / `partiel` / `situation` — jamais équivalence test RGAA = tout le critère WCAG.

## Confusions fréquentes

| Perçu | Réalité |
| --- | --- |
| « Parcourir a11yNot comme le RGAA » | **Non** — index partiel + ressources, grille complète **officielle**. |
| « Not et note = deux fiches » | **Une** note, **deux** URLs ; Not ajoute **démo** + encadré court. |
| « WCAG menu = plan d’audit » | **Index par critère** + démos ; l’audit réel suit **ACT / thème**. |
| « RGAA = même niveau que WCAG sur le site » | RGAA = **implémentation** FR ; lien via **techniques / ACT**. |

## Contributions (où documenter quoi)

| Objet | Lieu | Priorité |
| --- | --- | --- |
| ACT | `content/support/act/` | **Haute** |
| Note auditeur | `content/support/notes/` | **Haute** |
| Situation | `content/support/situations/` | Ciblée |
| Not | `content/wcag/…` | Si failure à illustrer |
| Pont RGAA | `data/a11ynot/rgaa_index.yaml` | Chemins ACT/note d’abord |

## Évolutions UX (alignées cadrage)

- Index RGAA : colonne unique « Ressource a11yNot » (ACT/note) + sous-lien Not.
- Page Support : parcours **par thème ACT** (pilotes).
- Bandeaux « fiche sans démo » / « démo optionnelle ».

## Phrase pour se remémorer

**ACT + note = travailler l’audit · Not = voir/calibrer · Situation = sans démo · RGAA = lookup · WCAG/ACT = canon — pas l’ordre de la grille.**
