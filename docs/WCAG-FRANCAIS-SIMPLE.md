# Critères WCAG en français simple — proposition éditoriale

| Statut | Contenu |
| --- | --- |
| **Existant** | Noms français de plusieurs critères WCAG, Nots historiques et fiches Support ciblées |
| **Proposition** | Ajouter des explications courtes, en français simple, pour aider à comprendre certains critères |
| **À décider** | Pilote, critères prioritaires, relecture éditoriale et éventuelle reprise en formation Sligo / Repogo |

Cette proposition s’inspire de ressources qui expliquent les WCAG critère par critère en langage accessible, comme [WCAG in Plain English — Input Modalities](https://aaardvarkaccessibility.com/wcag-guideline/input-modalities/). Elle ne propose ni traduction officielle ni copie de cette ressource.

## Besoin

Les noms officiels des critères et les descriptions techniques sont nécessaires pour référencer précisément une exigence. Ils ne suffisent pas toujours à un débutant, à un formateur ou à un auditeur qui cherche rapidement à comprendre **ce que le critère demande concrètement**.

a11yNot pourrait ajouter une couche de médiation : une explication simple reliée au critère officiel, aux Nots qui l’illustrent, aux fiches ACT pertinentes et, si utile, aux tests d’un référentiel national.

## Place dans le projet

Les explications de critères complètent les ressources existantes sans les remplacer :

| Ressource | Question à laquelle elle répond |
| --- | --- |
| **Critère WCAG officiel** | Quelle exigence normative fait foi ? |
| **Explication en français simple** | Comment comprendre l’idée générale du critère ? |
| **Not** | À quoi peut ressembler un échec volontaire précis ? |
| **Règle ACT** | Quel test reproductible porte sur un cas plus circonscrit ? |
| **Test RGAA ou autre référentiel** | Quelle vérification prévoit la grille utilisée dans cette mission ? |
| **Auditeur** | Le critère s’applique-t-il au site réel, quelles preuves recueillir, et quelle conclusion tirer ? |

Un critère WCAG peut couvrir plusieurs situations et nécessiter plusieurs vérifications. Une explication, un Not, une règle ACT ou un test automatisé ne suffisent donc pas nécessairement à établir sa conformité.

## Modèle proposé pour une fiche

1. **En une phrase** — idée centrale, avec des mots courants.
2. **Concrètement** — ce que cela change pour une personne qui utilise le service.
3. **Exemples** — un exemple qui semble satisfaire l’idée et un cas problématique, si ces exemples sont exacts et utiles.
4. **Comment examiner le cas** — questions ou gestes de vérification ; préciser si un contrôle manuel est nécessaire.
5. **Limites et exceptions** — ce que le résumé ne permet pas de décider, cas particuliers et éventuel besoin de contexte.
6. **Ressources liées** — intitulé et lien vers le critère officiel W3C, Nots, règles ACT et tests RGAA associés, avec leur niveau de couverture.

La partie courte reste visible en premier ; les détails techniques peuvent suivre. Le numéro et le titre officiel du critère restent affichés à côté du résumé.

## Règles éditoriales

- Écrire une **paraphrase pédagogique originale**, en français simple ; ne pas présenter le texte comme traduction officielle du W3C.
- Garder le titre, le numéro, le niveau et les versions WCAG concernées selon la source officielle.
- Lier directement la source W3C canonique et dater la revue éditoriale.
- Séparer les faits normatifs, l’explication simplifiée et les exemples inventés.
- Ne pas convertir automatiquement un critère en checklist exhaustive ni en procédure de verdict.
- Étiqueter les liens vers Not, ACT ou RGAA comme **illustration**, **couverture partielle** ou **lien connexe** ; éviter toute fausse équivalence.
- Préciser qu’un contrôle automatique peut fournir un signal, mais ne tranche pas à lui seul tous les cas.
- Faire relire chaque fiche par une personne compétente en accessibilité avant publication ; idéalement, vérifier la compréhension auprès d’un apprenant non spécialiste.
- Respecter les droits de réutilisation : citer les sources et rédiger le contenu a11yNot sans reprendre de longs passages d’une ressource tierce.

## Pilote en cours (2026-10-16)

Première fiche **Révision** publiée sur le site (gabarit connaissance de test, pas résumé « français simple » seul) :

- [Authentification accessible — 3.3.8 / 3.3.9](../content/support/revisions/authentification-accessible.md) (`/support/revisions/authentification-accessible/`)

Les futures explications « en une phrase » pour ces SC peuvent **renvoyer** vers cette fiche pour la partie tests / remontée.

## Pilote proposé (couche résumé)

Ne pas rédiger d’emblée une fiche pour chaque critère. Choisir **trois critères** qui :

- reviennent souvent dans les questions de formation ou d’audit ;
- peuvent être expliqués sans ambiguïté majeure en quelques phrases ;
- ont des exemples ou ressources a11yNot pertinents, ou permettent d’indiquer clairement qu’il n’y en a pas.

Le critère **2.5 — Modalités d’entrée** de la ressource AAArdvark peut inspirer un essai de structure, mais le premier pilote doit être vérifié contre les textes WCAG officiels et tenir compte des versions et niveaux : les critères regroupés sous une même guideline n’ont pas tous le même niveau ni les mêmes conditions.

Évaluer le pilote avec trois questions :

1. Une personne débutante peut-elle reformuler l’idée du critère ?
2. Un auditeur comprend-il ce que le résumé ne permet pas de conclure ?
3. Les liens vers exemples et sources évitent-ils de confondre critère, cas ACT et test RGAA ?

## Répartition avec Sligo et Repogo

- **a11yNot** conserve les explications de référence, les exemples, les limites et les liens normatifs.
- **Sligo** peut assembler ces ressources dans une progression de cours, avec questions et quiz ; il renvoie vers la fiche canonique a11yNot.
- **Repogo** peut produire un support imprimable ou un cahier d’exercice dérivé du parcours, avec le corrigé formateur séparé si nécessaire.

Ce partage est une **proposition** à valider dans l’écosystème. Il ne suppose pas que les intégrations Sligo/Repogo soient déjà réalisées.

```mermaid
flowchart LR
  W["W3C — texte WCAG officiel"] --> A["a11yNot — explication simple et limites"]
  A --> N["Nots — exemples d’échec ciblés"]
  A --> T["ACT / RGAA — liens et couverture partielle"]
  A --> S["Sligo — séance, progression, quiz"]
  S --> R["Repogo — polycopié, exercices, corrigé formateur"]
  S --> H["Apprenant — mise en pratique sur un site réel"]
  R --> H
  H --> D["Auditeur — preuves et conclusion humaines"]
```

## Hors périmètre

- Traduire ou recopier intégralement les WCAG, le RGAA ou le catalogue ACT.
- Garantir qu’un résumé couvre tous les cas d’un critère.
- Déduire un résultat d’audit, un statut conforme/non conforme ou une applicabilité.
- Construire ici un cours complet, un moteur de test ou un système d’examen.

## Prochaines décisions

1. Valider le principe de résumés pédagogiques distincts du texte normatif.
2. Choisir trois critères pilotes et une personne de relecture.
3. Décider ensuite si leur contenu est suffisant pour être réutilisé par Sligo et Repogo.
