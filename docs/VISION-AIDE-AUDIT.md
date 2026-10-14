# a11yNot FR — vision « aide à l’audit » (WCAG / RGAA)

| Libellé | Sens |
| --- | --- |
| **Existant** | Corpus Not (~2016), guide auditeur, index WCAG / outils, **Support** pilote (`/support/`), index RGAA partiel, fiches ACT (aperçu + test cases) |
| **En cours** | Étoffer Support et `rgaa_index.yaml` ; assets démo hérités ; généralisation index autres référentiels **si** contribution |
| **À décider** | Priorité des prochaines règles ACT ; 2ᵉ référentiel indexé (BITV, 508…) |
| **Hors périmètre** | Outil d’audit, verdict sur un site client, miroir intégral RGAA/ACT, conseil juridique |

**Synthèse à jour** : [PROPOSITION-PROJET.md](PROPOSITION-PROJET.md) · [CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md).

**Rappel (2026)** : les tests **RGAA** implémentent WCAG ; le lien éditorial a11yNot passe par **techniques / failures** et **ACT**. Ni WCAG ni RGAA ne sont ordonnés pour le passage d’audit — le site vise **Support + ACT** en entrée, **Nots** en démo annexe, index RGAA en **lookup**.

Le corpus Not **2016 n’est pas modifié** par ce cadrage ; l’**enveloppe éditoriale** et les **fiches** peuvent évoluer.

## Pitch et limites (à afficher côté contenu)

**a11yNot FR** propose des **contre-exemples volontaires** et des **fiches pédagogiques** (Support, ACT) pour **comprendre**, **questionner** et **documenter** une vérification (WCAG d’abord ; RGAA en **option** France). Il **ne prononce pas** de verdict sur un site audité et **ne remplace** ni le [référentiel RGAA](https://accessibilite.numerique.gouv.fr/), ni la méthode d’évaluation, ni le jugement de l’auditeur.

| Notion | Sur a11yNot FR | Sur un site en audit |
| --- | --- | --- |
| **Démonstration volontaire** | Une violation **isolée** dans `.rendered-not` | — |
| **Aide au raisonnement** | Questions, pièges, renvois officiels | Décision de l’auditeur avec **contexte réel** |
| **Résultat de test** (outil, règle ACT) | Calibration « est-ce que mon outil voit **ce type** de problème ? » | Preuve **sur l’URL client**, reproductible |
| **Conclusion d’audit** (NC, C, NA) | **Jamais** — exemples génériques | Rapport / grille, validation humaine |

Formulations à **éviter** : « confirme une non-conformité », « garantit la conformité après correction », « équivalent RGAA » pour un Not.

**Publics visés** (même site, **une fiche**, pas de navigation par persona obligatoire) : auditeur, étudiant, référent accessibilité, chef de projet. Chaque ressource **planifiée** commence par un **niveau accessible** (en bref, pour qui c’est utile), puis **détails techniques** et **limites** — sections repliables seulement si elles améliorent la clarté **et** restent accessibles (pas de contenu essentiel caché sans alternative).

## Problème auditeur (cas chaud)

> Sur un site client, je **doute** sur un **test RGAA** ou un symptôme. J’ai besoin de **questions**, parfois d’un **exemple comparable**, pas d’un verdict automatique.

a11yNot FR reste un **référentiel d’appui** : illustrations, checklists, formulations de preuve — **en complément** de la grille et du contexte réel. Aucune fiche ne **confirme** une NC sur le site audité.

## Ce qu’on conserve (existant)

- **Not** = zone `.rendered-not` avec **une** violation volontaire + Gist / iframe historique.
- Chrome du site conforme ; usage **formation / calibration**, pas preuve sur le client.
- Open source, contributions ciblées ([guide auditeur](../content/guide-auditeur.md) publié).

## Couche Support (en place + extension)

Trois types de ressource ; indexation **WCAG / ACT** en priorité ; **test RGAA** en option via `reference/rgaa/` :

| Type | Statut | Rôle | Démo |
| --- | --- | --- | --- |
| **Not** | Existant | Illustrer un type d’échec ; calibrer l’œil / l’outil | KO volontaire |
| **Fiche note / ACT** | Pilote | Questions, ACT (visuel + extrait W3C), renvois officiels | Overlay ou page `/support/` |
| **Fiche situation** | Pilote | Doute **sans** démo isolée (contexte, processus) | Non |

Modèle de fiche **planifié** (tous publics, structure unique) :

1. **En bref** — langage accessible (chef de projet, étudiant).
2. **Ce que le test RGAA demande** — lien [critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) (libellé officiel, **sans recopie intégrale**).
3. **Questions pour trancher sur le terrain** — applicabilité, NA : **dépend du contexte** ; le détail reste la source officielle.
4. **Illustration** — lien Not / snippet / aucune (badge *illustration partielle*).
5. **Piste de correction (référence)** — **une voie didactique**, non garantie ; caveats.
6. **Limites de cette fiche** — ce qu’elle ne couvre pas (parcours, échantillon, autre test du même critère).
7. **Références** — WCAG SC, techniques, ACT (si fiche ACT), version RGAA visée.

## Indexation RGAA : le **test** comme ancrage

En audit RGAA, l’**unité opérationnelle** est le **test** (ex. critère 1.1, test 5 → **1.1.5**), pas seulement l’intitulé du critère. Les tests portent les renvois **WCAG** et techniques dans le référentiel.

**Relations plusieurs-à-plusieurs** (ne jamais lire comme équivalence ou couverture complète) :

| Lien | Exemple |
| --- | --- |
| 1 Not → plusieurs tests RGAA | Un `img` sans `alt` peut éclairer 1.1.1, pas 1.1.5 (SVG) |
| 1 test → plusieurs Nots / aucun | 1.1.8 (canvas) vs corpus F* historique |
| 1 test → plusieurs Critères WCAG | Via `references` du référentiel officiel |
| 1 Critères WCAG → plusieurs tests RGAA | Contenu non textuel éclaté en tests distincts |

**Navigation planifiée (sobre)** : recherche ou listes **existantes** (WCAG, outils) enrichies de métadonnées `rgaa_tests[]` ; **option** : page index unique listant tests prioritaires (lien DesignGouv par test). **Pas** de parcours séparés par persona.

**Applicabilité et NA** : l’absence de Not, l’absence d’alerte outil sur la démo, ou une fiche « situation » **ne prouvent pas** qu’un test est NA sur le site client. L’évaluation NA / applicable relève de la **méthode d’audit** et du **contexte** ([accessibilite.numerique.gouv.fr](https://accessibilite.numerique.gouv.fr/)).

## Versions du référentiel RGAA

| Version | Usage dans a11yNot FR |
| --- | --- |
| **RGAA 4.1.2** (et évolutions mineures publiées sur DesignGouv) | **Référence par défaut planifiée** pour lier les tests (données structurées d’aide au workspace, ex. `frago/data/rgaa/fr/4.1.2/criteria.json` — **outil interne**, pas miroir officiel) |
| **RGAA 4.1** | Missions ou audits encore calés sur 4.1 : lier la **même URL DesignGouv** avec ancre de version ; si une fiche signale un **écart de libellé** entre versions, le faire sous forme de *note éditoriale* (« vérifier le libellé en vigueur sur DesignGouv »), **sans** qualifier arbitrairement une traduction d’« erronée » |

Ne **pas** dupliquer critères/tests/glossaire dans a11yNot : **liens** + couverture pédagogique (`coverage: illustration | partiel | absent` par **test**).

## Doutes sans démo (pistes éditoriales — non réalisées)

Sujets où un Not isolé **ne suffit pas** ou induirait en erreur ; à traiter en **fiches situation** (planifié), pas en faux micro-KO :

- **Échantillonnage** et représentativité des pages testées.
- **Environnements** (préprod, auth, VPN, contenu derrière login).
- **États dynamiques** (SPA, modales, messages temps réel, chargement différé).
- **Processus** (commande, démarche administrative, parcours multi-étapes).
- **Documents** bureautiques / médias téléchargeables (hors scope du corpus HTML actuel).
- **Applicabilité** thématique (critères non concernés par le service).

Veille communautaire ([liste RGAA Renater](https://groupes.renater.fr/sympa/info/rgaa)) : **thèmes** pour prioriser ces fiches — **pas** d’aspiration ni republication des mails ([sympa/arc/rgaa](https://groupes.renater.fr/sympa/arc/rgaa) consultable pour veille humaine uniquement).

## Connecteur ACT (renvoi)

Voir [CONNECTEUR-ACT.md](CONNECTEUR-ACT.md). Rappel : règles ACT **informatives**, **partielles**, parfois **technologie-spécifiques** ; source canonique W3C. Un **passed** ACT **ne prouve pas** à lui seul la conformité d’un Critères WCAG ni d’un test RGAA.

## Qualité des démos et corrections (renvoi)

Voir [QUALITE-DEMOS-ET-CORRECTIONS.md](QUALITE-DEMOS-ET-CORRECTIONS.md). Une **piste de correction** est un **exemple didactique**, pas une garantie de conformité sur un site réel.

## Lien audit-kit (planifié)

| Usage | a11yNot FR | audit-kit |
| --- | --- | --- |
| Ressource externe | Fiches / Nots par **test** ou id stable | Lien depuis `findings.json` (ex. `remediationRef`) |
| Constats | Modèles de formulation | `status: confirmed` **uniquement** avec auditeur + date + preuve **client** |
| IA / auto | Hors moteur de vérité | `ai-suggestion` ≠ `confirmed` |

Aucun statut `confirmed` ne peut être **déduit** d’une fiche a11yNot, d’un résultat d’outil sur une démo, ou d’une règle ACT.

## Garde-fous déontologiques (éditoriaux)

- Ressource **pédagogique** ≠ audit **contractuel** : ne pas citer a11yNot comme preuve de NC/C sur un site tiers.
- **Preuve** sur le périmètre audité : URL, capture, extrait, test manuel documenté — par l’auditeur.
- **Validation humaine** obligatoire pour toute conclusion dans un dossier mission (audit-kit).
- **Veille** liste RGAA : contributions **volontaires** et **anonymisées** sur GitHub ; pas de scraping de la mailing.
- Ce document **ne constitue pas** un avis juridique sur les obligations d’accessibilité.

## Phrase produit (externe)

« a11yNot FR : contre-exemples WCAG et fiches Support (ACT, auditeur) pour **apprendre**, **calibrer un outil** et **rédiger une preuve** — **sans** conclure à votre place. RGAA et autres grilles : **ponts optionnels**, pas miroir officiel. »

## Prochaines étapes (planifié)

1. Valider version RGAA de référence par défaut (4.1.2) et politique des notes d’écart 4.1.
2. Rédiger **3 fiches situation** pilotes + métadonnées `rgaa_tests[]` sur Nots existants.
3. Index minimal tests prioritaires (liste plate, liens DesignGouv) — **sans** hub lourd.
4. Annonce liste RGAA **après** contenu publiable (accord humain / DINUM si besoin).

## Synthèse existant / planifié

| Existant | Planifié |
| --- | --- |
| Nots + guide auditeur | Fiches auditeur / situation, corrections référence |
| Index WCAG 2.0 | Liens **test RGAA** + couverture partielle |
| — | Connecteur ACT, CI démo, pont audit-kit |
