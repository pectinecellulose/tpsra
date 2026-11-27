![Logo École Supérieure Polytechnique](images/image-01.png)

# DEPARTEMENT GENIE INFORMATIQUE

## Rapport du TP1 sur Configuration et Utilisation de VNC et NoVNC

**Fait par :** Ken Bougoul Diop et Amadou Demba SY

**Classe :** L3GLSI C

---

## Partie 1 : Installation et Configuration du Serveur VNC

### 1- Mise à jour de la machine

On a fait la mise à jour avec « sudo apt update && sudo apt upgrade »

### 2- Installation du Serveur VNC

On a fait l'installation du server vnc avec la commande : « sudo apt install tigervnc-standalone-server -y »

![Sortie de dpkg -l | grep -i tigervnc](images/image-02.png)

On vérifie avec dpkg que les paquets tigervnc (serveur, outils et composants communs) sont bien installés.

### 3- Configuration de l'Environnement de Bureau

![Terminal : sudo apt install xfce4 xfce4-goodies -y](images/image-03.png)

XFCE est un bureau léger. VNC a besoin d'un bureau à afficher.

### 4- Initialisation du server VNC

![Terminal : vncserver :1](images/image-04.png)

:1 correspond au port **5901** (5900 + 1).

### 5- Arrêt du Serveur pour Configuration Avancée

![Terminal : vncserver -kill :1](images/image-05.png)

Arrête la session pour pouvoir modifier la configuration.

### 6- Personnalisation du Fichier de Configuration

![Terminal : nano, chmod +x et cat de ~/.vnc/xstartup](images/image-06.png)

xstartup est le script lancé au démarrage de la session VNC. Il lance XFCE et chmod +x le rend exécutable.

### 7- Relancement du serveur VNC

![Terminal : vncserver :1 puis ss -tlnp | grep 5901](images/image-07.png)

La commande « ss -tlnp | grep 5901 » montre que le port est bien ouvert.

## PARTIE 2 : Connexion depuis la machine cliente (ton PC Windows)

### 1- Installation du client VNC

J'ai fait l'installation de RealVNC Viwer dans le site « https://www.realvnc.com/fr/connect/download/viewer/windows/?utm_source=chatgpt.com »

### 2- Connexion au Serveur VNC

![RealVNC Connect Viewer : écran d'authentification vers 127.0.0.1::5901](images/image-08.png)

Dans RealVNC Viewer, on saisit l'adresse 127.0.0.1:5901 puis le mot de passe VNC ; un avertissement indique que la connexion n'est pas chiffrée.

### 3. Test de la connexion

![Bureau XFCE affiché dans RealVNC Viewer, avec un terminal ouvert](images/image-09.png)

La connexion fonctionne : le bureau XFCE de la machine distante s'affiche dans RealVNC Viewer, avec un terminal ouvert.

## PARTIE 3 : Sécurisation avec un tunnel SSH

### 1. Configuration du tunnel SSH

![Terminal Windows : ssh -p 2222 -L 5902:localhost:5901 amzosy@127.0.0.1](images/image-10.png)

On crée le tunnel SSH depuis Windows : le port local 5902 est redirigé vers le port 5901 du serveur (le premier mot de passe était erroné, le second a été accepté).

### 2. Connexion VNC via le tunnel

![RealVNC Viewer : vérification de la connexion vers localhost::5902](images/image-11.png)

On se connecte avec RealVNC Viewer sur localhost:5902, c'est-à-dire à l'entrée du tunnel. L'avertissement reste affiché car RealVNC ne voit que le lien local ; c'est le tunnel SSH qui chiffre le trafic.

![Bureau XFCE affiché via le tunnel SSH (localhost:5902)](images/image-12.png)

La session s'ouvre correctement : le bureau XFCE est accessible à travers le tunnel SSH.

### 3. Vérification du chiffrement

![Terminal : sudo tail -n 20 /var/log/auth.log](images/image-13.png)

Dans /var/log/auth.log, on retrouve la connexion SSH (mot de passe accepté puis session ouverte pour amzosy), ce qui confirme que la connexion passe bien par le tunnel.

---

## TP : Mise en Place d'un Accès noVNC pour le Contrôle à Distance via un Navigateur Web

## Étape 1 : Installation du Serveur VNC et de noVNC

### 1- Mise à jour du système

C'est déjà fait avec sudo apt update && sudo apt upgrade -y

### 2- Installation du Serveur VNC

Tigervnc est déjà installé lors du tp sur le vnc

### 3- Installation de noVNC

![Terminal : git clone du dépôt noVNC dans /opt, puis ls](images/image-14.png)

On clone le dépôt noVNC depuis GitHub dans /opt, puis on liste son contenu.

### 4- Installation de Websockify

Pour l'installation de websockify ; pip3 install websockify a échoué avec l'erreur externally-managed-environment du coup j'ai dû installer le paquet avec apt.

![Terminal : sudo apt install websockify -y](images/image-15.png)

On installe websockify avec apt ; les dépendances Python nécessaires sont installées en même temps.

## Étape 2 : Configuration du Serveur VNC

### 1. Lancement d'une session VNC

![Terminal : vncserver :1 depuis /opt/noVNC](images/image-16.png)

On lance une session VNC sur l'affichage :1 (port 5901).

### 2- Configuration du fichier xstartup

on avait déjà configuré le fichier

![Terminal : cat ~/.vnc/xstartup](images/image-17.png)

Le fichier xstartup contient déjà la configuration qui lance XFCE, il n'y a donc rien à modifier.

### 3- Redémarrage de la session VNC

![Terminal : vncserver -kill :1 puis vncserver :1](images/image-18.png)

On arrête puis on relance la session VNC pour que la configuration soit bien prise en compte.

## Étape 3 : Lancer noVNC et Configurer le Service Web

### 1. Lancement de Websockify pour le Tunneling

![Terminal : ./utils/novnc_proxy --vnc localhost:5901](images/image-19.png)

On lance le proxy noVNC : il écoute sur le port 6080 et redirige vers le serveur VNC local (port 5901). L'avertissement sur self.pem signifie simplement qu'il n'y a pas de SSL/TLS.

### 2- Accès à noVNC via le Navigateur

![Page d'accueil de noVNC sur 127.0.0.1:6080/vnc.html](images/image-20.png)

On ouvre http://127.0.0.1:6080/vnc.html dans le navigateur : la page d'accueil de noVNC s'affiche avec le bouton « Connecter ».

## Étape 5 : Sécuriser la Connexion avec un Tunnel SSH

### 1- Lancement sur la machine cliente

![Terminal Windows : ssh -p 2222 -L 6081:localhost:6080 amzosy@127.0.0.1](images/image-21.png)

Sur la machine cliente, on crée un tunnel SSH qui redirige le port local 6081 vers le port 6080 du serveur.

### 2- Acces à noVNC

![Page noVNC sur localhost:6081/vnc.html](images/image-22.png)

On accède à noVNC à travers le tunnel avec l'adresse http://localhost:6081/vnc.html.

## Étape 6 : Tests et vérification

### 1- Connexion VNC

![Bureau XFCE dans le navigateur avec un terminal ouvert (commande ls)](images/image-23.png)

Après un clic sur « Connecter », le bureau XFCE s'affiche dans le navigateur et on peut utiliser le terminal à distance (commande ls exécutée).

### 2- Stabilité du Service

![Terminal : sudo systemctl status vncserver novnc](images/image-24.png)

La commande systemctl status confirme que le service vncserver est actif (running).

On a redémarré la machine pour vérifier que les services VNC et noVNC démarrent automatiquement et on peut constater que ça marche bien

### 3- Questions de réflexion

- L'utilité de Websockify dans l'architecture de noVNC :

  le navigateur ne parle que HTTP/WebSocket, alors que VNC utilise du TCP brut (protocole RFB). Websockify fait le pont entre les deux en traduisant les WebSockets en TCP.

- Les différences entre noVNC et les autres clients VNC standards :

  noVNC est un client web (HTML5/JavaScript) qui s'exécute dans le navigateur, sans installation. Les clients standards (RealVNC, TigerVNC) sont des logiciels à installer et se connectent directement en TCP.

- Les avantages et les inconvénients de l'utilsation de noVNC par rapport à une application VNC native :

  Pour les avantages , on peut dire aucune installation côté client, multiplateforme, accessible depuis tout appareil avec un navigateur et pour les inconvénients on peut citer performances un peu plus faibles, moins de fonctionnalités (transfert de fichiers, USB...), besoin de Websockify en plus, trafic non chiffré sans HTTPS ou tunnel SSH.
