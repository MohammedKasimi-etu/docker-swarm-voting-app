# 🗳️ Voting App — Docker Compose & Swarm

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

Projet académique **3DOKR — SUPINFO Lyon**, réalisé en binôme. L'objectif : conteneuriser une application de vote distribuée, puis la déployer en cluster Docker Swarm sur trois machines virtuelles.

## Fonctionnalités

- Voter pour l'une des deux options depuis une interface web.
- Collecter les votes dans Redis et les traiter avec un worker .NET.
- Enregistrer les votes dans PostgreSQL et afficher les résultats en temps réel via WebSocket.
- Démarrer les cinq services via Docker Compose, avec des réseaux isolés et des volumes persistants.
- Déployer et répliquer les services applicatifs dans un cluster Docker Swarm.

## Architecture

```mermaid
flowchart LR
    U[Utilisateur] --> V[Vote · Flask]
    V --> R[(Redis)]
    R --> W[Worker · C# .NET]
    W --> P[(PostgreSQL)]
    P --> N[Résultats · Node.js]
    N -->|WebSocket| U
```

| Service | Rôle | Technologie |
|---|---|---|
| `vote` | Interface de vote | Python / Flask |
| `redis` | File de votes | Redis 7 |
| `worker` | Consommation et enregistrement des votes | C# / .NET 7 |
| `db` | Stockage persistant | PostgreSQL 16 |
| `result` | Affichage des résultats | Node.js / Express / Socket.IO |

## Lancer en local

Prérequis : Docker et Docker Compose, ports 8080 et 8888 disponibles.

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps
```

Sous PowerShell, remplacez `cp .env.example .env` par `Copy-Item .env.example .env`.

- Vote : http://localhost:8080
- Résultats : http://localhost:8888

Arrêter les services (les données des volumes sont conservées) :

```bash
docker compose down
```

Les identifiants par défaut sont uniquement destinés aux tests locaux. Ne publiez pas votre fichier `.env` ; il est ignoré par Git.

## Déploiement Docker Swarm

Le projet a été conçu pour trois machines Linux (un manager et deux workers). Sur le manager, initialiser le cluster :

```bash
docker swarm init --advertise-addr <IP_MANAGER>
```

Rejoindre le cluster depuis les workers avec la commande `docker swarm join` affichée par le manager. Construire ensuite les images (`docker compose build`) et les rendre disponibles sur chaque nœud, via un registre ou `docker save` / `docker load`. Charger les variables de `.env` sur le manager avant le déploiement :

```bash
set -a; . ./.env; set +a
docker stack deploy --resolve-image never -c docker-stack.yml voting
docker stack services voting
docker stack ps voting
```

| Service | Réplicas attendus |
|---|---:|
| vote | 3 |
| result | 3 |
| worker | 2 |
| redis | 1 |
| db | 1 |

Redis et PostgreSQL restent sur le manager afin de conserver leurs volumes locaux. Ce choix convient à un laboratoire ; il ne rend pas les données hautement disponibles.

## Travail réalisé

- Création des Dockerfiles et des fichiers `.dockerignore` pour les trois modules applicatifs.
- Configuration des services, variables d'environnement, réseaux, volumes et vérifications de santé.
- Adaptation des connexions Redis et PostgreSQL aux noms des services Docker et désactivation du mode debug par défaut.
- Ajout des endpoints `/healthz` et d'un fichier de suivi d'activité du worker.
- Adaptation de Socket.IO au WebSocket pour le déploiement multi-réplica.
- Gestion des tentatives de connexion et correction de problèmes rencontrés lors du déploiement, notamment l'initialisation concurrente de la table des votes.
- Déploiement et montée en charge sur un cluster de trois VM Ubuntu.

## Structure

```text
.
├── vote/              # Flask, interface de vote
├── worker/            # Worker C#
├── result/            # Express, interface de résultats
├── compose.yaml       # Environnement local
├── docker-stack.yml   # Déploiement Swarm
└── .env.example       # Exemple de configuration
```

## À propos

Travail d'adaptation et de conteneurisation réalisé par Mohammed KASIMI et son binôme dans le cadre du module 3DOKR. Le projet repose sur un code de départ pédagogique de type [Docker Example Voting App](https://github.com/dockersamples/example-voting-app). Les modifications apportées lors du projet sont décrites ci-dessus. Voir [LICENSE](LICENSE) pour la licence amont et [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) pour les bibliothèques embarquées.

Projet de démonstration ; certaines dépendances et .NET 7 demanderaient une mise à niveau avant une utilisation en production.
