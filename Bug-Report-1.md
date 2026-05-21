
## 1. Retour sur la reproduction du bug

La reproduction a été effectuée sur une infrastructure identique à celle décrite : trois services distincts (DNS Bind9, Web Nginx, Mail Docker-Mailserver) lancés via docker compose dans des répertoires séparés, sans réseau partagé explicite entre eux.

 Après avoir cloné le dépôt et démarré chaque service avec `docker compose up -d`, nous avons  tenté d'envoyer un e-mail vers une adresse externe (Gmail). Le constat a été immédiat : le message reste bloqué indéfiniment dans la file d'attente. Les logs du conteneur mail montrent des erreurs de résolution DNS pour les domaines externes. 


## 2. Analyse du problème

### Symptôme 1 – Envoi d'un e-mail vers l'extérieur

- **Commande :** depuis l'hôte hébergeant les conteneurs, exécuter
  ```bash
  docker exec mailserver /bin/sh -c 'echo "Test" | mail -s "Test" x@gmail.com'
  ```

- **Résultat :** la commande se termine sans erreur, mais l'e-mail n'arrive jamais.
  Affichage de la file d'attente :
  ```bash
  docker exec mailserver mailq
  ```
  → Affiche le message en attente avec une raison "Connection timed out" ou "Name service error".

- **Conclusions :**
  - Le serveur mail accepte le message en local mais ne parvient pas à le délivrer.
  - L'erreur semble liée à la résolution DNS du serveur MX du domaine destinataire (gmail.com).

### Symptôme 2 – Logs du conteneur mail

- **Commande :**
  ```bash
  docker compose -f mail/compose.yaml logs --tail=50 mailserver
  ```

- **Résultat obtenu :** extrait  des logs :
  ```
  postfix/smtp[...]: to=<x@gmail.com>, relay=none, delay=..., 
  status=deferred (Name service error for name=gmail.com type=MX: 
  Host not found, try again)
  ```

- **Conclusions :**
  - Postfix (le MTA) n'arrive pas à obtenir l'enregistrement MX de gmail.com.
  - En l'absence de résolution DNS fonctionnelle, l'envoi est reporté (deferred).

### Symptôme 3 – Test de résolution DNS depuis le conteneur mail

- **Commande :**
  ```bash
  docker exec mailserver dig gmail.com MX
  ```

- **Résultat :** la commande échoue (timeout ou connection timed out; no servers could be reached).
  
  Vérification du resolveur :
  ```bash
  docker exec mailserver cat /etc/resolv.conf
  ```
  → Pointe vers 127.0.0.11 (DNS interne de Docker) mais aucun serveur DNS externe ne répond.

- **Conclusions :**
  - Le conteneur mail n'a aucun accès à un résolveur DNS valide.
  - Le DNS de Docker (127.0.0.11) ne fonctionne pas correctement en raison de l'absence de réseau commun avec le conteneur Bind9.

### Symptôme 4 – Connectivité réseau entre les conteneurs

- **Commande :** depuis le conteneur mail, pinger le conteneur DNS :
  ```bash
  docker exec mailserver ping <x>
  ```

- **Résultat :** 100% de perte, réseau inaccessible.
  
  Listage des réseaux :
  ```bash
  docker network ls
  ```
  → Chaque service est sur son réseau par défaut (dns_default, mail_default, web_default), isolé des autres.

- **Conclusions :**
  - Les conteneurs ne partagent aucun réseau Docker commun.
  - Le serveur mail ne peut donc ni interroger Bind9 (pour la zone locale m1-1.ephec-ti.be) ni atteindre un résolveur récursif externe via le conteneur DNS.


## 3. Explication du problème

### Le bug en lui-même

Dans les configurations fournies, chaque service est lancé dans son propre répertoire avec son propre fichier `compose.yaml`. Aucun réseau externe n'est défini, et les conteneurs ne sont pas reliés entre eux. Par conséquent, Docker crée un réseau isolé par défaut pour chaque stack (préfixe `dns_default`, `mail_default`, etc.).

### Pourquoi cela mène aux symptômes observés

Le serveur mail (Docker-Mailserver) a besoin d'un résolveur DNS pour :

- Trouver les serveurs MX des domaines externes (gmail.com, etc.)
- Éventuellement résoudre des noms internes

Faute de réseau partagé avec le conteneur Bind9, et faute de forwarder externe configuré dans le mailserver, l'absence totale de résolution DNS bloque l'acheminement des messages.

Docker fournit par défaut un résolveur interne (127.0.0.11) qui ne sait interroger que les services situés sur le même réseau. Comme le mailserver est isolé sur son propre réseau, ce résolveur n'a accès ni à Bind9 ni aux serveurs DNS extérieurs.



## 4. Correction du bug

Pour résoudre le problème, il faut placer les conteneurs mailserver et bind9 sur un réseau Docker commun, et configurer le mailserver pour utiliser Bind9 comme résolveur DNS.

### Étapes de correction

#### 1. Créer un réseau Docker partagé

```bash
docker network create mail-dns-net
```

#### 2. Modifier le fichier `dns/compose.yaml`

Ajouter le réseau personnalisé :

```yaml
services:
  bind9:
    # ... configuration ...
    networks:
      - mail-dns-net

networks:
  mail-dns-net:
    external: true
```

#### 3. Modifier le fichier `mail/compose.yaml`

De façon similaire :

```yaml
services:
  mailserver:
    # ... configuration ...
    networks:
      - mail-dns-net
    dns: bind9  

networks:
  mail-dns-net:
    external: true
```

La ligne `dns: bind9` force le conteneur mail à utiliser le conteneur Bind9 comme serveur DNS.

#### 4. Redémarrer les services dans l'ordre

```bash
cd dns && docker compose down && docker compose up -d
cd ../mail && docker compose down && docker compose up -d
```

> **Note :** Le service web n'a pas besoin d'être modifié pour ce bug.

> **Alternative :** Une approche plus simple, sans modifier les `compose.yaml`, est de lancer les deux stacks dans le même réseau en ligne de commande, mais l'approche ci-dessus est pérenne.



## 5. Validation

### Procédure

1. **Vérifier que les deux conteneurs partagent bien le même réseau**
   ```bash
   docker network inspect mail-dns-net
   ```

2. **Tester la résolution DNS via Bind9 depuis le conteneur mail**
   ```bash
   docker exec mailserver dig @bind9 gmail.com MX
   ```

3. **Envoyer un e-mail vers un domaine externe**
   ```bash
   docker exec mailserver /bin/sh -c 'echo "Correction test" | mail -s "Validation" destination-externe@gmail.com'
   ```

4. **Surveiller les logs pour confirmer l'envoi réussi**
   ```bash
   docker compose -f mail/compose.yaml logs -f mailserver
   ```

5. **Vérifier que la file d'attente se vide**
   ```bash
   docker exec mailserver mailq
   ```

### Vérification

#### 1. Inspection du réseau

```bash
$ docker network inspect mail-dns-net --format '{{range .Containers}}{{.Name}} {{end}}'
bind9 mailserver
```

Les deux conteneurs sont présents.

#### 2. Test de résolution MX

```bash
$ docker exec mailserver dig @bind9 gmail.com MX +short
20 alt2.gmail-smtp-in.l.google.com.
10 alt1.gmail-smtp-in.l.google.com.
40 alt4.gmail-smtp-in.l.google.com.
30 alt3.gmail-smtp-in.l.google.com.
5 gmail-smtp-in.l.google.com.
```

La résolution fonctionne correctement via Bind9.

#### 3. Envoi d'un e-mail

```bash
$ docker exec mailserver /bin/sh -c 'echo "Test OK" | mail -s "Validation bug" x@gmail.com'
```

#### 4. Logs du mailserver

Extrait :

```
postfix/smtp[...]: to=<test-externe@gmail.com>, relay=gmail-smtp-in.l.google.com[...], status=sent (250 2.0.0 OK)
```

Le message a été accepté par le serveur Gmail.

#### 5. File d'attente

```bash
$ docker exec mailserver mailq
Mail queue is empty
```

Aucun message restant en attente.



## Conclusion

 Le serveur mail peut désormais envoyer des messages vers des domaines externes. La mise en place d'un réseau Docker partagé entre les conteneurs Bind9 et Docker-Mailserver a permis au serveur mail d'accéder à un résolveur DNS fonctionnel, éliminant ainsi les erreurs de résolution des serveurs MX externes.