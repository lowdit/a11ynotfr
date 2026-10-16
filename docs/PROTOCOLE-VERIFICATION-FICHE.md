# Gabarit — fiche « connaissance de test » (WCAG / ACT / failure)

> **Statut :** protocole éditorial a11yNot (2026-10-16).  
> **But :** formaliser *ce qu’il faut penser*, *quels tests lancer*, *comment reproduire sur le client* et *comment modéliser une remontée* — **sans** NC, C, NA ni score de conformité.

Cadre produit : [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) · lecteurs d’écran : [REFERENCES-LECTEURS-ECRAN.md](REFERENCES-LECTEURS-ECRAN.md).

## Quand utiliser ce gabarit

- Fiches **Support** : notes (failures Fxx), règles **ACT**, situations, futurs cas composants ([CAS-COMPOSANTS-ACL.md](CAS-COMPOSANTS-ACL.md)).
- **Pas** pour les pages Not seules : le Not reste une démo `.rendered-not` ; la fiche Support porte le raisonnement de test.

## Structure obligatoire (Markdown)

Copier les titres ci-dessous. Adapter le contenu ; ne pas supprimer une section sans expliquer « non applicable » en une phrase dans **Limites**.

### 1. En bref

- Une exigence ou un **type de problème** en langage accessible.
- Public : auditeur, étudiant, référent, chef de projet (**une** fiche, pas de version par persona).
- Rappel : a11yNot **n’émet pas** de verdict sur un site client.

### 2. À prendre en compte

- **Applicabilité** : quand le sujet ne s’applique pas (décoratif, redondant, contrôle natif, etc.) — renvoi officiel, pas décision NA automatique.
- **Pièges** : faux positifs outil, contenu dynamique, SVG/canvas, texte dans l’image, CMS.
- **Lien RGAA (optionnel France)** : numéro de **test** (ex. 1.1.1), couverture `illustration | partiel | absent`, lien [critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) — **sans recopie intégrale**.

### 3. Tests (automatique / manuel + outils)

Tableau ou listes distinctes :

| Type | Exemples | Rôle |
| --- | --- | --- |
| **Automatique** | axe DevTools, WAVE, règle ACT ciblée, requête DOM | **Signal** — calibrer sur Not/ACT si besoin |
| **Manuel** | Images off, zoom 200 %, ordre de tabulation, contraste contextuel | Souvent **nécessaire** pour trancher |
| **AT (informatif)** | NVDA, JAWS, VoiceOver — voir section 6 | Preuve **sur client**, pas sur démo seule |

Indiquer **méthode** (pas seulement le nom d’outil) : quelle page, quel sélecteur, quel état UI.

Pour les familles **composants**, s’inspirer de la logique ACL auto vs manuel ([CAS-COMPOSANTS-ACL.md](CAS-COMPOSANTS-ACL.md)) sans copier les steps.

### 4. Reproduire sur le client

Checklist opérationnelle :

1. **URL** ou écran (état : connecté, modale ouverte, erreur affichée…).
2. **Élément** concerné (capture, extrait HTML **anonymisé**).
3. **Enchaînement** identique à la méthode (outil + manuel + AT si prévu).
4. **Environnement** (navigateur, OS, AT, langue) — celui de la mission.
5. Comparer au **critère / test RGAA / règle ACT** cités — **sans** analogie « comme a11yNot Fxx » comme preuve suffisante.

### 5. Remontée (modèle)

Modèle de formulation pour rapport ou ticket — **exemple**, à adapter au référentiel contractuel :

```text
Contexte : [URL, parcours, état]
Exigence : [WCAG x.x.x / test RGAA x.x.x / règle ACT id]
Observation : [fait mesurable — ex. img informative sans alt]
Preuve : [capture, extrait code, sortie outil, note AT datée]
Gravité / priorisation : [selon grille mission — hors a11yNot]
Piste : [lien technique W3C ou fiche interne — pas garantie de correction unique]
Statut : [proposition auditeur — jamais déduit automatiquement de a11yNot]
```

**Audit Kit :** une fiche peut alimenter `remediationRef` (URL ou id stable) ou un brouillon `remediationDraft` — **signal** et **suggestion IA** restent distincts de `confirmed` (preuve client + validation humaine). Voir [QUALITE-DEMOS-ET-CORRECTIONS.md](QUALITE-DEMOS-ET-CORRECTIONS.md).

### 6. Lecteurs d’écran (informatif)

- Ce qu’un utilisateur **devrait** percevoir si l’exigence est respectée / en échec.
- Renvoi [REFERENCES-LECTEURS-ECRAN.md](REFERENCES-LECTEURS-ECRAN.md) pour lookup TetraLogical et compatibilité ACL.
- **Ne pas** transformer une matrice de support en liste de NC.

### 7. Limites

- Ce que la fiche **ne couvre pas** (autres tests du même critère, parcours complets, médias bureautiques, etc.).
- NA / applicable : **méthode d’audit + contexte**, pas cette page.

### 8. Références

- Liens **W3C** (SC, Understanding, techniques, failures, ACT).
- Règles ACT et test cases sur le site (`/support/act/`) si pertinent.
- Not associé en **lien secondaire** (`/wcag/…`) — démo annexe.

Sections repliables (`<details>`) : autorisées pour exemples HTML **didactiques** uniquement ; ne pas y mettre d’information essentielle sans répétition accessible ailleurs.

## Front matter Hugo (fiches `content/support/`)

Conserver les champs existants (`a11ynot_id`, `wcag_sc`, `rgaa_tests`, `coverage`, etc.). Le corps Markdown suit le gabarit ci-dessus.

## IA — hors moteur de vérité

- L’IA **ne doit pas** attribuer NC/C/NA, remplir `confirmed`, ni présenter une fiche a11yNot comme audit du site client.
- Usage acceptable : brouillon de remontée, liste de questions, traduction pédagogique **relue** contre les sources W3C.
- Toute suggestion normative : **vérifier** sur Understanding WCAG, techniques et, en France, libellé de test RGAA en vigueur.

## Pilote

Fiche de référence appliquant ce gabarit : [content/support/notes/f65.md](../content/support/notes/f65.md) (failure F65, SC 1.1.1).

## Existant vs hors périmètre

| Dans le gabarit | Hors périmètre a11yNot |
| --- | --- |
| Connaissance de test, calibration outil | Moteur de validation, score |
| Modèle de remontée | Conclusion d’audit contractuelle |
| Liens lookup AT | Copie des tables TetraLogical |
| `remediationRef` documenté | `confirmed` déduit d’une fiche |
