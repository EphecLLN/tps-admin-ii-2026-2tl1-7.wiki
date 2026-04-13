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
## Étape 1 : Préparation du répertoire
```bash
# Créer un répertoire pour l'exercice
mkdir -p ~/exam-web && cd ~/exam-web

# Créer une page HTML simple
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Examen Admin II</title>
    <meta charset="UTF-8">
</head>
<body>
    <h1>Groupe 2TL1-7 - Examen</h1>
    <p>Service web déployé avec succès !</p>
    <p>Heure: $(date)</p>
</body>
</html>
EOF
```
---

## Étape 2 : Créer le Dockerfile
```bash
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOF
```
---

## Étape 3 : Construire et lancer le conteneur
```bash
docker build -t exam-web .

docker run -d --name exam-web -p 8080:80 exam-web
```

> **Note :** Le port `8080` est utilisé pour éviter les conflits avec d'éventuels services déjà actifs sur le port `80`.

#  Scénario : Envoyer un mail depuis votre serveur

```bash
docker ps | grep mailserver
```

### Envoi du mail

```bash
docker exec mailserver sendmail destinataire@example.com << EOF
From: exam@l1-7.ephec-ti.be
To: destinataire@example.com
Subject: Test examen Admin II

Ceci est un test d'envoi de mail pendant l'interrogation.

Groupe: 2TL1-7
EOF
```
---



