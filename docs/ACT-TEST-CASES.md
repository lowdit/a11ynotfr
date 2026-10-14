# Test Cases HTML (ACT W3C)

Chaque [règle ACT](https://www.w3.org/WAI/standards-guidelines/act/rules/) publie des **Test Cases** : petits fragments HTML marqués `passed`, `failed` ou `inapplicable`. Ils servent à **harmoniser** les moteurs (axe, Alfa, etc.) — pas à remplacer l’audit humain.

## Usage sur a11yNot FR

| Fichier | Rôle |
| --- | --- |
| `data/a11ynot/act_test_cases.yaml` | Extraits **cités** depuis W3C (id de case + HTML) |
| Shortcode `act-test` | Aperçu visuel + code HTML + lien Not si `related_not_id` |
| Fiches `support/act/*.md` | 1–2 cases par pilote ; le reste → lien W3C |

On **ne scrape pas** le catalogue complet (dette de synchro, licence de citation). Enrichissement **incrémental** : une PR = une règle ou une case.

## Ajouter une case

1. Copier l’HTML depuis la section *Test Cases* W3C (ex. [c487ae](https://www.w3.org/WAI/standards-guidelines/act/rules/c487ae/)).
2. L’ajouter sous `act_test_cases.yaml` → `cases.<id>` (`html` = citation W3C ; `preview_html` = rendu sur le site avec assets **locaux**).
3. Dans la fiche : `{{< act-test rule="…" id="…" >}}` (`preview="false"` pour le code seul).

## Assets (images des test cases)

Le W3C cite souvent des fichiers génériques (`logo.png`, etc.). **Aucune copie 1:1** n’est hébergée sur a11yNot FR : une image partagée (`static/a11ynot/a11yNot.svg`) sert aux aperçus « lien + image sans nom ». Les Nots historiques référencent parfois des fichiers absents du dépôt (ex. `football.gif` sur F89) — la démo Not reste la référence visuelle complète quand elle existe.
