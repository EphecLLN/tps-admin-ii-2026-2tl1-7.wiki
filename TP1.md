# TP1 — Découverte de Docker

- **Noms des auteurs** : MEURIE  
- **Date de réalisation** : 02.02.26

## 1. Premier container

### 1.1 Hello World

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande ?

En un premier temps, il cherche si l'image existe, puis s'il la trouve il lance le container correspondant.  
Dans notre cas il n'existe pas, donc il l'a généré avant de l'exécuté ce qui donne comme retour 'Hello From Docker'.

### 1.2 Observer un container

Retrouvez les informations suivantes sur le container lancé précédemment :

1. Quel est son identifiant ? -> gifted_banzai  
2. Quel est son nom ? -> b7b0262185a3c0b65ee0cb099cd7caada2ca99df974cedebdee4750037a7c1ef  
3. Quel est son état ? -> running  
4. Quel est le nom de son image ? Avez-vous vu au point 1.1. d'où cette image provenait ? -> hello-world  
5. Quelle commande le container a-t-il exécuté ? -> --  
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique ? -> same

### 1.3 Les images

1. Quelles informations voyez-vous ? Quel est le lien avec ce que vous avez observé auparavant ?

`hello-world   latest    05813aedc15f   5 months ago   20.3kB`

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
-> mm infos.

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.

```bash
docker rm -f <container_id>
```

## 2. Utiliser un container

### 2.1 Interagir avec un container

1. A quoi servent les options `i` et `t` dans la commande ci-dessus ?  
-> interagir par le terminal

2. Chaque container Docker est destiné à exécuter une commande unique. Quelle est-elle dans ce cas-ci ?  
--> 'bash'

3. Dans le container, quels sont les processus présents ? Et leurs PIDs ?

```text
docker top 7d3cab6936d280e3c35009eaf55e9c2fd8aedd6c8a17540783173fb0ab3bce08
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                462                 439                 0                   13:44               pts/0               00:00:00            bash
```

4. Avec quel utilisateur êtes-vous loggé ?  
root -> super user /master /admin

5. Votre container a-t'il accès à Internet ? Qui est son résolveur ?  
--> 172.17.0.1

### 2.2 Inspecter un container

1. Chaque container dispose d'une interface réseau. Quelle est l'adresse **IP** de l'interface de votre container ?
2. Votre container a-t'il des **ports** ouverts ?

Container de test utilisé :

```bash
docker run -d --name tp1-ubuntu ubuntu:latest sleep infinity
```

1) Adresse IP de l'interface du container :

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' tp1-ubuntu
```

Résultat : `172.17.0.3`

2) Ports ouverts (publiés) :

```bash
docker port tp1-ubuntu
```

Résultat : aucun port publié (aucun mapping / aucun service exposé).

Remarque : l'image `ubuntu:latest` est minimale, les outils `ss`/`netstat` ne sont pas présents par défaut (donc pas de listing des ports internes via ces outils dans ce container).

### 2.3 Faire tourner un service dans un container

- Qu'avez-vous observé au niveau des "ports" ? Expliquez et illustrez votre réponse avec des screenshots.

Service de test utilisé : nginx.

```bash
docker run -d --name tp1-nginx -p 8081:80 nginx:stable
docker ps --format "table {{.Names}}\t{{.Ports}}"
curl -I http://127.0.0.1:8081
```

Observation :
- Le service écoute sur le port **80** dans le container.
- On publie ce port via un mapping vers un port du host : **8081 → 80**.

Remarque : l'outil `ss` n'est pas présent dans l'image nginx utilisée ici (la commande `docker exec ... ss` échoue).

## 3. Construire des images

### 3.1 Figer un container

Objectif : figer l'état d'un container (après modification) sous forme d'une nouvelle image.

Procédure :

```bash
docker exec -it tp1-nginx sh -lc "echo 'TP1 commit test' > /usr/share/nginx/html/tp1.txt"
docker commit tp1-nginx tp1-nginx-commit:1
docker run --rm -d --name tp1-nginx-commit-run -p 8082:80 tp1-nginx-commit:1
curl -s http://127.0.0.1:8082/tp1.txt
```

Résultat (digest) : `sha256:6d1988cf1552ec6e1f1903267455639f5d036a27b0852fbcfb190bb6bd4295ab`

### 3.2 Créer une image sur base d'un Dockerfile

Dockerfile (répertoire `~/tp1-dockerfile`) :

```dockerfile
FROM nginx:stable
RUN printf '<h1>TP1 - image via Dockerfile</h1>\n' > /usr/share/nginx/html/index.html
```

Build & validation :

```bash
docker build -t tp1-nginx-dockerfile:1 .
docker run --rm -d --name tp1-nginx-df -p 8083:80 tp1-nginx-dockerfile:1
curl -s http://127.0.0.1:8083/ | head
```

Image (sha) : `sha256:93026ee48b0933513d8b44a2f81737c7b5e9696c30798b183ce2142ec2b6efe3`

## 4. Exercices récapitulatifs

### 4.1 Démarrer un serveur Web Apache

```bash
docker run --rm -d --name tp1-apache -p 8084:80 httpd:2.4
curl -I http://127.0.0.1:8084 | head -n 5
docker logs --tail 50 tp1-apache
```

Validation :
- `HTTP/1.1 200 OK`
- `Server: Apache/2.4.66 (Unix)`
- Warning attendu : `Could not reliably determine the server's fully qualified domain name...` (ServerName non défini).

### 4.2 Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ?
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte ? Illustrez avec un screenshot.

1) Configuration ports :
- Mapping : `-p 5353:53/udp` et `-p 5353:53/tcp`

2) Trace Wireshark :
- TODO : ajouter le screenshot montrant les échanges DNS (requête vers 127.0.0.1:5353 + réponse), par exemple avec :

```bash
dig @127.0.0.1 -p 5353 www.google.com
```

### 4.3 Container avec script Python

TODO : à documenter (Dockerfile / script / commandes de build & run / validation).