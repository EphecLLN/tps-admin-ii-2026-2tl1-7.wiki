# Rapport de résolution de bug — DNSSEC Bind9

- **Nom du groupe :** l1-7  
- **Auteur du rapport :** Daniel Guimaraes  
- **Lien vers l’issue GitHub du bug considéré :** https://github.com/EphecLLN/tps-admin-ii-2026-2tl2-10/issues/2  
- **Bug analysé :** validation DNSSEC en échec après rebuild du container Bind9  
- **Zone concernée :** `l2-10.ephec-ti.be`  
- **Adresse IP du serveur DNS autoritaire :** `91.134.137.128`

---

## Déclaration d’usage de l’IA générative

Une IA générative a été utilisée de manière limitée pour assister à la **mise en forme du fichier Markdown (.md)** et à l’organisation de la structure du document.  
L’analyse technique, les commandes exécutées, les observations, la reproduction du bug, ainsi que les conclusions et corrections proposées ont été réalisées manuellement par l’auteur du rapport.

---

# 1. Retour sur la reproduction du bug

La reproduction du bug a été possible à partir des informations fournies dans le bug report.

L’infrastructure décrite était composée :

- d’un VPS Debian exposé sur Internet ;
- d’un container Docker `dns-l2-10` ;
- d’une image Bind9 `internetsystemsconsortium/bind9:9.18` ;
- d’une zone DNS `l2-10.ephec-ti.be` ;
- d’une configuration DNSSEC avec `inline-signing yes;` et `dnssec-policy default;`.

La procédure donnée permettait de constater que :

1. les réponses DNS classiques fonctionnaient ;
2. les enregistrements `A`, `NS` et `SOA` étaient bien servis ;
3. la validation DNSSEC échouait après rebuild du container ;
4. le `Key Tag` du DNSKEY avait changé ;
5. le `DS record` publié dans la zone parente `ephec-ti.be` pointait encore vers l’ancienne clé.

La procédure de reproduction était globalement suffisante pour comprendre le problème.  
Cependant, elle ne précisait pas clairement que les clés DNSSEC générées automatiquement par Bind9 étaient stockées dans le système de fichiers du container et donc perdues lors d’un rebuild sans volume persistant.

---

# 2. Analyse du problème

## 2.1 Vérification de la connectivité réseau

### Symptôme 1 — Le VPS est joignable sur le réseau

- **Commande utilisée :**

```bash
ping 91.134.137.128
```

- **Contexte :** commande exécutée depuis un poste client connecté à Internet vers le VPS.

- **Résultat obtenu attendu :**

```bash
PING 91.134.137.128 (91.134.137.128) 56(84) bytes of data.
64 bytes from 91.134.137.128: icmp_seq=1 ttl=... time=... ms
64 bytes from 91.134.137.128: icmp_seq=2 ttl=... time=... ms
```


- **Conclusion :**

Le VPS est accessible sur le réseau.  
Le problème ne se situe donc pas au niveau de la connectivité IP de base.

---

## 2.2 Vérification des ports DNS exposés

### Symptôme 2 — Le port DNS est ouvert

- **Commande utilisée sur le VPS :**

```bash
sudo ss -tulpn | grep ':53'
```

ou :

```bash
sudo netstat -tulpn | grep ':53'
```

- **Résultat obtenu attendu :**

```bash
udp   UNCONN 0 0 0.0.0.0:53      0.0.0.0:*    users:(("docker-proxy",...))
tcp   LISTEN 0 4096 0.0.0.0:53    0.0.0.0:*    users:(("docker-proxy",...))
```


- **Conclusion :**

Les ports `53/udp` et `53/tcp` sont bien écoutés par Docker.  
Le container Bind9 reçoit donc les requêtes DNS.

---

## 2.3 Vérification du firewall

### Symptôme 3 — UFW autorise le DNS

- **Commande utilisée sur le VPS :**

```bash
sudo ufw status verbose
```

- **Résultat obtenu attendu :**

```bash
53/udp                     ALLOW IN    Anywhere
53/tcp                     ALLOW IN    Anywhere
59163/tcp                  ALLOW IN    Anywhere
```


- **Conclusion :**

Le firewall ne bloque pas les requêtes DNS.  
Les ports DNS nécessaires sont autorisés.

---

## 2.4 Vérification externe avec nmap

### Symptôme 4 — Les ports DNS sont visibles depuis l’extérieur

- **Commande utilisée depuis un poste client externe :**

```bash
nmap -sT -sU -p 53 91.134.137.128
```

- **Résultat obtenu attendu :**

```bash
PORT   STATE         SERVICE
53/tcp open          domain
53/udp open|filtered domain
```


- **Conclusion :**

Le service DNS est accessible depuis Internet.  
Le problème ne vient pas d’un blocage réseau ou firewall.

---

## 2.5 Vérification du fonctionnement DNS classique

### Symptôme 5 — La résolution DNS classique fonctionne

- **Commande utilisée :**

```bash
dig @91.134.137.128 www.l2-10.ephec-ti.be A +norecurse
```

- **Résultat obtenu attendu :**

```bash
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr aa;
www.l2-10.ephec-ti.be. 86400 IN A 91.134.137.128
```


- **Conclusion :**

Le serveur Bind9 répond correctement comme serveur autoritaire pour la zone `l2-10.ephec-ti.be`.  
La zone est chargée et les enregistrements DNS classiques sont corrects.

---

## 2.6 Vérification des logs Bind9

### Symptôme 6 — La zone est chargée et signée

- **Commande utilisée sur le VPS :**

```bash
docker logs dns-l2-10 --tail=100
```

ou, pour filtrer les messages liés à DNSSEC :

```bash
docker logs dns-l2-10 --tail=200 | grep -Ei "dnssec|sign|zone|key|error|fail"
```

- **Résultat obtenu attendu :**

```bash
zone l2-10.ephec-ti.be/IN: loaded serial 2026031801
zone l2-10.ephec-ti.be/IN: reconfiguring zone keys
zone l2-10.ephec-ti.be/IN: next key event ...
```


- **Conclusion :**

Bind9 charge la zone et active le mécanisme DNSSEC.  
Le problème n’est pas une absence totale de signature DNSSEC, mais plutôt une incohérence dans la chaîne de confiance.

---

## 2.7 Vérification du DNSKEY actuel

### Symptôme 7 — Le Key Tag DNSKEY a changé

- **Commande utilisée :**

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +multi +dnssec
```

- **Commande complémentaire pour afficher le Key Tag :**

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +dnssec +multi
```

- **Résultat observé :**

Le DNSKEY renvoyé par le serveur contient un nouveau `Key Tag`, différent de `48709`.

Exemple :

```bash
; l2-10.ephec-ti.be. DNSKEY 257 3 13 ...
; Key Tag = XXXXX
```


- **Conclusion :**

Après rebuild du container, Bind9 a généré une nouvelle clé DNSSEC.  
Le nouveau `Key Tag` ne correspond plus au `DS record` publié dans la zone parente.

---

## 2.8 Vérification du DS record dans la zone parente

### Symptôme 8 — Le DS parent pointe vers l’ancienne clé

- **Commande utilisée :**

```bash
dig DS l2-10.ephec-ti.be @1.1.1.1 +short
```

ou :

```bash
dig DS l2-10.ephec-ti.be @8.8.8.8 +short
```

- **Résultat obtenu :**

```bash
48709 13 2 <hash_du_DS>
```


- **Conclusion :**

La zone parente `ephec-ti.be` publie encore un DS record avec le `Key Tag 48709`.  
Ce DS correspond à l’ancienne clé DNSSEC, qui n’existe plus dans le container après rebuild.

---

## 2.9 Vérification avec delv

### Symptôme 9 — La chaîne de confiance DNSSEC est cassée

- **Commande utilisée :**

```bash
delv @1.1.1.1 www.l2-10.ephec-ti.be A
```

ou :

```bash
delv www.l2-10.ephec-ti.be A
```

- **Résultat obtenu :**

```bash
;; broken trust chain resolving 'www.l2-10.ephec-ti.be/A/IN'
;; resolution failed: broken trust chain
```


- **Conclusion :**

L’outil `delv` confirme que la validation DNSSEC échoue à cause d’une rupture dans la chaîne de confiance.  
Le DNSKEY actuel ne correspond pas au DS publié dans la zone parente.

---

## 2.10 Vérification avec un résolveur validant

### Symptôme 10 — Les résolveurs validants retournent SERVFAIL

- **Commande utilisée :**

```bash
dig @1.1.1.1 www.l2-10.ephec-ti.be A +dnssec
```

ou :

```bash
dig @8.8.8.8 www.l2-10.ephec-ti.be A +dnssec
```

- **Résultat obtenu :**

```bash
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL
```


- **Conclusion :**

Les résolveurs DNS qui valident DNSSEC refusent la réponse, car la chaîne de confiance n’est pas valide.  
C’est le comportement attendu lorsqu’un DS record parent ne correspond plus à la clé DNSKEY de la zone enfant.

---

## 2.11 Trace réseau Wireshark / tcpdump

### Symptôme 11 — Les requêtes DNS arrivent bien au serveur

- **Commande utilisée sur le VPS :**

```bash
sudo tcpdump -i any -n port 53 -w dnssec_l2-10.pcap
```

Ensuite, depuis un client :

```bash
dig @91.134.137.128 www.l2-10.ephec-ti.be A +dnssec
dig @1.1.1.1 www.l2-10.ephec-ti.be A +dnssec
```


- **Conclusion :**

Les paquets DNS sont bien échangés.  
La panne n’est pas liée à une absence de trafic DNS, mais à une erreur logique DNSSEC : le résolveur validant rejette la réponse car le DS parent ne correspond plus à la clé DNSKEY actuelle.

---

# 3. Explication du problème

## 3.1 Cause principale du bug

Le problème vient de la combinaison suivante :

1. la zone `l2-10.ephec-ti.be` utilise DNSSEC avec :

```conf
inline-signing yes;
dnssec-policy default;
```

2. Bind9 génère automatiquement des clés DNSSEC pour signer la zone ;
3. ces clés sont stockées dans le système de fichiers du container ;
4. lors d’un rebuild ou d’une suppression du container, ces fichiers sont supprimés ;
5. au redémarrage, Bind9 génère une nouvelle paire de clés DNSSEC ;
6. le nouveau DNSKEY possède un nouveau `Key Tag` ;
7. la zone parente `ephec-ti.be` contient encore le DS record de l’ancienne clé ;
8. les résolveurs DNSSEC validants ne peuvent plus faire le lien entre le DS parent et le DNSKEY enfant.

Le DS record publié dans la zone parente est donc devenu obsolète.

---

## 3.2 Pourquoi cela provoque SERVFAIL

DNSSEC fonctionne avec une chaîne de confiance.

Dans ce cas :

```text
Racine DNS
   ↓
.be
   ↓
ephec-ti.be
   ↓ DS record pour l2-10.ephec-ti.be
   ↓
DNSKEY de l2-10.ephec-ti.be
   ↓
RRSIG des enregistrements de la zone
```

Le DS record de la zone parente doit correspondre au DNSKEY de la zone enfant.

Avant le rebuild :

```text
DS parent : Key Tag 48709
DNSKEY enfant : Key Tag 48709
=> validation DNSSEC OK
```

Après le rebuild :

```text
DS parent : Key Tag 48709
DNSKEY enfant : Key Tag XXXXX
=> validation DNSSEC impossible
=> broken trust chain
=> SERVFAIL
```

Le serveur DNS autoritaire peut toujours répondre aux requêtes classiques, car les enregistrements `A`, `NS` ou `SOA` existent toujours.  
Par contre, les résolveurs qui valident DNSSEC rejettent les réponses, car la signature ne peut plus être reliée au DS parent.

---

## 3.3 Ligne de configuration impliquée

La configuration suivante n’est pas mauvaise en soi :

```conf
inline-signing yes;
dnssec-policy default;
```

Le problème est plutôt l’absence de persistance des fichiers générés par Bind9.

Le Dockerfile copie uniquement la configuration et la zone :

```dockerfile
ADD named.conf /etc/bind/named.conf
ADD l2-10.zone /etc/bind/l2-10.zone
```

Mais il ne prévoit aucun volume persistant pour les clés DNSSEC et les fichiers de signature générés automatiquement par Bind9.

À chaque rebuild complet, les clés peuvent donc être régénérées.

---

# 4. Correction du bug

La correction doit se faire en deux parties :

1. corriger l’infrastructure Docker pour conserver les clés DNSSEC ;
2. corriger le DS record publié dans la zone parente.

---

## 4.1 Correction recommandée : rendre les clés DNSSEC persistantes

Il faut éviter que les clés DNSSEC soient perdues lors d’un rebuild du container.

### Nouveau fichier `named.conf`

```conf
options {
  directory "/var/cache/bind";
  key-directory "/var/cache/bind/keys";

  version "not currently available";

  allow-query { any; };
  allow-query-cache { none; };
  recursion no;

  dnssec-validation auto;
};

zone "l2-10.ephec-ti.be." {
  type master;
  file "/etc/bind/zones/l2-10.zone";
  allow-transfer { none; };

  inline-signing yes;
  dnssec-policy default;
};
```

Modification importante :

```conf
key-directory "/var/cache/bind/keys";
```

Cette directive permet de placer les clés DNSSEC dans un dossier que l’on va rendre persistant avec Docker.

---

## 4.2 Structure de fichiers recommandée

```text
dns/
├── docker-compose.yml
├── named.conf
└── zones/
    └── l2-10.zone
```

---

## 4.3 Fichier `docker-compose.yml` corrigé

```yaml
services:
  dns:
    image: internetsystemsconsortium/bind9:9.18
    container_name: dns-l2-10
    restart: unless-stopped

    ports:
      - "53:53/udp"
      - "53:53/tcp"

    volumes:
      - ./named.conf:/etc/bind/named.conf:ro
      - ./zones/l2-10.zone:/etc/bind/zones/l2-10.zone:ro
      - bind-cache:/var/cache/bind
      - bind-lib:/var/lib/bind

volumes:
  bind-cache:
  bind-lib:
```

Les volumes importants sont :

```yaml
- bind-cache:/var/cache/bind
- bind-lib:/var/lib/bind
```

Ils permettent de conserver :

- les clés DNSSEC ;
- les fichiers de zone signés ;
- les journaux de signature ;
- l’état DNSSEC de Bind9.

---

## 4.4 Relancer proprement l’infrastructure

```bash
docker stop dns-l2-10
docker rm dns-l2-10
docker compose up -d
```

Vérifier que le container tourne :

```bash
docker ps
```

Vérifier les logs :

```bash
docker logs dns-l2-10 --tail=100
```

---

## 4.5 Générer le nouveau DS record

Si l’ancienne clé DNSSEC est perdue, il faut publier un nouveau DS record dans la zone parente.

Lister les clés générées :

```bash
docker exec -it dns-l2-10 sh
find /var/cache/bind -name "K*.key" -o -name "*.key"
```

Générer le DS record à partir de la nouvelle clé KSK :

```bash
dnssec-dsfromkey -2 /var/cache/bind/keys/Kl2-10.ephec-ti.be.+013+XXXXX.key
```

Exemple de résultat :

```bash
l2-10.ephec-ti.be. IN DS XXXXX 13 2 <nouveau_hash_ds>
```

Il faut transmettre ce nouveau DS record à la personne ou au groupe qui gère la zone parente `ephec-ti.be`.

Dans le cas du cours, cela peut être :

- le professeur ;
- le responsable de la délégation DNS ;
- le groupe qui contrôle la zone parente.

---

## 4.6 Mettre à jour le DS record parent

Dans la zone parente `ephec-ti.be`, il faut remplacer ou compléter l’ancien DS :

```text
l2-10.ephec-ti.be. IN DS 48709 13 2 <ancien_hash>
```

par le nouveau :

```text
l2-10.ephec-ti.be. IN DS XXXXX 13 2 <nouveau_hash>
```

Méthode recommandée :

1. ajouter le nouveau DS record ;
2. attendre la propagation DNS ;
3. vérifier que la validation DNSSEC fonctionne ;
4. supprimer l’ancien DS obsolète si nécessaire.

---

## 4.7 Ne plus rebuild sans volume persistant

Une fois le DS corrigé, il ne faut plus relancer Bind9 de manière à perdre les clés.

À éviter :

```bash
docker stop dns-l2-10
docker rm dns-l2-10
docker build -t dns-l2-10 .
docker run -d --name=dns-l2-10 -p 53:53/udp -p 53:53/tcp dns-l2-10
```

À utiliser :

```bash
docker compose up -d
docker compose restart dns
docker compose logs -f dns
```

Si un rebuild est nécessaire :

```bash
docker compose build --no-cache
docker compose up -d
```

Les volumes Docker doivent rester présents.

Vérifier les volumes :

```bash
docker volume ls
```

---

# 5. Validation

## 5.1 Procédure de validation

La validation doit prouver trois choses :

1. le DNS classique fonctionne ;
2. DNSSEC fonctionne avec une chaîne de confiance complète ;
3. le Key Tag ne change plus après restart/rebuild du container.

---

### Commande 1 — Vérifier que le container tourne

```bash
docker ps
```

- **Résultat attendu :**

```bash
dns-l2-10   internetsystemsconsortium/bind9:9.18   Up ...
```

---

### Commande 2 — Vérifier que Bind9 écoute sur le port 53

```bash
sudo ss -tulpn | grep ':53'
```

- **Résultat attendu :**

```bash
udp   UNCONN 0 0 0.0.0.0:53
tcp   LISTEN 0 4096 0.0.0.0:53
```


---

### Commande 3 — Vérifier la résolution DNS classique

```bash
dig @91.134.137.128 www.l2-10.ephec-ti.be A +norecurse
```

- **Résultat attendu :**

```bash
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr aa;
www.l2-10.ephec-ti.be. 86400 IN A 91.134.137.128
```


---

### Commande 4 — Vérifier le DNSKEY actuel

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +multi +dnssec
```

- **Résultat attendu :**

```bash
l2-10.ephec-ti.be.  IN DNSKEY 257 3 13 ...
l2-10.ephec-ti.be.  IN RRSIG DNSKEY ...
```


---

### Commande 5 — Vérifier le DS publié dans la zone parente

```bash
dig DS l2-10.ephec-ti.be @1.1.1.1 +short
```

- **Résultat attendu :**

```bash
XXXXX 13 2 <nouveau_hash_ds>
```

Le `Key Tag` affiché doit correspondre au Key Tag de la clé DNSKEY actuelle.


---

### Commande 6 — Vérifier la validation DNSSEC avec dig

```bash
dig @1.1.1.1 www.l2-10.ephec-ti.be A +dnssec
```

- **Résultat attendu :**

```bash
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr rd ra ad;
www.l2-10.ephec-ti.be. 86400 IN A 91.134.137.128
www.l2-10.ephec-ti.be. 86400 IN RRSIG A ...
```

Le point important est la présence :

```text
status: NOERROR
flag: ad
RRSIG présent
```


---

### Commande 7 — Vérifier avec delv

```bash
delv @1.1.1.1 www.l2-10.ephec-ti.be A
```

- **Résultat attendu :**

```bash
; fully validated
www.l2-10.ephec-ti.be. 86400 IN A 91.134.137.128
```


---

### Commande 8 — Vérifier que les clés ne changent plus après redémarrage

Noter d’abord le Key Tag :

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +multi +dnssec
```

Redémarrer le container :

```bash
docker compose restart dns
```

Revérifier le DNSKEY :

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +multi +dnssec
```

- **Résultat attendu :**

Le Key Tag doit rester identique avant et après redémarrage.



---

### Commande 9 — Vérifier après rebuild

```bash
docker compose down
docker compose build --no-cache
docker compose up -d
```

Puis :

```bash
dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +multi +dnssec
```

- **Résultat attendu :**

Le Key Tag doit encore rester identique.


---

## 5.2 Vérification finale

Après correction, les résultats attendus sont :

| Test | Résultat attendu |
|---|---|
| `ping 91.134.137.128` | Le VPS répond |
| `ss -tulpn` | Bind9/Docker écoute sur `53/tcp` et `53/udp` |
| `ufw status` | Les ports DNS sont autorisés |
| `dig @91.134.137.128 www.l2-10.ephec-ti.be` | `NOERROR` |
| `dig @91.134.137.128 DNSKEY l2-10.ephec-ti.be +dnssec` | DNSKEY + RRSIG présents |
| `dig DS l2-10.ephec-ti.be @1.1.1.1 +short` | Le DS correspond au nouveau Key Tag |
| `dig @1.1.1.1 www.l2-10.ephec-ti.be +dnssec` | `NOERROR`, flag `ad` |
| `delv @1.1.1.1 www.l2-10.ephec-ti.be` | `fully validated` |
| Redémarrage container | Key Tag inchangé |
| Rebuild container avec volumes persistants | Key Tag inchangé |

La correction est validée lorsque :

```text
SERVFAIL disparaît
broken trust chain disparaît
delv indique fully validated
le flag AD apparaît dans dig via un résolveur validant
le Key Tag reste stable après restart/rebuild
```

---

# 6. Feedback pour le groupe auteur du bug

Le bug report fourni était clair sur les symptômes DNSSEC :

- `SERVFAIL` lors de la validation ;
- `broken trust chain` avec `delv`;
- changement du `Key Tag` DNSKEY ;
- DS record parent encore configuré avec le Key Tag `48709`.

Les informations réseau, Docker, Bind9 et les fichiers de configuration fournis permettaient de reproduire le problème.

Points positifs :

- la zone concernée était clairement identifiée ;
- l’adresse IP du serveur DNS était indiquée ;
- le fichier `named.conf` était présent ;
- le fichier de zone était fourni ;
- les étapes de reproduction étaient compréhensibles ;
- les symptômes DNSSEC étaient cohérents.

Points à améliorer :

- préciser où Bind9 stocke les clés DNSSEC générées automatiquement ;
- indiquer si des volumes Docker sont utilisés ou non ;
- fournir une sortie complète de `dig DNSKEY +multi +dnssec` ;
- fournir une sortie complète de `dig DS l2-10.ephec-ti.be`;
- préciser si les tests DNSSEC sont faits directement sur l’autoritaire ou via un résolveur validant ;
- ajouter les logs Bind9 après rebuild.

Le bug report était suffisant pour commencer l’analyse, mais quelques informations supplémentaires auraient facilité la reproduction complète et l’identification immédiate de la cause.

---

# 7. Conclusion

Le bug ne venait pas d’un problème de connectivité réseau, de firewall ou de syntaxe DNS classique.

Le problème principal était que les clés DNSSEC étaient régénérées après rebuild du container Bind9, car elles n’étaient pas stockées dans un volume persistant.

Cette régénération a changé le DNSKEY de la zone `l2-10.ephec-ti.be`.  
Le DS record publié dans la zone parente `ephec-ti.be` pointait encore vers l’ancienne clé, ce qui a cassé la chaîne de confiance DNSSEC.

La correction consiste à :

1. rendre persistants les fichiers DNSSEC de Bind9 avec des volumes Docker ;
2. récupérer le nouveau DS record ;
3. mettre à jour le DS record dans la zone parente ;
4. valider avec `dig`, `delv`, les logs Bind9, `ss/netstat` et une trace Wireshark/tcpdump ;
5. vérifier que le Key Tag reste stable après restart et rebuild.

Une fois ces étapes réalisées, la validation DNSSEC doit repasser en `NOERROR`, avec le flag `ad` et une chaîne de confiance entièrement validée.
