# TP6 : Sécurisation du service web public

**Auteur :** MEURIE Gaulthier  
**Date de réalisation :** 22 mars 2026

---

## 2. Sécurisation serveur

### État de sécurisation du serveur

| Niveau | Mesures implémentées |
|--------|----------------------|
| **VPS (hôte)** | - Authentification SSH par clé (`PasswordAuthentication no`) <br> - Port SSH modifié (54321 et 56420) <br> - UFW actif avec politique deny par défaut <br> - Fail2ban actif pour SSH |
| **Docker Engine** | - Version à jour (dernière stable) <br> - Utilisation d'images officielles (`nginx:latest`, `mariadb:11.1`, `php:8.3-fpm`) <br> - Seuls les ports 80 et 443 exposés sur l'hôte |
| **Containers** | - Réseaux isolés (`web_net` et `db_net`) <br> - Aucun port exposé pour PHP et MariaDB <br> - Volumes pour persistance des données |
| **Services** | - Nginx configuré avec HTTPS <br> - PHP-FPM avec mysqli uniquement <br> - MariaDB avec utilisateur non privilégié |

---

## 3. Sécurisation des données

### 3.1. Isolation de la base de données

**Modifications effectuées :**

Création de deux réseaux Docker distincts dans `docker-compose.yml` :

```yaml
networks:
  web_net:
    driver: bridge
  db_net:
    driver: bridge
    internal: true   # Réseau interne, inaccessible depuis l'extérieur
```

**Affectation des containers :**

- `web_net` : Nginx et PHP (communication pour PHP-FPM)
- `db_net` : PHP et MariaDB (communication pour la base de données)

**Procédure de validation :**

```bash
# Vérifier que Nginx ne peut pas accéder à MariaDB
docker exec nginx ping mariadb
# Résultat attendu : ping: bad address 'mariadb' (ou timeout)

# Vérifier que PHP peut accéder à MariaDB
docker exec php ping mariadb
# Résultat attendu : réponse du container

# Vérifier les réseaux
docker inspect nginx | grep -A 10 Networks
docker inspect php | grep -A 10 Networks
docker inspect mariadb | grep -A 10 Networks
```

---

### 3.2. Configuration d'un utilisateur non privilégié

**Modifications effectuées :**

Création de l'utilisateur `wt-user` dans le script d'initialisation (`db/sql/init.sql`) :

```sql
CREATE USER IF NOT EXISTS 'wt-user'@'php' IDENTIFIED BY 'wt-pwd-2024';
GRANT SELECT ON woodytoys.* TO 'wt-user'@'php';
FLUSH PRIVILEGES;
```

**Variables d'environnement (`db.env`) :**

```
MARIADB_USER=wt-user
MARIADB_PASSWORD=wt-pwd-2024
MARIADB_HOST=mariadb
MARIADB_DATABASE=woodytoys
```

**Adaptation du script PHP (`html/www/products.php`) :**

```php
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbhost = getenv('MARIADB_HOST');

$connect = mysqli_connect($dbhost, $dbuser, $dbpass);
```

**Procédure de validation :**

```bash
# Vérifier les privilèges de wt-user
docker exec mariadb mariadb -uroot -pchange_me_root_pwd -e "SHOW GRANTS FOR 'wt-user'@'php';"
```

**Résultat attendu :**

```
GRANT SELECT ON `woodytoys`.* TO `wt-user`@`php`
```

**Tentative d'opération dangereuse (doit échouer) :**

```bash
docker exec php sh -c 'mysql -h mariadb -u wt-user -pwt-pwd-2024 -e "DROP TABLE woodytoys.products;"'
```

**Résultat :** `ERROR 1142 (42000) at line 1: DROP command denied to user 'wt-user'@'php' for table 'products'`

---

### 3.3. Backup de la DB

**Procédure de backup :**

```bash
# Sauvegarde de toutes les bases de données
docker exec mariadb mariadb-dump -uroot -pchange_me_root_pwd --all-databases > ~/backup/all-databases-$(date +%Y%m%d).sql

# Sauvegarde de la base woodytoys uniquement
docker exec mariadb mariadb-dump -uroot -pchange_me_root_pwd woodytoys > ~/backup/woodytoys-$(date +%Y%m%d).sql

# Compression du backup
gzip ~/backup/woodytoys-$(date +%Y%m%d).sql
```

**Volume de persistance** dans `docker-compose.yml` :

```yaml
volumes:
  mariadb_data:
```

> Les données sont persistantes même après suppression du container.

---

### 3.4. Logs de la DB

**Accès aux logs :**

```bash
# Logs en temps réel
docker logs mariadb -f

# Dernières 50 lignes
docker logs mariadb --tail 50
```

> L'image officielle MariaDB redirige automatiquement les logs vers stdout/stderr, ce qui les rend accessibles via Docker.

---

## 4. Sécurisation des communications avec HTTPS

### 4.1. HTTPS via un certificat auto-signé

#### 4.1.1. Génération du certificat auto-signé avec OpenSSL

**Commande utilisée :**

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout nginx/ssl/nginx-selfsigned.key \
    -out nginx/ssl/nginx-selfsigned.crt \
    -subj "/C=BE/ST=Brussels/L=Brussels/O=WoodyToys/CN=www.l1-7.ephec-ti.be"
```

> **Question :** Que pense votre navigateur du certificat utilisé ? Pourquoi ? Expliquez la problématique.
>
> **Réponse :** Le navigateur affiche un avertissement de sécurité car le certificat est auto-signé. La chaîne de confiance ne remonte pas jusqu'à une autorité de certification reconnue. Le navigateur ne peut pas vérifier que le certificat est bien celui du site légitime. Cela permet des attaques de type "man-in-the-middle" où un attaquant pourrait fournir un faux certificat.

#### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost www

**Configuration Nginx finale :**

```nginx
server {
    listen 443 ssl;
    server_name www.l1-7.ephec-ti.be;
    root /var/www/html/www;
    index index.html index.php;

    ssl_certificate /etc/nginx/ssl/nginx-selfsigned.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx-selfsigned.key;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        fastcgi_pass php:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}

server {
    listen 80;
    server_name www.l1-7.ephec-ti.be;
    return 301 https://$host$request_uri;
}
```

---

### 4.2. Obtention d'un certificat Let's Encrypt pour le site www

**Installation et obtention du certificat :**

```bash
# Installation de certbot dans le container Nginx
docker exec nginx apt update
docker exec nginx apt install -y certbot

# Obtention du certificat
docker exec nginx certbot certonly --webroot -w /var/www/html/www \
    -d www.l1-7.ephec-ti.be \
    --non-interactive --agree-tos \
    --email ERA02449@students.ephec.be
```

**Questions :**

En examinant les logs dans `/var/log/letsencrypt/letsencrypt.log` :

- **Trois challenges ACME proposés :** `http-01`, `dns-01`, `tls-alpn-01`
- **Token utilisé :** `enPxmK5Kqw5pN_SNguWPSZnXmhT8e8PQvHzlKWp69vs`
- **Configuration nginx temporaire :** Certbot crée temporairement un fichier dans `/etc/nginx/sites-enabled/` ou modifie directement `/etc/nginx/nginx.conf` pour ajouter la `location /.well-known/acme-challenge/`
- **URL du token :** `http://www.l1-7.ephec-ti.be/.well-known/acme-challenge/enPxmK5Kqw5pN_SNguWPSZnXmhT8e8PQvHzlKWp69vs`
- **Certificat reçu :** Le certificat se compose de 2 parties : le certificat lui-même et la chaîne de l'AC
- **Emplacement des fichiers :** `/etc/letsencrypt/live/www.l1-7.ephec-ti.be/` (`fullchain.pem`, `privkey.pem`, `cert.pem`, `chain.pem`)
- **Vérification de la configuration nginx :** Certbot a ajouté une `location /.well-known/acme-challenge/` pour permettre les challenges de renouvellement.

**Site avec certificat Let's Encrypt :**

```bash
curl https://www.l1-7.ephec-ti.be/products.php
```

> Le certificat est maintenant accepté sans avertissement.

**Examen du certificat avec OpenSSL :**

```bash
docker exec nginx openssl x509 -in /etc/letsencrypt/live/www.l1-7.ephec-ti.be/fullchain.pem -noout -text | grep -E "Issuer:|Subject:"
```

**Résultat :**

```
Issuer: C = US, O = Let's Encrypt, CN = E6
Subject: CN = www.l1-7.ephec-ti.be
```

> La signature est celle de Let's Encrypt (Issuer), une autorité de certification reconnue.

**Statut HTTPS du blog :**

```bash
curl https://blog.l1-7.ephec-ti.be
```

**Résultat :** Le blog n'a pas de certificat. La connexion échoue avec une erreur SSL.

**Correction — deux possibilités :**
1. Obtenir un certificat Let's Encrypt séparé pour `blog`
2. Obtenir un certificat wildcard `*.l1-7.ephec-ti.be`

---

### 4.3. Obtention manuelle d'un certificat pour le domaine (Wildcard)

**Procédure pour un certificat wildcard (optionnel) :**

```bash
# Mode manuel avec challenge DNS
docker exec nginx certbot certonly --manual --preferred-challenges=dns \
    -d "*.l1-7.ephec-ti.be" \
    --non-interactive --agree-tos \
    --email ERA02449@students.ephec.be
```

> **Remarque :** Le challenge DNS nécessite l'ajout d'un record TXT `_acme-challenge.l1-7.ephec-ti.be` dans la zone DNS, ce qui n'était pas possible avec les accès disponibles.

**Configuration Nginx pour utiliser le wildcard :**

```nginx
ssl_certificate /etc/letsencrypt/live/l1-7.ephec-ti.be/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/l1-7.ephec-ti.be/privkey.pem;
```
