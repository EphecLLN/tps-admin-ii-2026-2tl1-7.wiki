# Bug Report — 502 Bad Gateway intermittent sur `/products.php` après ajout du serveur mail

**Auteurs :** MEURIE Gaulthier, PINTO Daniel, TALA TAWEMBE William  
**Date :** 23 mars 2026  
**Infrastructure concernée :** TP5 (service web) / TP7 (service mail)

---

## Résumé

Après le déploiement du serveur mail (`docker-mailserver`) sur le VPS, des erreurs **502 Bad Gateway** apparaissent de manière intermittente sur la page dynamique `https://www.l1-7.ephec-ti.be/products.php`. Les pages statiques (`index.html`, `blog`) restent accessibles sans problème. Les erreurs ne sont pas systématiques : parfois la page charge correctement, parfois non, sans modification de la configuration entre deux tentatives.

---

## Environnement

| Composant | Détail |
|-----------|--------|
| **VPS** | `vps-77e6c7f2` — Debian — IP `91.134.137.153` |
| **Docker** | Engine 26.x |
| **Services actifs** | `dns` (Bind9), `tp5-web-1` (nginx), `tp5-php-1` (PHP-FPM), `tp5-db-1` (MariaDB), `mailserver` (docker-mailserver) |
| **Réseaux Docker** | `web_net` (bridge), `db_net` (bridge, internal), `mailserver_default` (bridge, créé automatiquement) |

---

## Symptômes observés

- `curl -i -H 'Host: www.l1-7.ephec-ti.be' http://127.0.0.1/products.php` retourne aléatoirement :
  - **200 OK** avec le tableau des produits (comportement attendu)
  - **502 Bad Gateway** avec la page d'erreur nginx
- Les pages statiques (`/index.html`, virtualhost `blog`) ne sont jamais affectées.
- Le container `tp5-php-1` est bien en état `Up` lors des erreurs (`docker ps`).
- Le problème est apparu immédiatement après `docker compose up -d` dans `~/mailserver/`, sans modification du compose web.

---

## Logs observés

### Logs nginx (`docker logs tp5-web-1`)

```
2026/03/23 14:42:11 [error] 31#31: *18 connect() failed (110: Connection timed out)
  while connecting to upstream, client: 172.18.0.1, server: www.l1-7.ephec-ti.be,
  request: "GET /products.php HTTP/1.1", upstream: "fastcgi://172.20.0.3:9000",
  host: "www.l1-7.ephec-ti.be"
```

### Logs PHP-FPM (`docker logs tp5-php-1`)

```
[23-Mar-2026 14:42:08] NOTICE: fpm is running, pid 1
[23-Mar-2026 14:42:08] NOTICE: ready to handle connections
```

> Aucune erreur côté PHP-FPM — il est démarré et en attente. Le problème est dans la couche réseau.

---

## Ce qui a déjà été vérifié

- [x] `docker ps` → tous les containers sont `Up`.
- [x] `docker compose ps` (projet web) → services `web`, `php`, `db` en `Up`.
- [x] Redémarrage du container nginx seul → le problème persiste.
- [x] `docker exec tp5-php-1 php -v` → PHP 8.3 opérationnel.
- [x] `curl` sur une page statique → 200 OK systématique.
- [x] La configuration nginx (`fastcgi_pass php:9000;`) n'a pas changé.

---

## Hypothèse de départ (non confirmée)

L'ajout du serveur mail a créé un nouveau réseau Docker (`mailserver_default`) avec un sous-réseau automatiquement attribué par Docker. Il est possible que ce sous-réseau **chevauche** celui de `web_net`, provoquant des conflits de routage au niveau du kernel Linux sur l'hôte. Cela expliquerait le comportement intermittent (certains paquets sont correctement routés, d'autres non, selon l'état des tables ARP/routing).

---

## Pistes de troubleshooting suggérées

1. Inspecter les sous-réseaux de tous les réseaux Docker actifs :
   ```bash
   docker network ls
   docker network inspect web_net | grep Subnet
   docker network inspect mailserver_default | grep Subnet
   ```

2. Comparer avec les routes effectives sur l'hôte :
   ```bash
   ip route show
   ```

3. Tenter de joindre PHP depuis nginx manuellement :
   ```bash
   docker exec tp5-web-1 sh -c "timeout 2 bash -c '</dev/tcp/php/9000' && echo OK || echo FAIL"
   ```

4. Vérifier si le problème disparaît en forçant un sous-réseau fixe dans le compose du serveur mail.

---

## Comportement attendu

La page `products.php` doit retourner un **200 OK** avec le catalogue WoodyToys de manière systématique, indépendamment des autres services déployés sur le VPS.

---

## Comportement obtenu

Retour **502 Bad Gateway** de façon intermittente, uniquement sur les requêtes impliquant PHP-FPM (FastCGI), sans modification de configuration.
