# TP7 : Sécurisation du service mail

**Auteurs :** Azeno (et les membres du groupe)  
**Date de réalisation :** 23 mars 2026

---

## Introduction

Ce TP a pour objectif de mettre en place et sécuriser un service mail complet sur un VPS. Nous avons utilisé l'image Docker `docker-mailserver` pour déployer un serveur mail fonctionnel avec support TLS, SPF, DKIM, DMARC et SpamAssassin. La sécurisation des communications et l'authentification du domaine ont été traitées afin d'obtenir un bon score de réputation pour l'envoi de mails.

---

## Environnement de travail et organisation

Le service mail a été déployé sur le même VPS que les services précédents (DNS et web), à l'adresse IP `91.134.137.153`.  
Le nom de domaine utilisé est `l1-7.ephec-ti.be`, avec le serveur mail accessible via `mail.l1-7.ephec-ti.be`.

**Principaux composants :**

- **DNS :** Bind9 en container (gestion de la zone)
- **Serveur mail :** docker-mailserver (Postfix + Dovecot + OpenDKIM + SpamAssassin)
- **Certificats :** Let's Encrypt pour `mail.l1-7.ephec-ti.be`

---

## 1. Mise en place du service mail

### Configuration du serveur mail

Les fichiers de configuration ont été récupérés depuis le dépôt officiel :

```bash
cd ~/mailserver
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```

Le fichier `compose.yaml` a été adapté avec le bon hostname (`mail.l1-7.ephec-ti.be`) et les volumes pour les certificats Let's Encrypt.

Le fichier `mailserver.env` a été simplifié avec les variables essentielles :

```
SSL_TYPE=letsencrypt
SSL_DOMAIN=mail.l1-7.ephec-ti.be
ENABLE_SPAMASSASSIN=1
ENABLE_OPENDKIM=1
POSTMASTER_ADDRESS=postmaster@l1-7.ephec-ti.be
```

### Création des utilisateurs

```bash
docker exec mailserver setup email add azeno@l1-7.ephec-ti.be azeno123
docker exec mailserver setup email add test@l1-7.ephec-ti.be test123
docker exec mailserver setup alias add postmaster@l1-7.ephec-ti.be azeno@l1-7.ephec-ti.be
```

### Validation du service mail

**Procédure de validation :**

```bash
# Vérifier que le container tourne
docker ps | grep mailserver

# Vérifier les ports ouverts
sudo netstat -tulpn | grep -E "25|143|587|993"

# Envoyer un mail localement
docker exec mailserver sendmail azeno@l1-7.ephec-ti.be < testmail.txt

# Vérifier les logs de livraison
docker exec mailserver cat /var/log/mail/mail.log | tail -10
```

**Première évaluation avec MXToolbox :**

- MX Lookup : ✅ `mail.l1-7.ephec-ti.be` (prio 10)
- SMTP Test : ✅ Connexion établie

### Réponses aux questions

> **Comment sont gérés les utilisateurs ?**
>
> Les utilisateurs sont gérés via un fichier texte (`postfix-accounts.cf`) contenant les adresses et les mots de passe hachés. Aucune base de données externe n'est utilisée.

> **Quel est le format de mailbox utilisé ?**
>
> Le format utilisé est **Maildir**, avec les messages stockés dans `/var/mail/domains/`.

---

## 2. Sécurisation du service mail

### 2.1. Analyse du chiffrement TLS

#### Ports ouverts pour le chiffrement

| Service | Port | Type TLS |
|---------|------|----------|
| IMAPS | 993 | TLS implicite (direct) |
| SMTP avec STARTTLS | 587 | TLS explicite (STARTTLS) |

#### Analyse Wireshark

- **Envoi (SMTP) :** Le client utilise le port 587 avec la commande `STARTTLS`. La négociation TLS se fait après l'établissement de la connexion.
- **Réception (IMAP) :** Le client utilise le port 993 avec TLS implicite. La connexion est chiffrée dès l'établissement.

#### Bonus

Aucun bonus mis en place pour cette section.

---

### 2.2. Authentification du domaine

#### 2.2.1. Alignement MX-PTR-A

Le record MX pointe vers `mail.l1-7.ephec-ti.be`, dont le record A donne l'IP `91.134.137.153`.  
Le PTR (reverse DNS) n'a pas pu être modifié (nécessite une intervention du fournisseur OVH). Cette étape est donc en attente.

**Résultat MXToolbox :** L'alignement MX/A est correct. Le PTR n'est pas encore aligné.

#### 2.2.2. SPF

Enregistrement SPF ajouté dans la zone DNS :

```
l1-7.ephec-ti.be. IN TXT "v=spf1 mx -all"
```

**Validation :**

```bash
dig txt l1-7.ephec-ti.be @localhost
```

**Résultat :** `"v=spf1 mx -all"`

**Envoi vers une adresse externe :**  
Le mail a été accepté par le serveur destinataire (test effectué avec une adresse Gmail). Le SPF passe car l'IP d'envoi correspond au MX.

#### 2.2.3. DKIM

**Mise en place :**

Génération des clés :

```bash
docker exec mailserver setup config dkim
```

Ajout du record DNS dans la zone :

```
mail._domainkey IN TXT "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwLCzDAZFwzXfhU1p+c9RAD7k5bhOPw60+ZG+jP7QbM0kENvMHPK3cxoX5mkODQJmEtJIy7UFWUoNljaItgXdvEvX0vVASY2+H/nmtdwYjKnQNqH5Iz11MdbjkQp1jll9kGX4lPYJUPqq6EqR5UJStzeUFr3WnUqc8Wn5y9W0yLX1UNM7dlLMw1f7EKpKcRM8afn8zerB2KfAt6SA1z4D0X01Bw0bRqJLdgMZI6LKaQ72vSJJhuj2LW40IhbpLS6ScDnJDMiUOX69l7tL1WnJ0GuGYDkYqyoElixHZNwbLubOBM/ISMt27giJmuh/CJDSTxfSH+gODoLYBj8gprUXlQIDAQAB"
```

Configuration de OpenDKIM (KeyTable, SigningTable, TrustedHosts).

**Validation :**

En-tête d'un mail reçu :

```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=l1-7.ephec-ti.be;
    s=mail; t=...
```

Logs du serveur :

```
opendkim[671]: DKIM-Signature field added (s=mail, d=l1-7.ephec-ti.be)
```

**DKIM Validator :** L'outil en ligne a confirmé la signature DKIM avec un statut `PASS`.

#### 2.2.4. DMARC

Enregistrement DMARC ajouté :

```
_dmarc.l1-7.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:postmaster@l1-7.ephec-ti.be"
```

**Résultat MXToolbox :** Le record DMARC est bien trouvé et syntaxiquement valide.

**Score SpamAssassin :** `-2.5` (négatif = pas spam).

Tests passés :

- `DKIM_SIGNED` : signature présente
- `DKIM_VALID` : signature valide
- `SPF_PASS` : SPF valide
- `DMARC_PASS` : DMARC valide

**Optimisation possible :**

- Configurer un PTR aligné
- Augmenter la politique DMARC à `p=reject`
- Ajouter un serveur mail secondaire

---

### 2.3. Filtrage du spam

**Activation de SpamAssassin :**  
Dans `mailserver.env`, la variable `ENABLE_SPAMASSASSIN=1` a été positionnée.

**Validation :**

- **Email valide :** reçu dans la boîte de réception, en-tête contenant `X-Spam-Status: No`
- **Email suspect :** mail de test avec contenu "spammé" (exemple GTUBE) — le score a dépassé le seuil, le mail a été marqué comme spam et déplacé dans le dossier **Junk**
