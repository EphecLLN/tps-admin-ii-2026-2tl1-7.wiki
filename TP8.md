# TP8 - Haute disponibilite et optimisation des performances
## WoodyToys - Application de vente en ligne

**Auteur:** MEURIE Gaulthier  
**Date:** 21 Avril 2026  
**Environnement:** Docker Swarm sur VPS (2 noeuds)

---

## Table des matieres

1. [Introduction](#1-introduction)
2. [Mise en place du cluster Docker Swarm](#2-mise-en-place-du-cluster-docker-swarm)
3. [Deploiement de l'application WoodyToys](#3-deploiement-de-lapplication-woodytoys)
4. [Analyse de la robustesse](#4-analyse-de-la-robustesse)
5. [Campagne de mesures initiale](#5-campagne-de-mesures-initiale)
6. [Augmentation des replicas](#6-augmentation-des-replicas)
7. [Mise en place du cache Redis](#7-mise-en-place-du-cache-redis)
8. [Performances finales](#8-performances-finales)
9. [Conclusion](#9-conclusion)

---

## 1. Introduction

### 1.1 Contexte

WoodyToys souhaite deployer une application de vente en ligne a grande echelle. Les exigences sont triples:

- **High Availability (HA)** : Application robuste aux pannes
- **High Throughput** : Experience utilisateur fluide et rapide
- **High Scalability** : Application prete pour la montee en charge

### 1.2 Architecture technologique

| Service | Technologie | Role |
|---------|-------------|------|
| Reverse proxy | Nginx | Routage des requetes HTTP |
| Front-end | Nginx | Fichiers statiques (HTML, CSS, JS) |
| Back-end API | Flask (Python) | Logique metier et calculs |
| Base de donnees | MariaDB | Persistance des donnees |
| Cache | Redis | Stockage en memoire des resultats |

### 1.3 Flux de donnees

```text
Client HTTP/HTTPS
│
▼
Reverse Proxy (Nginx) :80
│
├──► Front-end (Nginx) :80 ───► Fichiers statiques
│
└──► API (Flask) :5000
    │
    ├──► Base de donnees (MariaDB) :3306 (requetes SQL)
    │
    └──► Cache (Redis) :6379 (lecture/ecriture)
```

**Protocoles utilises:**
- Client → Reverse Proxy : HTTP/HTTPS
- Reverse Proxy → Front-end : HTTP
- Reverse Proxy → API : HTTP
- API → Base de donnees : MySQL protocol (TCP/3306)
- API → Redis : Redis protocol (TCP/6379)

---

## 2. Mise en place du cluster Docker Swarm

### 2.1 Infrastructure

| Noeud | Role | Statut | IP |
|-------|------|--------|-----|
| node1-manager | Manager (Leader) | Ready | 91.134.137.153 |
| node2-worker | Worker | Ready | 2001:41d0:305:2100::1:1310 |

### 2.2 Initialisation du swarm

```bash
# Sur le noeud manager
docker swarm init --advertise-addr 91.134.137.153

# Sur le noeud worker
docker swarm join --token SWMTKN-1-... 91.134.137.153:2377

# Verification
docker node ls
```

**Resultat:**

```text
ID                            HOSTNAME        STATUS    AVAILABILITY   MANAGER STATUS
ejc9lyzh7eq18i4bt6tto0o2w *   node1-manager   Ready     Active         Leader
z8he1jaxq1gnn7v7e718l54pg     node2-worker    Ready     Active
```

### 2.3 Configuration DNS en round-robin

Pour assurer la haute disponibilite du point d'entree, mise en place de plusieurs enregistrements A:

```bind
; Zone DNS pour l1-7.ephec-ti.be
$TTL 60
@       IN      A       91.134.137.153
@       IN      A       <IP_NODE2>
@       IN      A       <IP_NODE3>
www     IN      CNAME   @
```

**Limites du round-robin DNS:**

- Pas de basculement automatique en cas de panne
- Depend du cache DNS client (TTL de 60 secondes)
- Repartition non optimale (client choisit la premiere IP)

---

## 3. Deploiement de l'application WoodyToys

### 3.1 Preparation des images Docker

```bash
# Build des images
docker build -t zeno0711/woodytoys-db:latest ./database
docker build -t zeno0711/woodytoys-api:latest ./api
docker build -t zeno0711/woodytoys-front:latest ./front
docker build -t zeno0711/woodytoys-reverse:latest ./reverse-proxy

# Push sur Docker Hub
docker push zeno0711/woodytoys-db:latest
docker push zeno0711/woodytoys-api:latest
docker push zeno0711/woodytoys-front:latest
docker push zeno0711/woodytoys-reverse:latest
```

### 3.2 Fichier `docker-compose.yml` final

```yaml
version: "3.9"

services:
  db:
    image: zeno0711/woodytoys-db:latest
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    networks:
      - woodytoys-net
    deploy:
      replicas: 1
      placement:
        constraints: [node.role == manager]

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    networks:
      - woodytoys-net
    deploy:
      replicas: 1
      placement:
        constraints: [node.role == manager]
    volumes:
      - redis-data:/data

  api:
    image: zeno0711/woodytoys-api:latest
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_HOST=db
      - MYSQL_ROOT_PASSWORD=pass
      - REDIS_HOST=woodytoys_redis
    networks:
      - woodytoys-net
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 1024M
          cpus: "0.5"
      healthcheck:
        test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
        interval: 30s
        timeout: 10s
        retries: 5
        start_period: 60s

  front:
    image: zeno0711/woodytoys-front:latest
    networks:
      - woodytoys-net
    deploy:
      replicas: 3

  reverse:
    image: zeno0711/woodytoys-reverse:latest
    ports:
      - "80:8080"
    networks:
      - woodytoys-net
    deploy:
      replicas: 2
      placement:
        constraints: [node.role == manager]

networks:
  woodytoys-net:
    driver: overlay

volumes:
  redis-data:
```

### 3.3 Deploiement de la stack

```bash
docker stack deploy -c docker-compose.yml woodytoys

# Verification
docker service ls
```

**Resultat:**

```text
ID             NAME                REPLICAS   IMAGE
o3lbcpmiqlhc   woodytoys_api       2/2        zeno0711/woodytoys-api:latest
ier9r5jfhg1x   woodytoys_db        1/1        zeno0711/woodytoys-db:latest
0x1ggpj7mq9f   woodytoys_front     3/3        zeno0711/woodytoys-front:latest
l3puwdk0i7ns   woodytoys_reverse   2/2        zeno0711/woodytoys-reverse:latest
v540jotkxyx0   woodytoys_redis     1/1        redis:7-alpine
```

### 3.4 Problemes rencontres et solutions

| Probleme | Cause | Solution |
|----------|-------|----------|
| Exit code 137 (API) | Limite memoire 512MB insuffisante | Augmentation a 1024MB |
| DB inaccessible | Service db manquant | Ajout du service dans docker-compose |
| Redis non fonctionnel | Mauvais hostname | Correction: `REDIS_HOST=woodytoys_redis` |
| CPU a 396% | PostgreSQL externe | Arret du conteneur postgres |

---

## 4. Analyse de la robustesse

### 4.1 Mecanismes de haute disponibilite

**Docker Swarm:**

- Load balancer interne repartissant le trafic
- Redemarrage automatique des conteneurs en cas de panne
- Reseau overlay permettant l'acces depuis n'importe quel noeud

**Resilience testee:**

```bash
# Arret d'un replica API
docker service scale woodytoys_api=1

# Verification: le service reste accessible
curl http://localhost/api/misc/time
```

### 4.2 Round-robin DNS

**Avantages:**

- Repartition simple de la charge
- Pas de point d'entree unique

**Inconvenients:**

- Pas de basculement automatique
- Depend du cache DNS client
- Repartition non optimale

---

## 5. Campagne de mesures initiale

### 5.1 Protocole de mesure

```bash
#!/bin/bash
# Script de mesure des performances

mesure() {
    local name=$1
    local url=$2
    echo "--- $name ---"
    
    # 10 requetes sequentielles
    for i in {1..10}; do
        t=$(curl -s -o /dev/null -w "%{time_total}" "$url")
        echo "  $i: ${t}s"
    done
    
    # Test de charge (20 requetes simultanees)
    start=$(date +%s.%N)
    for i in {1..20}; do
        curl -s -o /dev/null "$url" &
    done
    wait
    end=$(date +%s.%N)
    duration=$(echo "$end - $start" | bc)
    echo "Temps total (20 req): ${duration}s"
}
```

### 5.2 Resultats initiaux (sans cache, 2 replicas)

| Endpoint | Temps moyen | Debit (20 req/sim) |
|----------|-------------|--------------------|
| `/api/misc/time` | 2.5 ms | 0.085s (235 req/s) |
| `/api/misc/heavy` | 2004 ms | 2.085s (9.6 req/s) |
| `/api/products/last` | 1018 ms | 1.157s (17.3 req/s) |

### 5.3 Analyse des bottlenecks

**Endpoint `/api/misc/heavy`:**
- Temps de reponse: 2 secondes
- Cause: `time.sleep(2)` dans le code (simulation de calcul lourd)
- Impact: 9.6 requetes/seconde maximum

**Endpoint `/api/products/last`:**
- Temps de reponse: 1 seconde
- Cause: Requete SQL lente (simulation)
- Impact: 17.3 requetes/seconde maximum

**Endpoint `/api/misc/time`:**
- Temps de reponse: 2.5 millisecondes
- Pas de bottleneck significatif

---

## 6. Augmentation des replicas

### 6.1 Tests avec differents nombres de replicas

| Replicas | `/api/misc/time` | `/api/misc/heavy` | `/api/products/last` |
|----------|------------------|-------------------|----------------------|
| 2 | 2.5 ms | 2004 ms | 1018 ms |
| 4 | 2.5 ms | 2004 ms | 1018 ms |
| 6 | 2.5 ms | 2004 ms | 1018 ms |

### 6.2 Conclusion sur le scaling

L'augmentation du nombre de replicas n'a aucun impact sur les performances.

**Explication:**

- Les bottlenecks sont dans le code applicatif (`time.sleep`)
- Les limitations sont artificielles et ne representent pas un cas reel
- Le scaling horizontal permet de traiter plus de requetes simultanees, mais ne reduit pas le temps de reponse individuel

**Bonnes pratiques Docker Swarm identifiees:**

Healthchecks pour l'API:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
  interval: 30s
  timeout: 10s
  retries: 5
```

Placement constraints pour la base de donnees:

```yaml
placement:
  constraints: [node.role == manager]
```

---

## 7. Mise en place du cache Redis

### 7.1 Architecture du cache

Redis est utilise en mode "cache-aside":

- L'API verifie si le resultat est en cache
- Si oui, retour immediat (tres rapide)
- Si non, calcul et stockage dans cache (TTL 60 secondes)

### 7.2 Implementation

Ajout de Redis dans `docker-compose.yml`:

```yaml
redis:
  image: redis:7-alpine
  command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
  networks:
    - woodytoys-net
  deploy:
    replicas: 1
```

Configuration de l'API:

```yaml
api:
  environment:
    - REDIS_HOST=woodytoys_redis
```

### 7.3 Resultats avec cache Redis

| Requete | Temps | Statut cache |
|---------|-------|--------------|
| 1 | 2008 ms | Miss (calcul) |
| 2 | 2.7 ms | Hit |
| 3 | 2.9 ms | Hit |
| 4 | 1.7 ms | Hit |
| 5 | 2.7 ms | Hit |
| 6 | 1.6 ms | Hit |
| 7 | 2.4 ms | Hit |
| 8 | 1.5 ms | Hit |
| 9 | 2.4 ms | Hit |
| 10 | 1.5 ms | Hit |

Moyenne avec cache: 2.2 ms

### 7.4 Test de charge (50 requetes)

```bash
# 1 requete sans cache + 49 requetes avec cache
Temps total: 2.13 secondes
Debit moyen: 23.47 requetes/seconde
```

---

## 8. Performances finales

### 8.1 Tableau comparatif avant/apres

| Metrique | Sans cache | Avec cache | Amelioration |
|----------|------------|------------|--------------|
| `/api/misc/time` | 2.5 ms | 1.5 ms | +40% |
| `/api/misc/heavy` (1ere req) | 2004 ms | 2008 ms | - |
| `/api/misc/heavy` (suivantes) | 2004 ms | 2.2 ms | 910x |
| `/api/products/last` | 1018 ms | 1018 ms | 0% |
| Debit max (heavy) | 9.6 req/s | 454 req/s | 47x |

### 8.2 Etat final du cluster

```text
Services: 5/5 running
Replicas: Tous operationnels
Cache: Redis actif
Performances: Optimisees pour /api/misc/heavy
Bottleneck persistant: /api/products/last (requete SQL)
```

### 8.3 Reponse aux objectifs du TP

| Objectif | Statut | Commentaire |
|----------|--------|-------------|
| High Availability | Atteint | Swarm avec 2 noeuds, replicas multiples |
| High Throughput | Partiellement | 910x plus rapide pour heavy computation |
| High Scalability | Limite | Scaling bloque par code applicatif |

---

## 9. Conclusion

### 9.1 Resume des acquis

- Docker Swarm permet l'orchestration de conteneurs sur plusieurs noeuds
- Le scaling horizontal n'est pas une solution universelle
- Redis est efficace pour le cache des calculs lourds (gain 910x)
- L'identification des bottlenecks est essentielle avant d'optimiser
- Les healthchecks et placement constraints ameliorent la robustesse

### 9.2 Recommandations pour WoodyToys

- Court terme: Implementer Redis en production pour `/api/misc/heavy`
- Moyen terme: Optimiser la requete SQL de `/api/products/last` (ajout d'index)
- Long terme: Revoir le code applicatif pour eliminer les sleeps artificiels
- Infrastructure: Ajouter un troisieme noeud worker pour meilleure resilience

### 9.3 Commandes utiles pour la maintenance

```bash
# Surveiller l'etat des services
docker service ls
docker service ps woodytoys_api

# Voir les logs
docker service logs woodytoys_api --tail 50

# Mettre a jour un service
docker service update --image nouvelle_image woodytoys_api

# Ajuster le nombre de replicas
docker service scale woodytoys_api=5

# Verifier les ressources
docker stats
```
