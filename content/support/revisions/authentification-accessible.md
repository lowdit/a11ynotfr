---
title: "Authentification accessible — WCAG 3.3.8 et 3.3.9"
description: "Réviser les exigences d’authentification sans test cognitif obligatoire — connaissance de test, pas verdict."
translationKey: support-revision-auth
wcag_sc:
  - "3.3.8"
  - "3.3.9"
wcag_level:
  - "AA"
  - "AAA"
coverage: situation
---

## Idée à retenir

**Ne pas imposer, à chaque connexion, un effort cognitif** (mémoriser, retranscrire, résoudre une énigme) **sans** proposer une autre voie ou une aide concrète. Mot de passe + gestionnaire / copier-coller peut être **conforme** si le site **ne bloque pas** ces mécanismes — ce n’est pas « interdit d’avoir un mot de passe ».

*Résumé pédagogique — le texte normatif fait foi : [3.3.8 (Minimum, AA)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html) · [3.3.9 (Enhanced, AAA)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-enhanced.html) · [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/) (2023).*

## En bref

Lors d’une **authentification** (connexion à un compte existant), chaque étape qui impose un **test de fonction cognitive** (mot de passe mémorisé, puzzle, retranscription d’un code, etc.) doit offrir **au moins une** des issues prévues par le critère (méthode alternative, mécanisme d’aide, ou — **3.3.8 seulement** — exceptions « reconnaissance d’objets » / « contenu personnel »). **3.3.9** retire ces deux exceptions : pas de CAPTCHA « cliquez sur les voitures » ni de « choisissez votre photo » comme seule voie.

Cette fiche aide à **préparer des vérifications** sur le site client ; elle **ne conclut pas** NC/C/NA.

## À prendre en compte

### Deux critères distincts

| Critère | Niveau WCAG 2.2 | Intitulé (EN officiel) | Différence clé |
| --- | --- | --- | --- |
| **3.3.8** | **AA** | Accessible Authentication (Minimum) | Exceptions **Object Recognition** et **Personal Content** (CAPTCHA objets, image fournie par l’utilisateur) — W3C recommande de **préférer** des méthodes plus inclusives |
| **3.3.9** | **AAA** | Accessible Authentication (Enhanced) | **Même principe**, **sans** les exceptions objets / contenu personnel |

**Périmètre W3C :** critères centrés sur l’**authentification d’un utilisateur existant**, pas sur la création initiale de compte — mais les mêmes pratiques (coller, champs reconnus par le navigateur) réduisent aussi la charge à l’inscription.

### Test de fonction cognitive (définition W3C)

Exemples : mémorisation d’un mot de passe **propre au site**, retranscription, orthographe imposée, calcul, puzzle. **Ne sont pas** considérés comme test cognitif au sens du critère : nom, e-mail, téléphone (identifiants **personnels** et **récurrents**).

### Pièges fréquents (à ne pas confondre)

| Situation | Lecture utile |
| --- | --- |
| CAPTCHA audio + retranscription | **Ne compte pas** comme « Alternative » (Understanding 3.3.8) |
| MFA en plusieurs champs d’un code TOTP, collage d’un seul caractère | Souvent **échec** si retranscription forcée — autoriser coller le code entier |
| « Saisissez les 1er, 3e et 5e caractères » | Retranscription → problème si pas d’autre méthode |
| `autocomplete` / noms accessibles absents | Empêche gestionnaire de mots de passe → charge cognitive |
| Script qui **bloque** le remplissage automatique | Même effet |
| 2FA matérielle / WebAuthn / app qui confirme sans code à taper | **Hors** test cognitif (Understanding) |
| Confondre avec **3.3.7** Redundant Entry | Autre critère (re-saisie de données) |

### RGAA (France, optionnel)

Les critères **3.3.8 / 3.3.9** viennent de **WCAG 2.2**. Vérifier sur [critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) **quelle version** de grille s’applique à la mission et si un test RGAA couvre déjà ce sujet — **ne pas supposer** un numéro de test sans le libellé officiel en vigueur.

## Tests (automatique / manuel + outils)

| Type | Méthode | Indices |
| --- | --- | --- |
| **Manuel** | Parcours **connexion** complet (identifiant → mot de passe → MFA si présent) | Chaque étape : y a-t-il une voie **sans** puzzle / retranscription obligatoire ? |
| **Manuel** | **Copier-coller** mot de passe et code MFA depuis presse-papiers / SMS | Bloqué par script, attributs, ou découpage en N champs ? |
| **Manuel** | **Gestionnaire de mots de passe** (navigateur ou extension) | Remplissage auto des champs login ? |
| **Manuel** | CAPTCHA / « sécurité » après échecs | Alternative sans test cognitif disponible ? |
| **Auto (signal)** | Champs login : `autocomplete`, labels, `type`, `name` | axe / inspecteur — **ne prouve pas** 3.3.8 seul |
| **Auto (signal)** | Détection `onpaste` preventDefault sur champs auth | Revue script — confirmation manuelle |
| **AT (informatif)** | Annonce des champs, erreurs, étapes MFA | Sur **URL client** — voir [REFERENCES-LECTEURS-ECRAN](https://github.com/lowdit/a11ynotfr/blob/master/docs/REFERENCES-LECTEURS-ECRAN.md) |

**Calibration outil :** une alerte absence d’`autocomplete` est un **signal** ; la conformité au SC passe par le **parcours réel** (coller, MFA, alternatives).

## Reproduire sur le client

1. Lister **toutes** les entrées d’auth : login classique, SSO, lien magique, récupération de compte, re-auth après timeout.
2. Pour **chaque étape** imposant mot de passe, code, CAPTCHA ou choix d’image : noter si **Alternative** ou **Mechanism** (aide) existe (W3C).
3. Tester **coller** identifiants et code à usage unique ; tester **remplissage** par le gestionnaire de mots de passe.
4. Si MFA : parcours **sans** retranscrire chiffre par chiffre (sauf autre méthode conforme).
5. Documenter navigateur, gestionnaire MDP, et AT si essai prévu.
6. Pour **3.3.9** (AAA) : vérifier **en plus** l’absence de CAPTCHA « objets » / « votre photo » comme **seule** voie.

## Remontée (modèle)

```text
Contexte : [URL — connexion / MFA / récupération compte]
Exigence : WCAG 2.2 — 3.3.8 (AA) [et 3.3.9 (AAA) si périmètre]
Observation : [ex. collage du code TOTP impossible ; CAPTCHA visuel seul après 3 échecs]
Preuve : Captures + extrait JS/HTML ; essai gestionnaire MDP ; parcours alternatif absent/présent
Gravité : [selon grille mission]
Piste : Understanding W3C — autoriser paste, WebAuthn/OAuth, champs 1.3.5/4.1.2 ; éviter CAPTCHA cognitif seul
Statut : Proposition auditeur — pas de verdict déduit de a11yNot
```

Échec documenté W3C lié : [F109 — empêcher la ressaisie mot de passe/code](https://www.w3.org/WAI/WCAG22/Techniques/failures/F109) (3.3.8 et 3.3.9).

## Lecteurs d’écran (informatif)

- Focus sur **étapes** MFA, messages d’erreur CAPTCHA, boutons « envoyer un nouveau code » : ordre de lecture et nom accessible comptent pour **4.1.2 / 3.3.x** voisins, mais **3.3.8** porte surtout sur **charge cognitive**, pas sur l’annonce AT seule.
- Un parcours « accessible AT » qui **force** la retranscription d’un code reste **problématique** pour 3.3.8.

## Mini-cas

1. **Login e-mail + mot de passe**, champs correctement identifiés, collage autorisé, Safari remplit via iCloud Keychain → **piste conforme 3.3.8** (mécanisme d’aide) — à confirmer sur preuve client.
2. **Six champs OTP** n’acceptant qu’un caractère chacun, collage du code à 6 chiffres impossible → **risque élevé** — chercher autre facteur (app, WebAuthn, lien).
3. **CAPTCHA « sélectionnez les feux tricolores »** sans OAuth / sans autre login → **3.3.8** peut passer via exception *Object Recognition* en AA, mais **exclu** pour **3.3.9** ; W3C déconseille de s’y limiter.

## Limites

- Ne couvre pas **3.3.7** Redundant Entry, **3.3.6** Error Prevention, ni sécurité contractuelle (2FA imposée par politique interne) — arbitrage mission.
- Transfert automatique SMS → ordinateur : **hors scope** W3C pour l’évaluation web ; on suppose que l’utilisateur **peut** mettre le code dans le presse-papiers ([Understanding 3.3.8](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)).
- Pas de liste exhaustive des fournisseurs IdP / CAPTCHA du marché.
- **NA** : pas de compte utilisateur sur le périmètre → critère souvent non applicable — **méthode d’audit**.

## Références

- [WCAG 2.2 — SC 3.3.8 (normatif)](https://www.w3.org/TR/WCAG22/#accessible-authentication-minimum)
- [WCAG 2.2 — SC 3.3.9 (normatif)](https://www.w3.org/TR/WCAG22/#accessible-authentication-enhanced)
- [Understanding 3.3.8 (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)
- [Understanding 3.3.9 (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-enhanced.html)
- Techniques citées W3C : H100, G218 ; échec F109
- Gabarit : [PROTOCOLE-VERIFICATION-FICHE](https://github.com/lowdit/a11ynotfr/blob/master/docs/PROTOCOLE-VERIFICATION-FICHE.md)
