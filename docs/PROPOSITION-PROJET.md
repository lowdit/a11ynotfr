# a11yNot FR — proposition recentrée (2026)

Document de **cadrage** pour contributions, IA et arbitrage produit. En cas d’écart avec une fiche ancienne du dossier `docs/`, **ce fichier et le README** font référence pour l’état actuel.

## Une phrase

**Règles ACT, fiches auditeur et failures illustrées (Nots)** pour **comprendre**, **calibrer un outil** et **rédiger une preuve** — **sans** verdict sur un site audité.

## Problème utilisateur

Un auditeur (ou apprenant) **doute** sur une exigence WCAG, une alerte d’outil (axe, WAVE…), une **règle ACT**, ou — en France — un **test RGAA**. Il a besoin de **questions**, d’**exemples comparables** et de **liens officiels**, pas d’une machine qui conclut NC/C/NA à sa place.

## Positionnement normatif (WCAG, ACT, RGAA)

Synthèse détaillée : **[CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md)**.

- **WCAG** : exigences côté **utilisateur** ; une règle ACT peut toucher **plusieurs** guidelines.
- **RGAA** : **tests** qui **operationalisent** WCAG en France — structuration plutôt **développement / thématique**, pas un plan d’audit.
- **Lien WCAG ↔ RGAA** : via **techniques W3C** (dont **failures** Fxx) et **ACT**, pas via une navigation « critère RGAA = critère WCAG » en parallèle.
- **Ordre de travail** : en audit, un enchaînement par **thème** ou **ACT** est souvent plus efficace que suivre la table des matières WCAG ou la numérotation RGAA — le site vise à **aider** ces parcours, pas à recopier les grilles.

## Ce que le site est

| Pilier | Rôle | État |
| --- | --- | --- |
| **Support (ACT, notes, situations, composants)** | Unités de **raisonnement** et de **test W3C** ; entrée **composant** inspirée [TetraLogical ACL](https://tetralogical.com/resources/accessible-components-library/) — voir [`CAS-COMPOSANTS-ACL.md`](CAS-COMPOSANTS-ACL.md) | **En cours** — pilotes F65, F89, ACT, 1 situation ; fil composants **proposé** |
| **Canon technique** | **WCAG** + **[ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/)** (W3C) | Priorité de référence |
| **Nots** | Démo d’**une** failure dans `.rendered-not` (corpus ~2016, **gelé**) — **annexe** « voir / calibrer » | Publié — `/wcag/`, `/tools/` |
| **Référentiels** | Index **partiel** (lookup test → ressources) — **RGAA**, **RAWeb**, **RAAM** | Optionnel, pas fil conducteur |
| **Explications WCAG** | Résumés pédagogiques FR (sources W3C) | **Proposition** — [WCAG-FRANCAIS-SIMPLE.md](WCAG-FRANCAIS-SIMPLE.md) |

## Ce que le site n’est pas

- Outil d’audit, moteur ACT, scanner de site client.
- Miroir du RGAA, de la BITV ou d’autres grilles nationales.
- Parcours « je refais le RGAA ou le WCAG page par page » sur a11yNot.
- Preuve de conformité / non-conformité sur un tiers.
- Remplacement du jugement humain, de la méthode d’audit ou du référentiel contractuel.

## Architecture de contenu (implémentée → cible)

**Implémenté aujourd’hui :**

```
WCAG + ACT (W3C)                    ← canon
        │
        ├── support/act/            ← règle ACT + test cases
        ├── support/notes/          ← fiche auditeur (souvent liée à un failure)
        ├── support/situations/     ← sans micro-démo honnête
        ├── Nots                    ← démo failure (souvent liée à note)
        └── reference/rgaa/         ← index test → WCAG → ressources
```

**Cible navigation (progressive) :**

- Entrée **Support / ACT / thème**, pas **Not-first** systématique.
- Index RGAA : **ACT ou note** en lien principal ; **Not** en « démo associée ».
- Parcours pilotes **hors numérotation** RGAA/WCAG (familles ACT).

- Texte des fiches : **Markdown** (PR communautaires).
- Index / ids : **YAML** (`data/a11ynot/`), pas de prose dans les data.
- RGAA officiel : **[Critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/)** (`rgaaTestsURL`).

## RGAA et autres référentiels

- **RGAA** : index **lookup** (`rgaa_index.yaml` + tableau). Unité = **test** (ex. 1.1.1) → critères WCAG, **ACT / note / situation**, démo Not **optionnelle** — couverture **partielle** (`illustration` / `partiel` / `situation`).
- **RAWeb, RAAM** : même **principe** de pont ; maintenance communautaire.
- **Autres grilles** (BITV, 508…) : YAML + page `/reference/…` **si** quelqu’un maintient le mapping.

## ACT et test cases W3C

- Pages ACT : **Test Cases** HTML ; **1–2 par fiche pilote** (`act_test_cases.yaml` + shortcode `act-test`).
- `failed` / `passed` ACT = **calibration** et vocabulaire commun — pas conclusion d’audit.
- **Priorité contributions** : fiches ACT + notes avant multiplication des entrées « par critère WCAG » seules.

## Publics (un seul site, pas de personas séparés)

Auditeur, étudiant, référent, chef de projet : même fiche, structure **En bref** → détail → **Limites** + disclaimer visible. Le gabarit détaillé « connaissance de test » (tests auto/manuel, reproduction client, modèle de remontée, couche AT informative) est dans **[PROTOCOLE-VERIFICATION-FICHE.md](PROTOCOLE-VERIFICATION-FICHE.md)** — pilote [f65.md](../content/support/notes/f65.md).

## Contributions ouvertes

- Fiches **ACT**, **notes**, **situations**.
- Lignes dans `rgaa_index.yaml` (chemins vers ACT/note en priorité).
- Nots (règles strictes `.rendered-not`) — surtout si failure déjà couverte par ACT/note.
- Libellés FR, liens, corrections d’assets **sans** « réparer » la violation volontaire.

## Hors périmètre (stable)

Verdict audit client, CI moteur ACT, traduction des ~84 règles ACT, scraping mailing RGAA, conseil juridique, intégration audit-kit automatique (pont documentaire seulement, planifié).

## Prochaines priorités suggérées (à valider humain)

1. **Support / ACT** : enrichir les règles là où auditeurs et outils convergent.
2. **Parcours par thème ACT** (pilote liens, images, formulaires) — ordre **métier**, pas RGAA 1→17.
3. **Index RGAA** : une ressource principale par ligne ; Not en lien secondaire.
4. **UX** : clarifier Not = démo annexe ; note/ACT = fil principal (voir [NAVIGATION-ET-TYPES-CONTENU.md](NAVIGATION-ET-TYPES-CONTENU.md)).
5. Qualité démo : assets manquants — rotation technique au fil de l’eau.

## Phrase pour une autre IA / partenaire

« a11yNot FR est un site Hugo pédagogique open source : canon WCAG + ACT W3C, fiches Support (ACT, notes auditeur, situations), failures illustrées (Nots, annexe), index RGAA optionnel en lookup. Le site n’émet jamais de verdict de conformité sur un site réel. »

## Docs détaillées (approfondissement)

| Sujet | Fichier |
| --- | --- |
| WCAG, ACT, RGAA (positionnement) | [CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md) |
| Navigation, Not / Support / situation | [NAVIGATION-ET-TYPES-CONTENU.md](NAVIGATION-ET-TYPES-CONTENU.md) |
| Explications WCAG en français simple | [WCAG-FRANCAIS-SIMPLE.md](WCAG-FRANCAIS-SIMPLE.md) |
| Vision auditeur, déontologie | [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) |
| Gabarit fiche test (sans verdict) | [PROTOCOLE-VERIFICATION-FICHE.md](PROTOCOLE-VERIFICATION-FICHE.md), [REFERENCES-LECTEURS-ECRAN.md](REFERENCES-LECTEURS-ECRAN.md) |
| ACT | [CONNECTEUR-ACT.md](CONNECTEUR-ACT.md), [ACT-IN-PROJECT.md](ACT-IN-PROJECT.md), [ACT-TEST-CASES.md](ACT-TEST-CASES.md) |
| Fiches / option D | [ARCHITECTURE-OPTION-D-I18N.md](ARCHITECTURE-OPTION-D-I18N.md), [FICHES-EXEMPLES-ET-OPTIONS.md](FICHES-EXEMPLES-ET-OPTIONS.md) |
| Démos | [QUALITE-DEMOS-ET-CORRECTIONS.md](QUALITE-DEMOS-ET-CORRECTIONS.md) |
