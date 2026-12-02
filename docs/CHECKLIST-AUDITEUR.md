# Checklist auditeur — mission d'appui à partir des fiches Support

> **Statut :** outil de travail (2026-11-24). Dérivé de [PROTOCOLE-VERIFICATION-FICHE.md](PROTOCOLE-VERIFICATION-FICHE.md), [CADRAGE-WCAG-RGAA-ACT.md](CADRAGE-WCAG-RGAA-ACT.md) et [PARCOURS-AUDIT-ASSISTE-IA.md](../../lowtech-dev-method/PARCOURS-AUDIT-ASSISTE-IA.md).
> **Rappel :** a11yNot **n'émet pas** de verdict sur un site client. Cette checklist ne produit ni NC, ni C, ni NA, ni score. La conclusion reste celle de l'auditeur.

Une fiche = une étape. Cocher au fil de l'eau, et noter la date et la version du référentiel dans le dossier.

---

## A. Avant la mission

- [ ] **Mandat écrit** et autorisation de test sur le périmètre.
- [ ] **Périmètre daté** : URLs, gabarits, parcours, échantillon, environnement (prod ou recette).
- [ ] **Référentiel identifié** : WCAG (version) et/ou RGAA (version de la grille officielle).
- [ ] **Données sensibles** : interdites ou anonymisées (captures, extraits HTML).
- [ ] **Outils et AT prévus** : axe / WAVE, NVDA, JAWS, VoiceOver — navigateur et OS notés.
- [ ] **Registre des usages IA** : ce qui a été assisté, par quel outil, et ce qui a été relu.

## B. Pour chaque fiche Support utilisée

1. [ ] **Lire « En bref » et « Limites »** avant tout test.
2. [ ] **Vérifier l'applicabilité** (« À prendre en compte ») : décoratif, natif, redondant ? Si doute, renvoi à la source officielle, pas de NA décidé sur la fiche.
3. [ ] **Repérer les pièges** cités (faux positifs outil, contenu dynamique, SVG / canvas, CMS).
4. [ ] **Lancer les tests automatiques** listés, en notant la méthode (page, sélecteur, état UI).
5. [ ] **Lancer les tests manuels** : ils sont souvent nécessaires pour trancher.
6. [ ] **Tester avec l'AT** si la fiche le prévoit (section « Lecteurs d'écran »). Preuve sur le client, pas sur la démo.
7. [ ] **Reproduire sur le client** : URL, élément, état, enchaînement identique, environnement de mission.
8. [ ] **Comparer** au critère / test RGAA / règle ACT cités. Ne pas utiliser « comme le Not Fxx » comme preuve suffisante.
9. [ ] **Séparer observation et interprétation** : ce qui est mesurable d'un côté, le jugement de l'autre.

## C. Pour chaque constat

- [ ] **Contexte** : URL, parcours, état.
- [ ] **Exigence** : WCAG x.x.x / test RGAA x.x.x / règle ACT id.
- [ ] **Observation** : fait mesurable, sans qualificatif.
- [ ] **Preuve** : capture, extrait HTML anonymisé, sortie d'outil, note AT datée.
- [ ] **Gravité / priorisation** : selon la grille de la mission.
- [ ] **Piste** : lien W3C ou fiche interne, sans promesse de correction unique.
- [ ] **Statut** : proposition de l'auditeur. Jamais déduit automatiquement d'une fiche a11yNot.

## D. Avant de rendre le dossier

- [ ] Aucune phrase du type « confirme une non-conformité », « garantit la conformité après correction » ou « équivalent RGAA » pour une fiche a11yNot.
- [ ] Toute formulation normative a été vérifiée sur la source officielle (Understanding WCAG, techniques, libellé de test RGAA en vigueur).
- [ ] Toute sortie IA a été relue contre ces sources. Une sortie non vérifiable est refusée.
- [ ] Les sections « Limites » des fiches utilisées sont reprises dans le rapport.
- [ ] La version de la checklist et des fiches utilisées est indiquée.
