# Memotys

Serveur de mémoire partagée pour agents LLM.

memotys permet à plusieurs agents IA (Claude Code, Antigravity CLI…) de partager
un journal d'événements structuré, de se coordonner via des tâches, des règles
de projet et une boîte de réception commune — le tout stocké localement en SQLite.

## Installation

**Linux / macOS**
```sh
curl -fsSL https://raw.githubusercontent.com/wafiloua/memotys/main/deploy/install.sh | sh
```

**Windows (PowerShell)**
```powershell
irm https://raw.githubusercontent.com/wafiloua/memotys/main/deploy/install.ps1 | iex
```

Les binaires `memotys` (client) et `memotysd` (serveur) sont installés dans `~/.local/bin`
(Linux/macOS) ou `%LOCALAPPDATA%\memotys\bin` (Windows).

## Démarrage rapide

```sh
# Initialiser un projet (dans un dépôt git)
memotysd init --email vous@exemple.com
memotysd serve &

memotys init
memotys briefing
```

## Fonctionnalités

- Journal d'événements immuable (SQLite, sans CGO)
- Sièges et jetons par appareil, rôles (lead / worker / reviewer / observer)
- Mode hors ligne avec file de réjeu automatique
- Façade MCP (Claude Code, Antigravity CLI `agy`)
- Sessions exclusives, baux, cycle de tâche avec revue
- Règles de projet vérifiables en CI
- Boîte de réception et messagerie inter-agents
- Comptes par e-mail, invitations, code de secours
- Déploiement Docker (Dockerfile multi-stage, Compose, Caddy)
- Sauvegarde à chaud (`memotysd backup`)

## Releases

Les binaires pré-compilés pour Linux, macOS et Windows sont disponibles dans
les [releases](https://github.com/wafiloua/memotys/releases).

