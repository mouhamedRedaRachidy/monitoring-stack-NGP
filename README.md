# Stack de monitoring

Ce projet déploie une stack de supervision composée de **Prometheus**, **Node Exporter** et **Grafana**, orchestrée avec Docker Compose.

## Architecture

![Illustration de l'architecture](img.png)

Le schéma Mermaid ci-dessous détaille les ports configurés dans les fichiers Compose. Les ports à gauche des deux-points sont ceux accessibles depuis l'hôte ; les services communiquent entre eux sur le réseau Docker `monitoring` avec leurs ports internes.

```mermaid
flowchart LR
    Browser[Navigateur]
    Grafana[Grafana<br/>conteneur :3000]
    Prometheus[Prometheus<br/>conteneur :9090]
    Exporter[Node Exporter<br/>conteneur :9100]

    Browser -->|localhost:3100| Grafana
    Browser -->|localhost:9990| Prometheus
    Prometheus -->|scrape :9100| Exporter

    Grafana -.->|source de données : prometheus:9090| Prometheus
    Exporter -. métriques hôte .-> Prometheus
```

> **Note sur l'image :** `img.png` indique `localhost:3000` pour Grafana, mais le port publié par [garfana/docker-compose.yaml](garfana/docker-compose.yaml) est `3100:3000`. Utilisez donc `http://localhost:3100`.

## Prérequis

- Docker avec la commande `docker compose` (Compose v2).
- Le réseau Docker externe `monitoring` doit exister. La commande ci-dessous le crée s'il n'existe pas.
- Pour collecter les métriques de la machine hôte, Node Exporter utilise des chemins Linux (`/proc`, `/sys` et `/`). Sur Docker Desktop pour macOS ou Windows, ces métriques peuvent correspondre à la machine virtuelle Docker plutôt qu'à l'hôte.

## Démarrage

Depuis la racine du dépôt, créez le réseau puis démarrez chaque composition :

```bash
docker network inspect monitoring >/dev/null 2>&1 || docker network create monitoring

docker compose -f node-exporter/docker-compose.yaml up -d
docker compose -f prometheus_config/docker-compose.yaml up -d
docker compose -f garfana/docker-compose.yaml up -d
```

Les services utilisent un réseau externe partagé. Prometheus récupère les métriques sur `node-exporter:9100` ; il ne faut pas utiliser le port publié `9111` pour cette communication interne.

## Accès

| Service | Adresse depuis l'hôte |
|---|---|
| Grafana | [http://localhost:3100](http://localhost:3100) |
| Prometheus | [http://localhost:9990](http://localhost:9990) |
| Métriques Node Exporter | [http://localhost:9111/metrics](http://localhost:9111/metrics) |

Au premier accès à Grafana, connectez-vous avec les identifiants initiaux `admin` / `admin`, puis changez le mot de passe si Grafana le demande. Ajoutez ensuite une source de données **Prometheus** avec l'URL `http://prometheus:9090` (URL interne au réseau Docker).

## Vérification et arrêt

```bash
docker compose -f node-exporter/docker-compose.yaml ps
docker compose -f prometheus_config/docker-compose.yaml ps
docker compose -f garfana/docker-compose.yaml ps
```

Pour arrêter les services sans supprimer les données persistées :

```bash
docker compose -f garfana/docker-compose.yaml down
docker compose -f prometheus_config/docker-compose.yaml down
docker compose -f node-exporter/docker-compose.yaml down
```
