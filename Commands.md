# Commandes d'installation utilisées (VPS `vps-77e6c7f2`)

## Mise à jour de base du système

```bash
sudo apt update
sudo apt -y full-upgrade
sudo apt -y autoremove
```

## Outils réseau / diagnostic

```bash
# Outils réseau de base (si manquants dans un container ou sur le VPS)
sudo apt install -y iproute2    # fournit ip, ss, etc.
sudo apt install -y dnsutils    # fournit dig
sudo apt install -y nmap        # scan de ports (validation pare-feu)
```

## Sécurisation SSH / pare-feu / intrusion

```bash
# Pare-feu UFW (si non présent)
sudo apt install -y ufw

# Mise en place UFW
sudo ufw enable
sudo ufw status verbose

# Fail2ban pour protéger SSH
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

## Docker / Docker Compose (si non préinstallés sur le VPS)

> Sur ton VPS, Docker est déjà installé, mais voici les commandes génériques pour référence.

```bash
# Docker (méthode simplifiée Debian/Ubuntu)
sudo apt install -y docker.io
sudo systemctl enable --now docker

# Ajouter ton user (ex: azeno) au groupe docker
sudo usermod -aG docker azeno

# Docker Compose v2 (via paquet docker-compose-plugin)
sudo apt install -y docker-compose-plugin
```

## MariaDB / client SQL (TP5)

Sur le VPS, le serveur MariaDB tourne dans un **container**, mais on a utilisé un client SQL pour tester depuis le VPS (ou on aurait pu le faire) :

```bash
sudo apt update
sudo apt install -y mariadb-client
```

Exemples d’utilisation :

```bash
# Connexion à la DB depuis le VPS (ex: IP ou nom de service du conteneur)
mysql -h <host_db> -u root -p
```

## Outils divers utiles pendant les TP

```bash
# Éditeur (si besoin)
sudo apt install -y nano vim

# Outils d’archive / fichiers
sudo apt install -y unzip tar
```

