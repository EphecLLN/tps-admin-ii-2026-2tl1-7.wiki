## 1. Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="1024" height="1536" alt="schema" src="https://github.com/user-attachments/assets/3af7f4db-cc1e-47ae-a0fe-fe3bd782d7d6" />


### 1.2. Justification du schéma

L'infrastructure est mixte : une partie legacy (DNS, mail, base de données) tourne dans des conteneurs bridge isolés sur l'hôte, tandis que l'application principale WoodyToys est orchestrée en Docker Swarm (overlay `woodytoys-net`).

#### Segmentation :

| Zone | Description |
|------|-------------|
| **Zone Internet** | Seuls les ports indispensables sont ouverts sur l'IP publique (via UFW). |
| **DMZ implicite** | Les conteneurs exposés publiquement (reverse proxy, front, API) sont dans l'overlay, isolés du reste de l'hôte. |
| **Zone interne** | Base de données MySQL, Redis, RabbitMQ – non accessibles depuis l'extérieur. |

#### Choix des IP :

- L'hôte utilise une IP publique `/32` avec routage par défaut vers `91.134.136.1`.
- Les réseaux Docker bridge (`172.17.0.0/16`, `172.20.0.0/16`, etc.) évitent les conflits avec l'infrastructure physique.
- L'overlay Swarm utilise des IP dynamiques ; le reverse proxy (nginx:alpine) agit comme point d'entrée unique.

#### Lien avec l'analyse de sécurité :

Cette segmentation permet d'appliquer le **principe du moindre privilège** : chaque conteneur n'a accès qu'aux ressources strictement nécessaires. Les flux entrants sont filtrés par UFW puis par Docker iptables.

### 1.3. Identification et description des flux

| Source | Destination | Protocole | Port | Sens | Justification |
|--------|-------------|-----------|------|------|---------------|
| Client Internet | Hôte (ens3) | TCP | 80 | Entrant | Accès HTTP à l'application WoodyToys |
| Client Internet | Hôte (ens3) | TCP | 443* | Entrant | (non ouvert actuellement) – recommandé |
| Client Internet | Hôte (ens3) | TCP | 54321 | Entrant | Administration SSH (port non standard) |
| Client Internet | Hôte (ens3) | TCP/UDP | 53 | Entrant | Serveur DNS public (zones) |
| Client Internet | Hôte (ens3) | TCP | 25,143,587,993 | Entrant | Serveur mail |
| Client Internet | Hôte (ens3) | TCP | 11434 | Entrant | API Ollama (IA) – exposée publiquement |
| Reverse proxy (nginx) | Front (nginx statique) | TCP | 80 | Interne | Délivrance des fichiers HTML/CSS/JS |
| Reverse proxy | API (Python) | TCP | 5000 | Interne | Appels REST pour produits, commandes, etc. |
| API | MySQL (MariaDB) | TCP | 3306 | Interne | Lecture/écriture catalogue, utilisateurs |
| API | Redis | TCP | 6379 | Interne | Cache session, files d'attente |
| Worker | RabbitMQ | TCP | 5672 | Interne | Traitement asynchrone (envoi mails, calculs) |
| API | RabbitMQ | TCP | 5672 | Interne | Publication de tâches |
| Ollama | (aucun flux externe interne) | – | – | – | Service exposé directement |
| DNS | Récursifs (1.1.1.1, 8.8.8.8) | UDP | 53 | Sortant | Résolution externe |

> **Remarque :** le flux HTTPS n'est pas actif (port 443 non ouvert).

### 1.4. Analyse des flux

#### Flux nécessaires :

- **HTTP/80** : indispensable pour le site public.
- **DNS et mail** : services métier exposés volontairement.

#### Flux bloqués / restreints :

- Accès direct aux bases de données (`3306`, `6379`) depuis l'extérieur – bloqué par UFW et Docker.
- Ports Swarm (`2377`, `7946`, `4789`) : filtrés – seules les IP internes du cluster y accèdent.
- Aucun flux entrant vers les workers (pas de port publié).

#### Intégrité & confidentialité :

- **HTTP** : aucun chiffrement → risque élevé. Une terminaison TLS sur le reverse proxy est impérative.
- **Flux internes** : non chiffrés (réseaux Docker). Une attaque par ARP spoofing ou compromission d'un conteneur peut exposer les communications.

#### Surface d'attaque réduite :

- UFW en politique DROP sur INPUT, seuls 8 ports ouverts.
- Les conteneurs non essentiels (ex: hello-world, nginx arrêtés) ne sont pas en cours d'exécution.

---

## 2. Identification des biens et analyse des risques

### 2.1. Identification des biens

| # | Bien | Description | Critique |
|---|------|-------------|----------|
| **Actif 1** | Base de données MySQL (woodytoys_db.1) | Contient les comptes clients, commandes, catalogue produits. |  Oui |
| **Actif 2** | Code source des API et front | Propriété intellectuelle, secrets (clés API) présents dans les images. | Oui |
| **Actif 3** | Données utilisateur (PII) | Noms, adresses, e-mails, historiques de commandes. Soumises au RGPD. |  Oui |
| **Actif 4** | Serveur DNS (dns) | Résolution des noms internes (l1-7.ephec-ti.be) – sa compromission pourrait rediriger le trafic. |  Moyen |
| **Actif 5** | Serveur mail | Stocke les échanges professionnels, vulnérable au spam / phishing. |  Moyen |
| **Actif 6** | API Ollama | Expose un modèle LLM – risque d'injection de prompt, de déni de service ou d'extraction de données. |  Moyen |

### 2.2. Analyse détaillée des risques

| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|------|--------------|--------|------------|--------|--------|----------------|
| **1** | MySQL | Absence de TLS sur les connexions internes | Interception des requêtes SQL par un conteneur malveillant | Moyenne | Élevé | **Élevé** | Forcer TLS dans MySQL, isoler le réseau de la DB (bridge dédié) |
| **2** | MySQL | Mot de passe root par défaut (variable d'env) | Extraction du secret via `docker inspect` | Moyenne | Critique | **Critique** | Secrets Docker Swarm ou Vault. Changer le mot de passe. |
| **3** | API | Entrées utilisateur non validées | Injections SQL, XSS, RCE | Moyenne | Élevé | **Élevé** | ORM paramétré, validation stricte, WAF (ModSecurity) |
| **4** | Ollama | Exposition publique sans authentification | Attaques par prompts malveillants, exfiltration, DoS | Élevée | Élevé | **Critique** | Placer derrière reverse proxy + authentification + rate limiting |
| **5** | DNS | Zone transférée ouverte | Capture de la zone interne, redirection de trafic | Faible | Élevé | **Moyen** | Restreindre transferts de zone, signer DNSSEC |
| **6** | Mail | Pas de SPF/DKIM/DMARC | Usurpation de domaine (phishing) | Élevée | Moyen | **Élevé** | Configurer SPF, DKIM, DMARC + filtrage antispam |
| **7** | Tous | Pas de HTTPS | Écoute des mots de passe / données sensibles sur le réseau public | Élevée | Élevé | **Critique** | Certificat Let's Encrypt + TLS sur reverse proxy |
| **8** | Hôte | SSH exposé sur port 54321 | Bruteforce, attaque par mot de passe faible | Moyenne | Critique | **Élevé** | Authentification par clé (déjà en place), fail2ban, désactiver root login |

---

## 3. Choix des contre-mesures et risques résiduels

### 3.1. Sélection des contre-mesures (budget PME)

-   **HTTPS** : certbot + nginx reverse proxy.
-   **Secrets** : passer à Docker Swarm secrets pour les mots de passe DB et API.
-   **Isolation** : déplacer Ollama derrière le proxy avec une clé statique (coût nul).
-   **TLS interne** : configurer MySQL pour exiger TLS entre API et DB (quelques heures).
-   **WAF de base** : ajouter `libnginx-mod-http-modsecurity` sur le reverse proxy (règles OWASP gratuites).
-   **Fail2ban** : sur le port SSH et HTTP (protection bruteforce).
-   **Sauvegardes automatisées** : DB vers stockage externe (rclone vers bucket OVH).

### 3.2. Risques résiduels acceptables

| Risque | Acceptabilité | Justification |
|--------|---------------|---------------|
| Compromission d'un conteneur via faille 0-day |   Accepté | Infrastructure petite et surveillée. Isolation limite la propagation. |
| Perte des données Redis |   Accepté | Redis non persistant → perte de session possible mais sans impact financier. |
| Absence de chiffrement des logs |   Accepté | Logs contiennent IPs mais pas PII. |
| Attaque DDoS |   Toléré | Aucune protection en place – acceptable pour PME avec faible trafic. |

---

## 4. Monitoring et maintenance

### 4.1. Outils proposés

#### Stack de monitoring :

- **Prometheus + Grafana** (stack libre) : surveiller la charge CPU/RAM des conteneurs, le nombre de requêtes HTTP, la latence, l'état des services.
- **cAdvisor** : collecte des métriques Docker.
- **ELK** (Elasticsearch, Logstash, Kibana) ou **Loki** : centralisation des logs (nginx, API, MySQL).

#### Alertes :

- Via **Alertmanager** (Prometheus) ou **Uptime Kuma** (simple).

**Exemples d'alertes :**
- `container_down` (alerte critique)
- `http_5xx_rate > 5%`
- `disk_free < 10%`

### 4.2. Scripts de vérification

```bash
# Quotidien
docker ps --filter "status=exited"

# Toutes les minutes (cron)
curl -f https://woodytoys.be/health
```

### 4.3. Maintenance régulière

| Tâche | Fréquence |
|-------|-----------|
| Mise à jour des images de base | Hebdomadaire |
| Revue des règles UFW et ports ouverts | Mensuelle |
| Sauvegarde config Docker et `.env` | À chaque déploiement |

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

#### En cas de panne mineure (redémarrage d'un conteneur) :

- Le cluster Swarm recrée automatiquement les tâches défaillantes.
- RabbitMQ et Redis sont redondés (aucun réplica actuellement – **à améliorer**).

#### Pour une panne de l'unique nœud :

- Le site devient indisponible.
- L'activité peut continuer grâce aux procédures manuelles (prise de commandes par téléphone / email).
- Une instance de secours chez un autre fournisseur n'est pas budgétée.
- **Objectif RTO** = 24 heures.

### 5.2. Plan de Reprise après Sinistre (DRP)

#### Objectifs :

| Métrique | Valeur |
|----------|--------|
| **RTO** (Recovery Time Objective) | 4 heures |
| **RPO** (Recovery Point Objective) | 1 heure |

#### Stratégie de sauvegarde :

1. **Base de données** :
   - Dump MySQL toutes les heures (`mysqldump --single-transaction`)
   - Compressé et envoyé vers serveur externe (rsync ou S3 compatible)
   - Conservation : 7 jours

2. **Images Docker** :
   - Stockées sur Docker Hub (privé) ou registre local sauvegardé

3. **Volumes persistants** (ex: redis-data) :
   - Backup quotidien via `docker run --rm -v ...` vers NFS

#### Procédure de reprise après attaque avec exemple : ransomware

**Étape 1 : Isolation**
```bash
docker service rm woodytoys_api
iptables -I INPUT -s <ip_attaquant> -j DROP
```

**Étape 2 : Analyse**
- Examiner les logs : `docker logs <container>`
- Identifier la porte d'entrée

**Étape 3 : Restauration**
```bash
# 1. Arrêter tous les services
docker stack rm woodytoys

# 2. Supprimer les volumes compromis
docker volume rm <volume>

# 3. Restaurer la DB depuis sauvegarde propre
# (procédure spécifique selon le gestionnaire de backup)

# 4. Redéployer les services
docker stack deploy -c docker-compose-woodytoys.yml woodytoys --prune
```

**Étape 4 : Sécurisation**
- Rotation des mots de passe DB
- Rotation des clés API
- Vérification des checksums des fichiers

**Étape 5 : Réouverture**
- Réactiver les règles firewall
- Réactiver le monitoring

**Étape 6 : Test du DRP**
- Simulation tous les 3 mois (restauration sur nœud de test)

---

