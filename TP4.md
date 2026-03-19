# TP4 — Mise en place et sécurisation du DNS public

- **Noms des auteurs** : MEURIE Gaulthier  
- **Date de réalisation** : 17.03.2026

## 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**. Nous utilisons comme domaine parent **ephec-ti.be**, et notre sous-domaine est `l1-7.ephec-ti.be.`.

### 1.1 Préparation

#### Organisation du VPS

Hiérarchie / répertoires utilisés (VPS `vps-77e6c7f2`, IP `91.134.137.153`) :
- Répertoire DNS (Bind) : `/home/woody/dns/`
  - Config : `/home/woody/dns/config/named.conf`
  - Zones : `/home/woody/dns/zones/l1-7.ephec-ti.be.zone`
  - Dockerfile : `/home/woody/dns/Dockerfile`
- Répertoire TP5 (web) : `/home/azeno/tp5/` (présence de `docker-compose.yaml`)

#### Repository Github et Wiki

Structure proposée (exemple) :
- Repository :
  - `dns/` (Bind : `named.conf`, fichier de zone, Dockerfile)
  - `web/` (TP5 : nginx/php/db + compose)
  - `docs/` (procédures, commandes de validation)
- Wiki :
  - 1 page par TP (TP3/TP4/TP5)
  - 1 page "Runbook" : démarrage, validation, troubleshooting

#### Méthode de configuration

Procédure retenue :
- Travail sur le VPS, stockage des fichiers sous `/home/woody/dns/`.
- Déploiement via Docker (Bind dans un container), publication des ports DNS (53/udp + 53/tcp).
- Activation DNSSEC (preuves via présence de `RRSIG` avec `dig +dnssec`).

#### Nom de domaine

Nom de domaine (zone) :
- `l1-7.ephec-ti.be.`

Serveur DNS (autoritaire) :
- Hostname : `ns.l1-7.ephec-ti.be.`
- Adresse IP : `91.134.137.153`

### 1.2 Mise en place du serveur autoritaire

#### 1.2.1 Premier test du container

Observation (comportement attendu avant la configuration autoritaire stricte) :
- Un Bind "par défaut" se comporte souvent comme un résolveur récursif/caching (capable de résoudre des domaines externes).

Conclusion :
- Ce n'est pas le mode souhaité : on veut un **serveur autoritaire** pour `l1-7.ephec-ti.be.`, donc la récursion doit être désactivée et seule notre zone doit être servie.

#### 1.2.2 Configuration du mode autoritaire

Fonctionnalités et instructions Bind correspondantes :
- **Interdiction de la récursion et du cache**
  - `recursion no;`
  - `allow-query-cache { none; };`
- **Requêtes acceptées depuis Internet**
  - `allow-query { any; };`
- **Serveur maître (zone publique)**
  - `zone "l1-7.ephec-ti.be." { type master; file "..."; };`
  - `allow-transfer { none; };` (pas de secondaire)

Pourquoi interdit-on la récursion ?
- Pour éviter qu'un serveur autoritaire soit utilisé comme **open resolver** (amplification DDoS, abus) et limiter la surface d'attaque.

Zone inverse nécessaire ?
- Pas obligatoire dans le cadre du TP : la zone inverse (PTR) dépend du bloc IP et est généralement gérée par le fournisseur/FAI.

##### Fichiers de configuration

Chemins sur le VPS :
- `named.conf` : `/home/woody/dns/config/named.conf`
- Fichier de zone : `/home/woody/dns/zones/l1-7.ephec-ti.be.zone`

Contenu `named.conf` :

```text
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
  listen-on port 53 { any; };
  listen-on-v6 { any; };
};

zone "l1-7.ephec-ti.be" {
  type master;
  file "/etc/bind/l1-7.ephec-ti.be.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
```

Contenu du fichier de zone :

```text
$TTL 3600
@       IN      SOA     ns.l1-7.ephec-ti.be. admin.l1-7.ephec-ti.be. (
                        2025030901      ; Serial (AAAAMMJJNN)
                        3600            ; Refresh
                        1800            ; Retry
                        604800          ; Expire
                        86400           ; Minimum TTL
                        )

        IN      NS      ns.l1-7.ephec-ti.be.

ns      IN      A       91.134.137.153
www     IN      A       91.134.137.153
mail    IN      A       91.134.137.153
ftp     IN      A       91.134.137.153
@       IN      A       91.134.137.153
```

Liens repository :
- TODO : lien vers la version courante de `named.conf`
- TODO : lien vers la version courante du fichier de zone

##### Bilan de validation

Commandes de validation utilisées :
- État du container et ports :
  - `docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"`
  - `ss -lntu | egrep '(:53|:953)\b'`
- Tests DNS :
  - `dig @127.0.0.1 l1-7.ephec-ti.be NS +noall +answer`
  - `dig @127.0.0.1 www.l1-7.ephec-ti.be A +noall +answer`
  - Preuve "pas récursif" : `dig @127.0.0.1 www.google.com +norecurse`

Résultats observés :
- `dns` (image `woody-dns:latest`) up, ports `53/tcp` et `53/udp` publiés.
- Réponse correcte sur la zone (`NS` + record `A` de `www`).
- `www.google.com` retourne `status: REFUSED` (récursion interdite).

Logs :
- TODO : préciser comment les logs sont configurés dans l'image `woody-dns:latest` (ex: `named -g`) et comment on les consulte (ex: `docker logs dns`).

#### 1.2.3 Construction d'une image pour votre serveur autoritaire

- Container : `dns`
- Image : `woody-dns:latest`

Dockerfile :
- Chemin sur VPS : `/home/woody/dns/Dockerfile`
- TODO : coller ici le Dockerfile (ou lien repo)

Validation :
- `docker ps` + tests `dig` (cf. 1.2.2).

### 1.3 Délégation de la zone

Resource Records pour la délégation (à transmettre à `ephec-ti.be`) :

```text
l1-7    IN    NS    ns.l1-7.ephec-ti.be.
ns.l1-7 IN    A     91.134.137.153
```

Vérification via le DNS parent OVH :
- Commandes :
  - `dig @ns110.ovh.net l1-7.ephec-ti.be NS +noall +answer`
  - `dig @ns110.ovh.net ns.l1-7.ephec-ti.be A +noall +answer`
- Résultat :
  - TODO : coller l'output de ces 2 commandes.

### 1.4 Validation du serveur autoritaire (Zonemaster)

- Domaine testé : `l1-7.ephec-ti.be`
- Screenshot : TODO
- Bilan / points d'amélioration : TODO

## 2. Sécurisation DNSSEC

### 2.1 Génération des clés et signature de la zone

Preuve DNSSEC observée (avec `dig +dnssec`) :
- Présence de `RRSIG` sur `DNSKEY` et sur les records de la zone (ex: `A` de `www`).

### 2.2 Validation de la clé publique via la zone parente (DS record)

Procédure DS (résumé) :
- Identifier le fichier KSK (fichier `K*.key`) généré par Bind.
- Générer le DS record : `dnssec-dsfromkey -2 <KSK_FILE>`

Record DS :
- TODO : coller l'output de `dnssec-dsfromkey -2 ...`

### 2.3 Tester la sécurisation d'une zone DNS

- TODO : Verisign DNSSEC Analyzer (résumé + screenshot)
- TODO : DNSViz (résumé + screenshot)
- TODO : `delv` (ou autre outil demandé) avec output

### 2.4 Configurer un résolveur pour valider le DNSSEC

Instruction Bind (résolveur) :
- `dnssec-validation yes|no|auto;`

