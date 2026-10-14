# Où est ACT dans le projet ?

**Résumé :** ACT = spec **W3C** ; a11yNot = **fiches FR** + liens, pas un moteur ACT.

## Carte des artefacts

| Élément | Emplacement | Statut |
| --- | --- | --- |
| Cadrage produit | [CONNECTEUR-ACT.md](CONNECTEUR-ACT.md) | Doc |
| **Contenu publiable** | `content/support/act/*.md` | **Commencé** (`c487ae`) |
| Index ids | `data/a11ynot/rgaa_index.yaml` → clé `act_rules` | Données |
| Métadonnées batch (futur) | `data/a11ynot/act_connector.yaml` | **Non créé** |
| Encart sur Not | partial `fiche-support.html` + champ `act_rule_ids` en front matter | **Partiel** (F89 liste `c487ae`) |
| Démo Not | inchangée | Corpus **figé** |

## Comment une règle ACT devient du contenu

1. **Sélection** — règle prioritaire sur [W3C ACT](https://www.w3.org/WAI/standards-guidelines/act/rules/) (id hex, ex. `c487ae`).
2. **Fiche Markdown** — `content/support/act/c487ae.md` :
   - `act_rule_id`, `wcag_sc`, `translationKey`
   - Corps : en bref, lien W3C canonique, limites `passed`/`failed`, Not lié si existant, paires fail/pass **en excerpt** (pas une démo `.rendered-not` obligatoire)
3. **Index** — entrée dans `rgaa_index.yaml` → `act_rules` (chemins, pas de prose).
4. **Lien depuis une note Not** — front matter `act_rule_ids: [c487ae]` ou lien manuel dans le corps.
5. **Relecture** — humaine ; pas de traduction officielle W3C.

## Navigation (WCAG → ACT → RGAA optionnel)

| Étape | URL |
| --- | --- |
| SC / Not | `/wcag/` |
| Fiche support | `/support/notes/` |
| Règle ACT | `/support/act/` |
| RGAA France (option) | `/reference/rgaa/` → DesignGouv |
| Liens SC ↔ ACT (data) | `data/a11ynot/wcag_act_links.yaml` |

## Catégories `content/support/`

```text
support/
  notes/        ← lié à a11ynot_id (Failure / Not)
  act/          ← lié à act_rule_id (W3C)
  situations/   ← ni Not ni ACT atomique
```

Les **cas ACT** vivent dans **`support/act/`**, pas mélangés aux notes Not.

## Ce qui n’existe pas (volontairement)

- Exécution des règles ACT en CI  
- Catalogue exhaustif des ~84 règles  
- Remplacement de la page W3C  

## Prochaines règles ACT suggérées (communauté)

- Image accessible name  
- Contraste texte  
- Label / name form fields  

Une PR = **une fiche** `support/act/{id}.md` + entrée index.
