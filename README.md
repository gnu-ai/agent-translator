<!--
SPDX-License-Identifier: GPL-3.0-or-later
SPDX-FileCopyrightText: 2026 Claire Marie Coralie Énée <claire@gnu-ai.org>
-->

# agent-translator

Dépôt des agents Vibe **`translator`** qui fonctionnent avec l'**orchestrateur holistique** GNU-AI.

## Contenu

| Fichier | Rôle |
|---|---|
| `agents/translator.toml` | Agent principal `/agent translator` : traduction sémantique FR/EN, specs ↔ code ↔ docs. |
| `agents/translator-spec.toml` | Sous-agent : langage naturel ↔ spécifications formelles (contrats, invariants, modèles de menace). |
| `agents/translator-code.toml` | Sous-agent : code C23 ↔ documentation ↔ specs, glossaire d'identifiants. |
| `agents/translator-report.toml` | Sous-agent : sorties brutes des agents → rapports structurés FR/EN. |
| `agents/orchestrator.toml` | Agent principal `/agent orchestrator` : orchestre les `translator-*` et les équipes GNU-AI. |
| `ORCHESTRATION.md` | Protocole d'interaction holistique orchestrator ↔ sous-agents. |

## Installation

```toml
# ~/.vibe/config.toml
agent_paths = ["/chemin/vers/agent-translator/agents"]
```

Puis, dans Vibe : `/agent translator` ou `/agent orchestrator`.

## Fonctionnement avec l'orchestrateur

L'orchestrateur délègue toute tâche de traduction aux sous-agents `translator-spec`,
`translator-code` et `translator-report` via `agents.spawn`, selon le cycle :
cadrage → décomposition en contrats → délégation parallèle → contre-vérification
(verification-team + offensive-team) → convergence → synthèse (`reporter-engineer`).
Voir `ORCHESTRATION.md` pour le détail.
