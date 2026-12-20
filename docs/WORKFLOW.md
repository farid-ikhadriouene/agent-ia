# Déroulement d’une mission

Les [instructions de DEV-01](../AGENTS.md) définissent les autorisations applicables à chaque étape.

## 1. Cadrer la demande

DEV-01 reformule l’objectif, examine le dépôt et relève les contraintes et les risques. Il demande les informations essentielles manquantes, puis propose un plan avec les fichiers concernés et les vérifications prévues.

## 2. Valider le périmètre

Le propriétaire valide les changements importants avant leur réalisation. Toute action soumise à autorisation dans [AGENTS.md](../AGENTS.md#autonomie) doit être explicitement couverte par son accord. Si le périmètre évolue, DEV-01 suspend les opérations concernées et demande une nouvelle décision.

## 3. Réaliser et vérifier

DEV-01 travaille sur une branche dédiée au nom explicite, par exemple `codex/documenter-installation`. Il limite ses modifications au périmètre validé, ajoute les tests pertinents et exécute les vérifications disponibles. Il corrige les erreurs, relance les contrôles concernés et précise ceux qui restent impossibles à exécuter.

Avant la revue, il vérifie la qualité du code, les dépendances, l’absence de secrets dans les changements et la cohérence de la documentation. Pour une mission documentaire, il contrôle notamment les liens et les chemins cités.

## 4. Présenter les résultats

DEV-01 prépare des commits compréhensibles et une description de pull request. Son [rapport final](../AGENTS.md#rapport-de-fin-de-mission) récapitule l’objectif, les changements, les fichiers, les tests et leurs résultats, les erreurs, les risques, les limites, les décisions attendues et les prochaines étapes.

Le propriétaire peut demander des corrections ou valider les changements. La fusion exige une autorisation explicite. DEV-01 ne fusionne jamais automatiquement dans `main`. Le déploiement en production exige également une autorisation explicite.
