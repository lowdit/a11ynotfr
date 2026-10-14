# Cadrage WCAG, techniques, ACT et RGAA

Document de **positionnement** (retours auditeurs, dont échanges publics 2026). Complète [PROPOSITION-PROJET.md](PROPOSITION-PROJET.md) et [NAVIGATION-ET-TYPES-CONTENU.md](NAVIGATION-ET-TYPES-CONTENU.md).

## Ce qu’il faut retenir

1. **WCAG** = exigences orientées **usage** (principes, guidelines, critères de succès). Une même règle de test peut recouper **plusieurs** guidelines (ex. nom accessible d’un lien).
2. **RGAA** = **implémentation opérationnelle** pour la France : **tests** numérotés qui s’appuient sur WCAG, structuration plutôt **technique / thématique** (images, scripts, formulaires…) — utile en **contrat** et en **dev**, pas comme **plan de passage** d’audit.
3. **Lien WCAG ↔ RGAA** : ce ne sont pas deux grilles parallèles à naviguer côte à côte ; le raccord se fait par les **techniques W3C** (succès, **failures** Fxx) et les **[ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/)** — unités de test **plus fines** et **réutilisables** que la table des matières WCAG ou la numérotation RGAA 1→17.
4. **Ni WCAG ni RGAA** ne sont des **outils organisés pour auditeurs** : ce sont des référentiels normatifs. a11yNot FR n’en est pas un non plus : **pédagogie**, **calibration outil**, **aide à la preuve** — sans verdict client.

## Où se place a11yNot FR

| Couche | Rôle sur le site |
| --- | --- |
| **ACT** | Unité de travail **prioritaire** à terme (règle + test cases + questions) |
| **Notes / situations** | Raisonnement auditeur sur un **vrai** site |
| **Failures (Nots)** | **Illustration** d’une technique d’échec W3C — corpus **conservé**, navigation **secondaire** (annexe « démos ») |
| **Index RGAA / RAWeb** | **Lookup** : j’ai le test X → quelles ressources a11yNot ? — pas le fil conducteur du site |

```
Exigence WCAG (critère)
        │
        ├── Techniques W3C (Failure Fxx, techniques suffisantes…)
        │         │
        │         ├── ACT Rule (test atomique, multi-guidelines possible)
        │         └── Not a11yNot (démo optionnelle du failure)
        │
        └── Test RGAA (France) — traduction contractuelle, pas navigation principale
```

## Ordre d’audit : sortir du moule RGAA / WCAG

En pratique, un audit efficace suit souvent un **ordre métier** (formulaires, navigation, médias, composants…) ou des **familles ACT**, pas la numérotation du RGAA ni l’ordre des principes WCAG.

**Orientation produit a11yNot FR** (cible, pas tout implémenté) :

- Proposer des **parcours par thème** ou par **jeu de règles ACT**, pas reproduire la structuration complète RGAA/WCAG.
- Depuis un **test RGAA** en mission France : grille **officielle** d’abord → index a11yNot → **fiche ACT / note / situation** → lien **optionnel** vers la démo Not.
- Enrichir **Support (ACT)** avant d’ajouter des hubs « par critère WCAG » ou « par test RGAA ».

## Formulations utiles / à éviter

| OK | À éviter |
| --- | --- |
| « Le test RGAA s’appuie sur WCAG ; ici on illustre via failure F65 / ACT … » | « Critère RGAA = critère WCAG » (trop simpliste) |
| « Parcours ACT / thème pour gagner du temps en audit » | « Parcourir le site comme le PDF RGAA » |
| « Démo Not pour calibrer l’outil » | « Commencer systématiquement par le Not » |

## Évolution documentaire et site

| Fait / en cours | Cible |
| --- | --- |
| Menu WCAG = liste par critère + Nots | Critère + **lien Support** ; Nots regroupés en **annexe** |
| Index RGAA : colonnes Not + fiches | Privilégier **une** ressource principale (ACT/note), démo en sous-lien |
| Peu de parcours ACT thématiques | Pilotes « liens », « images », « formulaires » (ACT + notes) |

Voir priorités dans [PROPOSITION-PROJET.md](PROPOSITION-PROJET.md).
