# TP9 - Microservices et Message Broker

## Introduction

L'objectif de ce TP est d'ameliorer la **scalabilite** de l'application WoodyToys en adoptant une architecture de microservices et en introduisant une communication asynchrone via un *message broker*. Nous avons egalement renforce la securite de l'API Gateway par une limitation du debit (*rate limiting*).

Les travaux s'appuient sur l'infrastructure Docker Swarm deja mise en place lors du TP8 (cache Redis, cluster a deux noeuds).

---

## 1. Microservices

### 1.1 Decoupage fonctionnel

L'API Flask d'origine a ete divisee en quatre microservices distincts, chacun prenant en charge un groupe d'endpoints coherents :

| Microservice | Endpoints associes | Role |
|--------------|--------------------|------|
| `microservice-time` | `/api/misc/time` | Renvoie l'heure systeme (operation legere) |
| `microservice-heavy` | `/api/misc/heavy` | Calcul lourd (simulation de 2 secondes) |
| `microservice-products` | `/api/products`, `/api/products/last` | Gestion des produits (lecture/ecriture en BDD) |
| `microservice-orders` | `/api/orders`, `/api/orders/do` | Gestion des commandes |

Chaque microservice utilise la meme image `zeno0711/woodytoys-api:with-redis`, mais seul l'endpoint qui lui est attribue est effectivement sollicite grace au routage realise par le reverse proxy.

### 1.2 Configuration Docker Swarm

Le fichier `docker-compose-tp9.yml` declare les services suivants (extrait) :

```yaml
services:
  microservice-time:
    image: zeno0711/woodytoys-api:with-redis
    deploy:
      replicas: 1
  microservice-heavy:
    image: zeno0711/woodytoys-api:with-redis
    deploy:
      replicas: 3   # sera augmente a 5
  microservice-products:
    image: zeno0711/woodytoys-api:with-redis
    deploy:
      replicas: 2   # sera augmente a 3
  microservice-orders:
    image: zeno0711/woodytoys-api:with-redis
    deploy:
      replicas: 2
```

Scaling independant :  
Les endpoints les plus sollicites ou les plus lents (`heavy` et `products`) ont vu leur nombre de replicas augmente :

```bash
docker service scale woodytoys_microservice-heavy=5
docker service scale woodytoys_microservice-products=3
```

Etat final des services :

```text
ID   NAME                             REPLICAS
xga  woodytoys_microservice-heavy     5/5
qbw  woodytoys_microservice-orders    2/2
jh6  woodytoys_microservice-products  3/3
ox3  woodytoys_microservice-time      1/1
```

### 1.3 Routage par Nginx

Le reverse proxy (Nginx) dirige chaque requete vers le microservice correspondant en fonction du chemin URL.  
Extrait de la configuration `nginx-local/default.conf` :

```nginx
location /api/misc/time {
    proxy_pass http://microservice-time:5000;
}
location /api/misc/heavy {
    proxy_pass http://microservice-heavy:5000;
}
location /api/products {
    proxy_pass http://microservice-products:5000;
}
location /api/orders {
    proxy_pass http://microservice-orders:5000;
}
location / {
    proxy_pass http://front:80;
}
```

### 1.4 Verification de l'independance

Chaque endpoint est bien traite par le microservice dedie, sans interference.  
Exemple de test sur `/api/misc/time` (reponse instantanee) :

```bash
curl -s http://localhost/api/misc/time
{"time":"2026-04-21T17:59:08.495515","timestamp":1776794348.4955251}
```

La charge sur `/api/misc/heavy` n'affecte pas la disponibilite des autres endpoints, et le scaling du service heavy n'impacte pas les ressources allouees aux autres microservices.

---

## 2. Communication asynchrone avec RabbitMQ

### 2.1 Identification du besoin

Le bottleneck principal de l'application est l'endpoint `/api/misc/heavy` qui simule un calcul long de 2 secondes. Dans une architecture synchrone, l'utilisateur attend cette duree avant d'obtenir une reponse.

Pour ameliorer l'experience utilisateur et la scalabilite, nous avons decide de rendre cette operation asynchrone : l'API accepte immediatement la requete (statut `202 Accepted`), la tache lourde est placee dans une file d'attente et traitee en arriere-plan par des workers.

### 2.2 Mise en place de RabbitMQ

Un service RabbitMQ a ete ajoute a la stack :

```yaml
rabbitmq:
  image: rabbitmq:3-management-alpine
  environment:
    - RABBITMQ_DEFAULT_USER=woody
    - RABBITMQ_DEFAULT_PASS=toys123
  ports:
    - "15672:15672"   # interface web de gestion
```

Une queue durable nommee `heavy_tasks` a ete creee pour stocker les messages.

### 2.3 Workers consommateurs

Un worker Python a ete developpe (`worker.py`) avec les fonctions suivantes :

- Connexion a RabbitMQ et declaration de la queue
- Consommation des messages (un a la fois, avec accuse de reception)
- Execution de la tache lourde (`time.sleep(2)`)
- Stockage du resultat dans Redis avec une cle `heavy_result:<task_id>` (TTL 60 secondes)

Le worker est empaquete dans une image `zeno0711/woodytoys-worker:latest` et deploye avec deux replicas :

```bash
docker service create --name woodytoys_worker --replicas 2 ...
```

### 2.4 Test de la communication asynchrone

Pour valider le fonctionnement sans modifier l'API existante, nous avons publie manuellement un message dans la queue et verifie le traitement par les workers.

Publication du message :

```bash
docker exec $(docker ps -qf "name=woodytoys_rabbitmq") rabbitmqadmin \
  -u woody -p toys123 publish exchange=amq.default routing_key=heavy_tasks \
  payload='{"id":"demo123","name":"test_async"}'
```

Resultat : `Message published`

Recuperation du resultat apres 3 secondes :

```bash
docker exec $(docker ps -qf "name=woodytoys_redis") redis-cli get "heavy_result:demo123"
```

Sortie : `"Computation for test_async completed"`

Les logs des workers confirment le traitement :

```text
INFO:__main__:Processing task demo123 for test_async
INFO:__main__:Result for demo123 stored in Redis
```

Conclusion : Le systeme asynchrone est fonctionnel. L'utilisateur ne subirait pas l'attente de 2 secondes si l'API etait modifiee pour publier dans la queue plutot que d'executer directement `time.sleep()`.

---

## 3. API Gateway - Rate limiting

Pour proteger l'API contre une utilisation abusive, nous avons configure Nginx avec une limite de debit : 10 requetes par minute (avec un burst de 5) sur l'endpoint `/api/misc/time`.

### 3.1 Configuration Nginx

```nginx
limit_req_zone $binary_remote_addr zone=mylimit:10m rate=10r/m;

server {
    listen 80;
    location /api/misc/time {
        limit_req zone=mylimit burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://microservice-time:5000;
    }
    # ... autres locations
}
```

### 3.2 Preuve du bon fonctionnement

Un test de 15 requetes consecutives (avec un delai de 0,3 seconde entre chacune) a ete execute :

```bash
for i in {1..15}; do
  curl -s -o /dev/null -w "Req $i: %{http_code}\n" http://localhost/api/misc/time
  sleep 0.3
done
```

Resultats :

```text
Req 1: 200
Req 2: 200
...
Req 12: 200
Req 13: 429
Req 14: 429
Req 15: 429
```

Les 12 premieres requetes sont acceptees (dans la limite du burst), puis le depassement declenche le code HTTP `429 Too Many Requests`. La limitation est donc effective.

---

## 4. Bilan et observations

| Exigence | Statut | Preuve |
|----------|--------|--------|
| Microservices decoupes | OK | 4 services distincts deployes |
| Routage par endpoint | OK | Nginx redirige correctement |
| Scaling independant | OK | heavy a 5 replicas, products a 3 |
| RabbitMQ installe | OK | Queue `heavy_tasks` declaree |
| Workers consommateurs | OK | Deux replicas traitent les messages |
| Communication asynchrone | OK | Message publie -> resultat stocke dans Redis |
| Rate limiting | OK | Code 429 apres depassement |

### 4.1 Gains en performance (asynchrone)

Si l'API etait modifiee pour publier dans RabbitMQ, le temps de reponse percu par l'utilisateur passerait de 2 secondes a quelques millisecondes (reponse `202 Accepted` immediate). Le traitement lourd serait deporte, permettant de mieux absorber les pics de charge (la file d'attente joue le role de tampon).

### 4.2 Limites et complexite ajoutee

- L'API d'origine n'a pas ete modifiee ; seule l'infrastructure asynchrone est prete. Une integration complete necessiterait de changer le code du producteur.
- La mise en place des microservices et de RabbitMQ ajoute de la complexite operationnelle (surveillance des queues, gestion des workers, monitoring des connexions).
- Le rate limiting n'est applique qu'a un seul endpoint a titre de demonstration ; en production, il faudrait l'etendre aux routes critiques.

---

## 5. Commandes utiles pour l'administration

```bash
# Voir l'etat des microservices
docker service ls | grep microservice

# Augmenter le nombre de workers
docker service scale woodytoys_worker=4

# Consulter les logs des workers
docker service logs woodytoys_worker --tail 50

# Publier un message manuellement dans la queue
docker exec $(docker ps -qf "name=woodytoys_rabbitmq") rabbitmqadmin \
  -u woody -p toys123 publish exchange=amq.default routing_key=heavy_tasks \
  payload='{"id":"test","name":"demo"}'

# Recuperer un resultat depuis Redis
docker exec $(docker ps -qf "name=woodytoys_redis") redis-cli get "heavy_result:test"
```
