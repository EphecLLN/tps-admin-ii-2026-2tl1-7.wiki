# TP3 — Sécurisation des VPS

- **Noms des auteurs** : MEURIE Gaulthier  
- **Date de réalisation** : 17.03.2026

## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées.  
**Attention** : ne pas mettre d'informations sensibles (mots de passe, clés privées, etc.) si le wiki est public.

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation.

- [x] **Mettre à jour le système d'exploitation**
  - **Commandes utilisées**
    - `sudo apt update`
    - `sudo apt -y full-upgrade`
    - `sudo apt -y autoremove`
  - **Validation**
    - `cat /etc/debian_version`
    - `apt list --upgradable`

- [x] **Modifier le port d'écoute SSH par défaut**
  - **Commandes utilisées**
    - (édition config sshd) `sudoedit /etc/ssh/sshd_config` (ou fichier dans `/etc/ssh/sshd_config.d/`)
    - `sudo systemctl restart ssh`
  - **Validation**
    - `sudo sshd -T | egrep -i 'port|permitrootlogin|passwordauthentication|pubkeyauthentication'`
  - **Output observé**
    - `port 54321`
    - `port 56420`

- [x] **Créer un utilisateur avec des droits restreints**
  - **Utilisateur** : `azeno`
  - **Commandes utilisées (exemple)**
    - `sudo adduser azeno`
    - `sudo usermod -aG sudo azeno`
    - (optionnel si usage docker) `sudo usermod -aG docker azeno`
  - **Validation**
    - `id azeno`
    - `groups azeno`

- [x] **Désactiver l'accès SSH de l'utilisateur `root`**
  - **Commandes utilisées**
    - (dans la config sshd) `PermitRootLogin no`
    - `sudo systemctl restart ssh`
  - **Validation**
    - `sudo sshd -T | egrep -i 'permitrootlogin'`
  - **Output observé**
    - `permitrootlogin no`

- [x] **Configurer le pare-feu**
  - **Outil** : `ufw`
  - **Commandes utilisées (exemples)**
    - `sudo ufw enable`
    - `sudo ufw status verbose`
  - **Validation**
    - `sudo ufw status verbose`
  - **Output observé**
    - `Status: active`
    - `Default: deny (incoming), allow (outgoing), deny (routed)`
    - **Règles (IPv4/IPv6)**
      - `56420/tcp ALLOW IN Anywhere`
      - `53 ALLOW IN Anywhere`
      - `8080/tcp ALLOW IN Anywhere`
      - `54321/tcp ALLOW IN Anywhere`
      - `22/tcp ALLOW IN Anywhere`
      - (mêmes règles en `(v6)`)

- [x] **Installer Fail2ban et le configurer (SSH)**
  - **Commandes utilisées (exemples)**
    - `sudo apt install fail2ban`
    - `sudo systemctl enable --now fail2ban`
    - (configuration jail sshd via `/etc/fail2ban/jail.local` ou `/etc/fail2ban/jail.d/*.conf`)
  - **Validation**
    - `sudo fail2ban-client status sshd`
  - **Output observé (sshd)**
    - `Total failed: 17`
    - `Total banned: 3`
    - `Currently banned: 0`

## 2. Mise en place de l'authentification SSH par clé

Étape mise en place : oui (authentification par clé active).

**Commandes utilisées (exemples)** :
- (côté client) `ssh-keygen -t ed25519`
- (côté serveur) `mkdir -p ~/.ssh && chmod 700 ~/.ssh`
- (côté serveur) ajout de la clé dans `~/.ssh/authorized_keys` puis `chmod 600 ~/.ssh/authorized_keys`

**Validation** :
- `sudo sshd -T | egrep -i 'pubkeyauthentication|passwordauthentication'`
- Output observé :
  - `pubkeyauthentication yes`
  - `passwordauthentication yes`

## 3. Prise en main du VPS

Un site web a été déployé sur le VPS : `vps-77e6c7f2` (utilisateur `azeno`).

Validation (réseau/pare-feu côté VPS) :
- `sudo ufw status verbose`
- Output observé : `8080/tcp ALLOW IN Anywhere`

