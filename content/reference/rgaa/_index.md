---
title: "RGAA"
description: "Lookup test → WCAG, ACT, notes — pas un parcours audit sur ce site."
layout: a11ynot
type: a11ynot
---

## Rôle de cette page

Le **[RGAA](https://accessibilite.numerique.gouv.fr/)** est la grille **française** : des **tests** qui **operationalisent** des exigences **WCAG**. Ce n’est **pas** le fil conducteur d’a11yNot (canon **WCAG + ACT W3C**).

Sur ce site, l’index ci-dessous sert de **lookup** : vous avez un **numéro de test** (mission France) → ressources **ACT**, **notes**, **situations**, lien **optionnel** vers une **démo Not** (failure illustrée).

Le raccord **WCAG ↔ RGAA** se fait par les **techniques W3C** (dont failures) et les **règles ACT**, pas en parcourant deux grilles en parallèle. Voir [cadrage WCAG / ACT / RGAA](https://github.com/lowdit/a11ynotfr/blob/master/docs/CADRAGE-WCAG-RGAA-ACT.md).

Versions **4.x** courantes ; **RGAA 5** — [accessibilite.numerique.gouv.fr](https://accessibilite.numerique.gouv.fr/). Index : **4.1.2** (`data/a11ynot/rgaa_index.yaml`).

## Retrouver un test RGAA

1. [Critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) (**source contractuelle**)
2. Critères **WCAG** du test
3. Ressources a11yNot : [support/act/](/support/act/) · [support/notes/](/support/notes/) · [support/situations/](/support/situations/) · démo [wcag/](/wcag/) si listée

**Légende index :** privilégier **ACT / note / situation** ; **Not** = démo optionnelle. Couverture `illustration` / `partiel` / `situation` — le test RGAA complet reste sur le site officiel.

{{< rgaa-chain >}}

## Exemple

Test **1.1.1** → [note F65](/support/notes/f65/) · [Not F65](/wcag/w3-f65/) (démo).  
Test liens → [ACT c487ae](/support/act/c487ae/) · [note F89](/support/notes/f89/) · [Not F89](/wcag/w3-f89/) (démo).
