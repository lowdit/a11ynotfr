# Interfaces proposées — a11yNot ↔ Sligo ↔ Repogo

| Statut | **Proposition** — non implémentée dans les autres dépôts |

## Identifiant commun

```yaml
formation: a11ynot-audit-init-v1
```

Même valeur sur :

- deck Sligo (section ou `_index` présentation) ;
- pages Repogo `document: workbook | exam | exam_key` ;
- optionnel : front matter d’une page hub **a11yNot** (`content/formateur.md`).

## Références croisées (URLs stables)

| Champ | Porteur | Exemple |
| --- | --- | --- |
| `a11ynot_ref` | Sligo / Repogo | `/support/act/c487ae/` |
| `sligo_ref` | Repogo / a11yNot | `/formations/a11ynot-audit-init-v1/` (URL à fixer côté site Sligo) |
| `repogo_ref` | Sligo / a11yNot | `/print/examen-accessibilite-init/` (URL à fixer côté site Repogo) |

Spec Repogo détaillée : [repogo/docs/VISION.md](../../repogo/docs/VISION.md) (section Formation Sligo).

## Rôles pédagogiques (Repogo)

| `role` | Contenu |
| --- | --- |
| `theory` | Rappels WCAG/ACT — liens a11yNot |
| `exercises` | Énoncés ; réponses sur site réel ou QCM |
| `exam_key` | Corrigé formateur — **pas** sur a11yNot public |

## Principe de confiance

Les **URLs a11yNot** citées dans Sligo/Repogo doivent pointer vers des pages **publiées** (pas `draft: true`). Le texte normatif reste sur **W3C** ; a11yNot ne duplique pas les référentiels.
