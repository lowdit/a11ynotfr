# Qualité des démos, corrections pédagogiques et liens audit / RGAA

| Libellé | Sens |
| --- | --- |
| **Existant** | Nots, CONTRIBUTING, pas de CI démo ni bloc correction publié |
| **Planifié** | Checklist PR, `expected_violations`, corrections référence, index tests RGAA, pont audit-kit |
| **À décider** | CI Axe, emplacement catalogue partagé avec audit-kit |
| **Hors périmètre** | Garantie de conformité, validation automatique RGAA |

Complète [CONNECTEUR-ACT.md](CONNECTEUR-ACT.md) et [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md).

## Pitch : démo, raisonnement, test, conclusion

| Niveau | a11yNot FR | Audit client |
| --- | --- | --- |
| Démo KO volontaire | `.rendered-not` | — |
| Aide au raisonnement | Fiches, questions, corrections **référence** | Grille + contexte |
| Résultat outil / ACT | Calibration sur démo | Preuve sur URL réelle |
| Conclusion NC / C / NA | **Jamais** | Auditeur + méthode |

Une **piste de correction** illustre **un** moyen fréquent de lever **un** type de problème ; elle **ne garantit pas** la conformité au **test RGAA** ni au critère, surtout si d’autres tests du même critère ou le contexte (contenu, NA) s’appliquent.

## Deux familles de problèmes sur une fiche Not

| Type | Volontaire ? | Action |
| --- | --- | --- |
| **A — Violation pédagogique** | Oui | Documenter ; correction référence **optionnelle planifiée** |
| **B — Rot technique** | Non (404, Gist mort, iframe cassée) | **Corriger** — la démo doit rester **montrable** |

[CONTRIBUTING.md](../CONTRIBUTING.md) : ne pas réparer la violation volontaire ; **B = maintenance**.

## Procédure de test (planifié / partiellement manuel aujourd’hui)

Objectif : l’exemple **se charge** et reste **exploitable en formation** ; la zone démo **reste non conforme** volontairement.

### Niveau 1 — Manuel (revue PR)

1. Ouvrir la fiche Not (build Hugo local).
2. Zone démo visible ; pas d’erreur **bloquante** (rot technique).
3. Gist cohérent avec la démo (vérification manuelle — hors CI v1).
4. Chrome du site sans régression a11y **hors** `.rendered-not`.
5. Outil auto : alerte **attendue** dans la démo ; pas d’alerte surprise sur le chrome.

### Niveau 2 — CI (planifié)

| Contrôle | Succès |
| --- | --- |
| Build Hugo | exit 0 |
| GET demos `*-special.html` référencés | 200 |
| GET pages Not (liste générée) | 200 |
| Link checker assets locaux | pas de 404 |
| Axe (option) | Violations attendues documentées (`expected_violations` — planifié) |

### Niveau 3 — Relecture auditeur

- Violation alignée avec le **test / règle** annoncé (pas seulement le titre de critère).
- Snippet **minimal** (une cause principale).

## Corrections pédagogiques (planifié)

### Modèle de contenu (indicatif)

```yaml
corrections:
  F65:
    summary_fr: "Exemple : alternative textuelle pour une image informative."
    fix_snippet: |
      <img src="chart.png" alt="Évolution des ventes 2020–2024 : +12 %." />
    techniques_w3c: ["H37", "G94"]
    rgaa_tests: ["1.1.1"]   # ancrage test, pas seulement critère 1.1
    rgaa_version_ref: "4.1.2"
    caveats_fr:
      - "Image décorative : autre cas (alt vide, etc.) — voir tests RGAA du critère 1.2."
      - "Graphique complexe : autres exigences possibles (données, description longue)."
    reviewed_at: null
```

### Présentation (planifié)

- Bloc **« Piste de correction (référence didactique) »** sous la fiche — repliable **si** le contenu principal reste complet sans interaction.
- Mention obligatoire : *à adapter au contexte ; ne constitue pas une validation de conformité.*

### Règles éditoriales

- Une voie principale + `caveats` si plusieurs conformités possibles.
- Ne pas écrire « conforme RGAA » / « NC confirmée » pour le cas générique.

## Index RGAA par **test** (planifié)

### Principes

- **Ancrage** : test RGAA (ex. 1.1.5), pas le seul libellé du critère 1.1.
- **Navigation** : enrichir listes **existantes** (WCAG, outils) avec `rgaa_tests[]` ; index **plat** optionnel (tests prioritaires + lien [DesignGouv](https://design.numerique.gouv.fr)) — **pas** de hub lourd obligatoire.
- **Relations** : voir [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) (plusieurs-à-plusieurs ; pas d’équivalence).

### Versions RGAA

- Référence par défaut **planifiée** : **4.1.2** (ou version courante DesignGouv).
- Audits **4.1** : même lien officiel ; note « vérifier libellé de test en vigueur » si écart connu entre versions — **sans** affirmer qu’une traduction est fausse sans source officielle ou erratum.
- **Ne pas recopier** le référentiel : liens + glossaire DesignGouv.

### Applicabilité et NA

- `coverage: illustration | partiel | absent` par **test**.
- Absence de Not ou alerte sur la démo **n’implique pas** NA sur le site audité.
- Les NA se décident dans le **dossier d’audit** ([méthode RGAA](https://design.numerique.gouv.fr)), pas sur a11yNot.

## Doutes sans démo (pistes éditoriales — planifié)

Fiches **situation** (sans `.rendered-not` KO), alignées [VISION-AIDE-AUDIT.md](VISION-AIDE-AUDIT.md) :

- Échantillonnage, environnements, dynamique, processus, documents, applicabilité thématique.

**Non couvert aujourd’hui** — liste de sujets, pas contenu publié.

## Lien audit-kit (planifié)

Catalogue de **propositions** uniquement :

| a11ynotfr | audit-kit |
| --- | --- |
| Id stable, texte relu | `remediationRef`, `remediationDraft` |
| KO + correction référence | Constats `confirmed` + preuve **client** |

Extension proposée de [`findings.schema.json`](../../lowdit-audit-kit/templates/mission/findings.schema.json) :

```json
"remediationRef": { "type": "string" },
"remediationDraft": { "type": "string" }
```

- `ai-suggestion` ou template peut pré-remplir un **brouillon** — **jamais** `confirmed` sans auditeur, date et preuve.
- Aucune fiche a11yNot, correction type ou alerte outil sur une démo **ne déclenche** `confirmed`.

Catalogue partagé (`packages/remediation-catalog/` ou équivalent) — **à créer** seulement après ~20 entrées relues.

## Garde-fous déontologiques

- Ne pas présenter a11yNot comme preuve dans un rapport contractuel.
- Distinguer **signal** outil, **proposition** catalogue et **constat validé**.
- Veille [liste RGAA](https://groupes.renater.fr/sympa/info/rgaa) : thèmes pour fiches **anonymes** ; **pas** republication de fils.
- Pas de conseil juridique dans ce document.

## Ordre de mise en œuvre (planifié)

| Phase | Livrable |
| ---: | --- |
| 1 | Checklist PR dans CONTRIBUTING |
| 2 | 5 Nots pilotes : correction + `expected_violations` |
| 3 | CI demos + build |
| 4 | `rgaa_index.yaml` par **test** (couverture partielle) |
| 5 | Pont audit-kit après stabilisation M1 |

## Existant vs planifié

| Existant | Planifié |
| --- | --- |
| Nots, guide auditeur | Corrections, CI, index tests RGAA |
| Pas de `remediationRef` | Catalogue + audit-kit |
