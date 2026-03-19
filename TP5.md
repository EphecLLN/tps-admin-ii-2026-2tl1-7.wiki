# TP5 — Configuration du service web public

## Mise en place de l'environnement de travail

Infrastructure utilisée :
- VPS `vps-77e6c7f2` (Debian) à l'adresse publique `91.134.137.153`.
- Services principaux :
  - DNS autoritaire Bind (container `dns`, image `woody-dns:latest`).
  - Service web (TP5) dans un projet Docker Compose sous `/home/azeno/tp5` :
    - `tp5-web-1` : serveur `nginx:stable` exposé sur le port 80/TCP.
    - `tp5-php-1` : PHP-FPM (image construite localement `tp5-php`).
    - `tp5-db-1` : base de données `mariadb:11`.

Organisation des fichiers pour le service Web :
- Sur le VPS (`/home/azeno/tp5`) :
  - `docker-compose.yaml` : définition des services `web`, `php`, `db` et du volume `db_data`.
  - `nginx/nginx.conf` : configuration complète de nginx (virtual hosts + logs + FastCGI).
  - `html/www/index.html` : page d'accueil du site principal `www.l1-7.ephec-ti.be`.
  - `html/blog/index.html` : page d'accueil du blog `blog.l1-7.ephec-ti.be`.
  - `html/www/products.php` : page PHP dynamique affichant le catalogue WoodyToys.
  - `db/init.sql` : script d'initialisation MariaDB (création de la base `woodytoys`, de la table `products` et insertion des données).
  - `php/Dockerfile` : image PHP-FPM basée sur `php:8.3-fpm` avec extension `mysqli`.
- Sur Github :
  - Même arborescence prévue (`nginx/`, `html/`, `db/`, `php/`, `docker-compose.yaml`) pour versionner la configuration et la documentation.

## 1. Configuration de base d'un serveur web

Configuration de base pour le premier site (`www.l1-7.ephec-ti.be`) :
- Serveur `nginx:stable` dans le container `tp5-web-1`.
- Fichier de configuration monté depuis le VPS : `./nginx/nginx.conf` → `/etc/nginx/nginx.conf`.
- Points clés :
  - Logs :
    - `log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';`
    - `access_log /dev/stdout log_per_virtualhost;`
    - `error_log /dev/stderr;`
  - PHP :
    - `location ~* \.php$ { fastcgi_pass php:9000; ... }`

Virtual Hosting :
- Deux virtual hosts :
  - `www.l1-7.ephec-ti.be` → `/var/www/html/www/`
  - `blog.l1-7.ephec-ti.be` → `/var/www/html/blog/`
- Validation (depuis le VPS) :
  - `curl -i -H 'Host: www.l1-7.ephec-ti.be' http://127.0.0.1/` → 200 + "WoodyToys - Groupe 2TL1-7"
  - `curl -i -H 'Host: blog.l1-7.ephec-ti.be' http://127.0.0.1/` → 200 + "Blog - Groupe 2TL1-7"

Configuration des logs :
- Les fichiers `/var/log/nginx/access.log` et `/var/log/nginx/error.log` sont redirigés vers stdout/stderr :
  - `access.log -> /dev/stdout`
  - `error.log -> /dev/stderr`
- Validation :
  - `docker exec -it tp5-web-1 ls -la /var/log/nginx`
  - `docker logs tp5-web-1` (on voit notamment des requêtes externes en 404 avec le champ `$host`).

Screenshots conseillés :
- `curl` (www + blog) montrant HTTP 200 + contenu attendu.
- Extrait `docker logs tp5-web-1` montrant le format `log_per_virtualhost`.

## 2. Site web dynamique

Mise en oeuvre :
- **DB** : MariaDB (`tp5-db-1`) initialisée via `db/init.sql`.
- **PHP-FPM** : image construite via `php/Dockerfile` (extension `mysqli`).
- **App** : `html/www/products.php` lit la DB `woodytoys` et affiche la table `products` sous forme de tableau HTML.

Validation :
- `curl -i -H 'Host: www.l1-7.ephec-ti.be' http://127.0.0.1/products.php` → 200 + tableau listant les 5 produits.

Procédure de validation (scénarios) :
1. **Disponibilité des containers**
   - `docker ps` et `docker compose ps` → `web/php/db` en `Up`.
2. **Statique (virtual hosts)**
   - `curl` sur `/` avec Host `www` et `blog` → 200 + contenu attendu.
3. **Dynamique**
   - `curl` sur `/products.php` avec Host `www` → 200 + tableau produits.
4. **Logs**
   - `docker logs tp5-web-1` → présence de `$host` dans les lignes de log.

Docker Compose :
- `docker-compose.yaml` décrit `db`, `php`, `web` et un volume `db_data`.
- Validation :
  - `docker compose up -d`
  - Rejouer les mêmes tests `curl` → comportement identique.

Remarque :
- Les tentatives de connexion directes à la DB via `docker exec ... mariadb -uroot -p` renvoient `Access denied` si le mot de passe root n'est pas fourni correctement. La validation fonctionnelle est effectuée via l'application (`products.php`).

