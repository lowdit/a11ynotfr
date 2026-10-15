# Cas pratiques composants — inspiration ACL

> **Statut : PROPOSÉ** (2026-10-15). Complète [`PROPOSITION-PROJET.md`](PROPOSITION-PROJET.md).  
> Référence méthode : [TetraLogical Accessible Components Library (ACL)](https://tetralogical.com/resources/accessible-components-library/).

## Positionnement

a11yNot **n’exécute pas** les tests ACL et **ne conclut pas** sur la conformité d’un site (Lowdit ou client).

Ce fil éditorial ajoute une **entrée par composant d’interface** (menu, modale, champ…) pour :

- relier **WCAG / ACT / failures** à un objet concret ;
- indiquer ce qui est **auto vs manuel** (comme les [test steps ACL](https://tetralogical.com/resources/accessible-components-library/test-steps/)) ;
- renvoyer vers la **checklist Equalize** ([`accessibility-courses/doc/`](../../accessibility-courses/doc/)) et vers la **mission DS** ([`../../lowtech-dev-method/docs/ARCHITECTURE-A11Y-DS-ECOSYSTEM.md`](../../lowtech-dev-method/docs/ARCHITECTURE-A11Y-DS-ECOSYSTEM.md)).

**ACL** reste la référence externe ; le code et les samples TetraLogical **ne sont pas copiés** ici (voir avertissement et licence ISC sur [la page ACL](https://tetralogical.com/resources/accessible-components-library/)).

## Structure cible d’une fiche `support/composants/<id>/`

| Section | Contenu |
|---------|---------|
| **En bref** | Problème utilisateur, quand utiliser / ne pas utiliser (paraphrase ACL) |
| **Exigences** | Liens WCAG + règles ACT pertinentes |
| **Checks Equalize** | IDs de checks (ex. Navigation Menu 4.08) — lookup CSV formation |
| **Auto vs manuel** | Table dérivée des steps ACL (markup/contrast/focus = auto possible ; libellés, AT = manuel) |
| **Not associé** | Lien `/wcag/…` si une failure illustre l’échec |
| **Mission / preuve** | Renvoi vers parcours Gherkin **Audit Kit** (ex. J3 menu), pas exécution sur a11yNot |

## Priorité composants (alignement Lowdit)

| Composant ACL | Fiche a11yNot (à créer) | Equalize | Lien mission audit |
|---------------|-------------------------|----------|-------------------|
| [Disclosure](https://tetralogical.com/resources/accessible-components-library/disclosure/) | `disclosure` | Navigation Menu 4.xx | J3 clavier (pilote AL) |
| [Dialog](https://tetralogical.com/resources/accessible-components-library/dialog/) | `dialog` | Cookie 2.xx, Modals 31.xx | Précondition parcours |
| [Text input](https://tetralogical.com/resources/accessible-components-library/text-input/) | `text-input` | Input fields 24.xx | J1 formulaire |
| [Tabs](https://tetralogical.com/resources/accessible-components-library/tabs/) | `tabs` | Tabs | Vues Minigo |
| [Breadcrumbs](https://tetralogical.com/resources/accessible-components-library/breadcrumbs/) | `breadcrumbs` | Breadcrumb 5.xx | Parcours profonds |
| [Pagination](https://tetralogical.com/resources/accessible-components-library/pagination/) | `pagination` | (listes) | Index Frago / listes |
| [Accordion](https://tetralogical.com/resources/accessible-components-library/accordion/) | `accordion` | Accordion 9.xx | FAQ |
| [Textarea](https://tetralogical.com/resources/accessible-components-library/textarea/) | `textarea` | Input fields | Fromago |

Composants **hors ACL** (carrousel, hero…) : rester sur **situations** + Equalize Whole Page / sections dédiées du CSV.

## Exemple de tableau « auto vs manuel » (disclosure / menu)

| Vérification | Type | Step ACL (famille) | a11yNot | Audit Kit M3 |
|--------------|------|--------------------|---------|--------------|
| `aria-expanded` cohérent | Auto | Markup checks | Explique | Playwright → **signal** |
| Contrôles atteignables au clavier (panneau ouvert) | Auto | Keyboard checks | Explique | Playwright → **signal** |
| Focus visible | Auto | Focus checks | Explique | **signal** |
| Pas de piège clavier | **Manuel** | — (revue) | Questions auditeur | `@manual` → **confirmed** |
| Annonce AT de l’état | **Manuel** | — | Note AT | `@at-nvda` |

## Différence avec les Nots

| | **Not** | **Cas composant ACL** |
|---|---------|------------------------|
| Objectif | Montrer **une failure** | Structurer **questions + checks** |
| Démo | `.rendered-not` volontairement faux | Pas de faux composant obligatoire ; lien Not optionnel |
| Outil | Calibration axe/WAVE | Calibration **méthode** + renvoi mission |

## Prochaines contributions (ordre suggéré)

1. Fiche pilote **text-input** (ACT labels, F77/F78… selon existant).
2. Fiche **disclosure** + lien parcours J3 [`accessibility-airliquide`](../../accessibility-airliquide/missions/programme-eu-pilote/journeys/parcours-critiques.yaml).
3. Index YAML `data/a11ynot/components_index.yaml` (ids, equalize_component, acl_path) — **sans** prose.

## Brand et tokens

Principes conception : [`../../lowdit-brand/docs/ACCESSIBILITY-REFERENCES.md`](../../lowdit-brand/docs/ACCESSIBILITY-REFERENCES.md).
