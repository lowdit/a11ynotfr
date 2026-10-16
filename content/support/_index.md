---
title: "Support de test"
description: "Règles ACT (W3C), notes auditeur, situations — fil principal ; démos Not en annexe."
layout: list
menus:
  main:
    name: Support
    weight: 5
---

## Fil conducteur

1. **[Support](/support/)** — **ACT**, **notes**, **situations** (raisonnement et tests W3C).  
2. **WCAG** — exigences et critères (canon) ; liste des démos Not en **annexe** utile pour voir / calibrer.  
3. **RGAA** (optionnel France) — [index lookup](/reference/rgaa/), pas un parcours « refaire la grille » sur ce site.

Le lien fin **WCAG ↔ test RGAA** passe par les **techniques** (failures) et **ACT**, pas par deux menus parallèles. Détail : [cadrage WCAG / ACT / RGAA](https://github.com/lowdit/a11ynotfr/blob/master/docs/CADRAGE-WCAG-RGAA-ACT.md).

## Not vs note — même contenu auditeur, rôles différents

| | **Note / ACT** | **Not** |
| --- | --- | --- |
| **Rôle** | Travailler comme en audit (questions, preuve, ACT) | **Voir** la failure, calibrer un outil |
| **Quand** | **En premier** en général | Si besoin de démo ou calibration |

La note seule (`/support/notes/f65/`) = le bloc « Fiche auditeur » sur le Not — **inutile** d’ouvrir les deux.

## Les trois types sous Support

| Type | Dossier | Usage |
| --- | --- | --- |
| **ACT** | [Règles ACT](/support/act/) | Unité de test W3C — **priorité** |
| **Note** | [Notes](/support/notes/) | Fiche auditeur liée à une failure (F65, F89…) |
| **Situation** | [Situations](/support/situations/) | Sans Not honnête — rare, volontairement |
| **Révision** | [Révisions WCAG](/support/revisions/) | Critère transverse (souvent WCAG 2.2) — **sans** Not obligatoire |

[Navigation et types de contenu](https://github.com/lowdit/a11ynotfr/blob/master/docs/NAVIGATION-ET-TYPES-CONTENU.md)

## Test RGAA en mission

1. Grille [officielle](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/).  
2. [Index partiel](/reference/rgaa/) → ouvrir **ACT / note / situation** listés.  
3. **Démo Not** seulement si vous devez **voir** ou **calibrer** — pas par défaut.

### Pilotes

- [ACT c487ae](/support/act/c487ae/) · [Note F89](/support/notes/f89/) · [Not F89](/wcag/w3-f89/) (démo)
- [ACT 23a2a8](/support/act/23a2a8/) · [Note F65](/support/notes/f65/) · [Not F65](/wcag/w3-f65/) (démo)
- [Situation format identité](/support/situations/identity-field-format/) (test 11.10.1 — sans Not)
- [Révision — Authentification accessible](/support/revisions/authentification-accessible/) (WCAG 3.3.8 / 3.3.9)

[Parcours formateur](/formateur/) · [Guide auditeur](/auditor-guide/) · [Contribuer](/contribute/).
