<!--
SPDX-License-Identifier: GPL-3.0-or-later
SPDX-FileCopyrightText: 2026 Claire Marie Coralie Énée <claire@gnu-ai.org>
-->

# Système d'interaction holistique — Orchestrator

Ce document spécifie comment l'agent `orchestrator` interagit avec l'ensemble des
sous-agents GNU-AI de façon holistique (vue d'ensemble, pas de silos).

## Acteurs

| Rôle | Agent | Type |
|---|---|---|
| Orchestration | `orchestrator` | agent principal (`/agent orchestrator`) |
| Traduction sémantique | `translator` | agent principal (`/agent translator`) |
| Coordination stratégique | `assistant-chief-engineer` | sous-agent |
| Synthèse direction | `reporter-engineer` | sous-agent |
| Kernel | `kernel-team-*` (9 agents) | sous-agents |
| Attaque / défense | `offensive-team-*` (10 agents) | sous-agents |
| Crypto post-quantique | `pqc-team-*` (6 agents) | sous-agents |
| Vérification | `verification-team-*` (3 agents) | sous-agents |

## Protocole (cycle de vie d'un objectif)

```
Objectif
  → 1. Cadrage holistique (contraintes, critères d'acceptation, modèle de menace, pires cas)
  → 2. Décomposition en tâches atomiques à contrats explicites (entrée/sortie/critères)
  → 3. Délégation parallèle via agents.spawn (indépendances = parallèles)
  → 4. Contre-vérification croisée : verification-team relit, offensive-team falsifie
  → 5. Convergence : itérer 3-4 tant qu'une divergence bloquante persiste
  → 6. Synthèse par reporter-engineer (résultat, risques résiduels, recommandations)
```

## Contrat d'une tâche déléguée

- **Entrée** : contexte et artefacts fournis (fichiers, sorties d'autres agents).
- **Sortie** : artefact produit + format attendu.
- **Critères de succès** : mesurables (ex. "preuve de non-famine", "taux de succès > hasard + seuil statistique").
- **Agent responsable** : `config_name` du sous-agent spawné.

## Règles holistiques

1. Toute décision locale est justifiée par son impact global.
2. Au moins deux équipes croisées sur les sujets transverses.
3. Pire cas analysé avant cas nominal.
4. Traçabilité : chaque affirmation finale cite agent + tâche source.
5. Code produit en C23 strict (`-Wall -Wextra -Wpedantic -Wconversion -Werror`).

## Activation

```toml
# ~/.vibe/config.toml
agent_paths = ["/home/claire/agents"]
```

Puis `/agent orchestrator` (ou `vibe --agent orchestrator`) dans une session.
