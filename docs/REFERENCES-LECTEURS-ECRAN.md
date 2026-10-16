# Lecteurs d’écran et exigences WCAG / RGAA

> **Statut :** cadre éditorial a11yNot (2026-10-16). **Informatif** — pas de verdict, pas de copie intégrale des tables externes.

## Ce que la norme exige (et ce qu’elle ne garantit pas)

**WCAG** et **RGAA** décrivent des exigences **côté contenu et interface** (nom accessible, structure, clavier, alternatives textuelles, etc.). Ils **ne certifient pas** qu’un couple **navigateur × lecteur d’écran × OS** annoncera un résultat identique sur tous les sites.

| Couche | Rôle en audit | a11yNot |
| --- | --- | --- |
| **Exigence WCAG / test RGAA** | Ce qu’il faut vérifier sur le **périmètre client** | Questions, tests, modèle de remontée |
| **Support HTML / ARIA (navigateur)** | Interprétation du DOM, rôles, états | Renvois lookup (TetraLogical) |
| **Comportement AT** | Annonce, navigation par titres/landmarks, modes | **Veille** + essais **sur le client** |
| **Conclusion NC / C / NA** | Grille + preuve + auditeur | **Jamais** déduite d’une fiche ou d’une démo Not |

En France, le **test RGAA** reste l’unité opérationnelle ; le lien WCAG passe par techniques, failures et **ACT**. Un essai AT réussi ou raté sur une démo a11yNot **ne remplace pas** la preuve sur l’URL auditée.

## Ressources de lookup (liens externes)

Utiliser ces sources pour **anticiper** des écarts de support, **pas** pour conclure à la conformité.

### TetraLogical — HTML et lecteurs d’écran

- [Screen reader HTML support](https://tetralogical.com/blog/2022/11/28/screen-reader-html-support/) — articles et mises à jour sur le support des éléments HTML.
- [Screen reader HTML support lookup](https://tetralogical.com/blog/2022/11/28/screen-reader-html-support/) — point d’entrée vers les **lookups** par élément / attribut (consulter la page et les outils liés sur tetralogical.com ; **ne pas** republier les tableaux complets ici).

**Usage a11yNot :** citer le **principe** (« tel pattern peut être mal annoncé sur tel AT ») avec lien ; l’auditeur **reproduit** sur le site client avec la combinaison AT prévue par la mission.

### TetraLogical ACL — compatibilité documentée

- [ACL — Compatibility](https://tetralogical.com/resources/accessible-components-library/compatibility/) — compatibilité **informative** par composant ACL (NVDA, JAWS, VoiceOver, etc.).

**Avertissement ACL (obligatoire si citation)** : bibliothèque interne TetraLogical, **pas** un design system prêt pour la production — **tester dans votre contexte** ([page ACL](https://tetralogical.com/resources/accessible-components-library/)).

a11ynot **n’exécute pas** les tests ACL ; les fiches composants ([CAS-COMPOSANTS-ACL.md](CAS-COMPOSANTS-ACL.md)) indiquent surtout **auto vs manuel** et renvoient vers ACL pour le détail AT.

### Veille — Adrian Roselli

Articles et retours terrain (patterns, pièges ARIA, tests AT) : [adrianroselli.com](https://adrianroselli.com/) — **liens externes uniquement** ; pas de reprise substantielle d’articles dans a11yNot.

## Comment intégrer l’AT dans une fiche Support

Section **Lecteurs d’écran (informatif)** du gabarit [PROTOCOLE-VERIFICATION-FICHE.md](PROTOCOLE-VERIFICATION-FICHE.md) :

1. **Quoi écouter / parcourir** (ex. image ignorée, nom vide, double annonce).
2. **Combinaison minimale** à documenter en mission (ex. NVDA + Firefox, VoiceOver + Safari).
3. **Limite** : résultat AT = **indice** pour la rédaction de preuve, pas statut RGAA.

Checklist formation (grille par composant, non dupliquée) : voir renvoi dans [`../../lowdit-brand/docs/ACCESSIBILITY-REFERENCES.md`](../../lowdit-brand/docs/ACCESSIBILITY-REFERENCES.md).

## Pont Audit Kit (signal vs confirmed)

| Niveau | Source | Statut typique |
| --- | --- | --- |
| Alerte outil / règle ACT sur **URL client** | Scanner, ACT, Playwright | **Signal** — à qualifier |
| Proposition texte / lien pédagogique | Fiche a11yNot (`remediationRef`, brouillon) | **Aide rédaction** — pas `confirmed` |
| Constats avec preuve + validation humaine | Auditeur, date, capture, essai AT **client** | **`confirmed`** (schéma mission) |

Une fiche a11yNot, un *passed* ACT sur une démo, ou une ligne du lookup TetraLogical **ne déclenchent pas** `confirmed`. Voir [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) et [QUALITE-DEMOS-ET-CORRECTIONS.md](QUALITE-DEMOS-ET-CORRECTIONS.md).

## IA et outils automatiques

Les assistants et générateurs **ne sont pas** moteur de vérité pour WCAG, RGAA ou comportement AT. Ils peuvent suggérer des formulations de remontée ou des pistes de test — **relecture humaine** obligatoire avant tout constat dans un dossier mission.

## Disclaimer

Ce document **ne remplace pas** le [référentiel RGAA](https://accessibilite.numerique.gouv.fr/), les [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/) ni la méthode d’évaluation contractuelle. Il **ne constitue pas** un avis juridique.
