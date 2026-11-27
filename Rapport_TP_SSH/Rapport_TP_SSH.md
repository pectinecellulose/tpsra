# COMPTE RENDU DE TP — Mise en place du protocole SSH

**DGI-ESP / UCAD**
**L3 GLSI – Services Réseaux Avancés**
**Année universitaire 2026-2027**

- **Réalisé par :** Amadou Demba Sy et Ken Bougoul Diop
- **Enseignant :** Dr. Keba GUEYE
- **Cours :** Services réseaux avancés

---

## Introduction

Quand on administre une machine à distance, il faut que la connexion soit sécurisée. Des protocoles comme Telnet ou FTP envoient tout en clair sur le réseau, mots de passe compris, donc n'importe qui qui écoute le trafic peut les récupérer. SSH (Secure Shell) règle ce problème en chiffrant toute la communication entre le client et le serveur.

L'objectif de ce TP est de comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante. Nous avons installé et activé un serveur SSH, nous nous y sommes connectés depuis un autre poste, puis nous avons mis en place l'authentification par clés pour nous connecter sans mot de passe. La dernière partie du sujet porte sur les tunnels SSH.

## Environnement de travail

Nous avons travaillé avec deux machines placées dans le même réseau local 192.168.1.0/24 :

| Rôle | Système | Adresse IP | Utilisateur |
|---|---|---|---|
| Serveur SSH | Kali Linux (machine virtuelle) | 192.168.1.21 | titeuf |
| Client SSH | macOS | 192.168.1.232 | titeuf |

> **Remarque :** ces adresses sont celles du réseau Wi-Fi utilisé pour les parties 1 à 3. Pour la partie 4, nous sommes passés au partage de connexion d'un téléphone et l'adresse du serveur est devenue 172.20.10.2 (voir 4.1).

---

## 1. Installation du serveur SSH

Le paquet `openssh-server` était déjà présent sur notre Kali (version 1:10.6p1-1), donc `apt` n'a rien installé de nouveau. La commande `enable` permet au service de démarrer automatiquement à chaque démarrage de la machine, et `start` le lance tout de suite.

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
```

![Figure 1 : Mise à jour des paquets, installation d'openssh-server et activation du service](images/figure-01.png)

*Figure 1 : Mise à jour des paquets, installation d'openssh-server et activation du service*

Ensuite, nous avons vérifié que le paquet est bien installé avec `apt policy` :

```bash
apt policy openssh-server
```

![Figure 2 : Vérification de l'installation avec apt policy openssh-server](images/figure-02.png)

*Figure 2 : Vérification de l'installation avec apt policy openssh-server*

Puis nous avons démarré le service et contrôlé son état :

```bash
sudo systemctl start ssh
sudo systemctl status ssh
```

![Figure 3 : Statut du service SSH : active (running)](images/figure-03.png)

*Figure 3 : Statut du service SSH : active (running)*

Le service est « enabled » et « active (running) ». Les logs indiquent aussi que le serveur écoute sur le port 22, en IPv4 (0.0.0.0) et en IPv6.

Pour finir cette étape, nous avons vérifié que le port 22 est bien ouvert :

```bash
netstat -anp | grep -w 22
```

![Figure 4 : Le port 22 est en écoute (LISTEN) en IPv4 et IPv6](images/figure-04.png)

*Figure 4 : Le port 22 est en écoute (LISTEN) en IPv4 et IPv6*

Le port 22 est en état LISTEN, le serveur est donc prêt à recevoir des connexions.

## 2. Connexion SSH depuis le client

Pour se connecter, il faut d'abord connaître l'adresse IP du serveur. Nous l'avons obtenue avec la commande `ip a` :

![Figure 5 : Adresse IP du serveur : 192.168.1.21 (interface eth0)](images/figure-05.png)

*Figure 5 : Adresse IP du serveur : 192.168.1.21 (interface eth0)*

Depuis le client (le Mac), nous avons ensuite lancé la commande suivante :

```bash
ssh titeuf@192.168.1.21
```

À la première connexion, SSH affiche un message disant que l'authenticité de l'hôte ne peut pas être établie, avec l'empreinte (fingerprint) de la clé du serveur. C'est normal : le client ne connaît pas encore cette machine. Nous avons répondu `yes`, ce qui a enregistré le serveur dans le fichier `known_hosts`. Lors des connexions suivantes, SSH comparera l'empreinte avec celle enregistrée pour s'assurer qu'on parle bien au même serveur. Le mot de passe de l'utilisateur est ensuite demandé.

![Figure 6 : Première connexion SSH du client vers le serveur, avec mot de passe](images/figure-06.png)

*Figure 6 : Première connexion SSH du client vers le serveur, avec mot de passe*

La connexion a fonctionné : on arrive sur le prompt de Kali, donc sur le serveur.

## 3. Configuration des clés SSH

L'authentification par mot de passe marche, mais elle reste vulnérable (mot de passe faible, attaque par force brute). Avec les clés, on utilise une paire de clés : une clé privée qui reste secrète sur la machine qui se connecte, et une clé publique qu'on place sur la machine à laquelle on veut se connecter.

### 3.1 Génération de la paire de clés

Comme le demande le sujet, nous avons généré la paire de clés sur la machine serveur :

```bash
ssh-keygen -t rsa
```

Nous avons laissé l'emplacement par défaut et appuyé sur Entrée pour ne pas mettre de passphrase. La clé RSA fait 3072 bits.

![Figure 7 : Génération de la paire de clés RSA sur le serveur](images/figure-07.png)

*Figure 7 : Génération de la paire de clés RSA sur le serveur*

### 3.2 Vérification des fichiers

Nous avons vérifié la présence du dossier `.ssh` avec `ls -a`, puis regardé son contenu :

![Figure 8 : Contenu du dossier ~/.ssh sur le serveur](images/figure-08.png)

*Figure 8 : Contenu du dossier ~/.ssh sur le serveur*

On y trouve `id_rsa` (la clé privée) et `id_rsa.pub` (la clé publique). Il y avait aussi une paire `id_ed25519` que j'utilisais avant et qui existait déjà sur la machine, mais nous n'avons utilisé que la paire RSA pour ce TP.

### 3.3 Copie de la clé publique vers le client

À partir du serveur, nous avons envoyé la clé publique vers le répertoire personnel du client avec `scp` :

```bash
scp id_rsa.pub titeuf@192.168.1.232:/Users/titeuf
```

![Figure 9 : Envoi de id_rsa.pub du serveur vers le client avec scp](images/figure-09.png)

*Figure 9 : Envoi de id_rsa.pub du serveur vers le client avec scp*

Sur le Mac, un `ls` montre que le fichier est bien arrivé :

![Figure 10 : Le fichier id_rsa.pub est présent dans le dossier personnel du client](images/figure-10.png)

*Figure 10 : Le fichier id_rsa.pub est présent dans le dossier personnel du client*

### 3.4 Premier test de connectivité et problème rencontré

Sur le client, nous avons créé le dossier `.ssh`, réglé les permissions, puis ajouté la clé publique reçue dans le fichier `authorized_keys` :

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Ensuite nous avons testé la connexion depuis le Mac vers le serveur Kali. Contrairement à ce qu'on attendait, le mot de passe a été redemandé :

![Figure 11 : Test de connexion : le mot de passe est encore demandé](images/figure-11.png)

*Figure 11 : Test de connexion : le mot de passe est encore demandé*

Après réflexion, nous avons compris pourquoi. La clé publique que nous avions copiée venait du serveur et avait été ajoutée au `authorized_keys` du Mac. Or nous nous connections dans l'autre sens, du Mac vers Kali. Pour qu'une connexion se fasse sans mot de passe, il faut que la clé publique soit dans le `authorized_keys` de la machine à laquelle on se connecte, et que la clé privée correspondante soit sur la machine d'où l'on se connecte. Ici, Kali n'avait aucune clé du Mac, donc il a utilisé le mot de passe.

### 3.5 Correction et test final

Pour que la connexion Mac vers Kali soit sans mot de passe, nous avons généré une paire de clés sur le Mac, puis envoyé sa clé publique sur Kali avec `ssh-copy-id` :

```bash
ssh-keygen -t rsa -b 3072
ssh-copy-id -i ~/.ssh/id_rsa.pub titeuf@192.168.1.21
ssh titeuf@192.168.1.21
```

Le mot de passe n'a été demandé qu'une seule fois, pendant `ssh-copy-id`, pour installer la clé. Ensuite, la commande `ssh` nous a connectés directement au serveur, sans aucun mot de passe :

![Figure 12 : Génération de la clé sur le client, ssh-copy-id, puis connexion sans mot de passe](images/figure-12.png)

*Figure 12 : Génération de la clé sur le client, ssh-copy-id, puis connexion sans mot de passe*

Le test est donc concluant : l'authentification par clé fonctionne.

## 4. Tunnel SSH en ligne de commande

Un tunnel SSH permet de faire passer d'autres protocoles (HTTP, FTP, MySQL…) à l'intérieur d'une connexion SSH chiffrée. Ces protocoles ne sont pas chiffrés par défaut, mais en les faisant transiter par le tunnel, leurs données sont protégées. On utilise pour cela la redirection de port locale.

### 4.1 Changement de réseau et nouvelle adresse IP

Pour cette partie, nous n'étions plus sur le même réseau que pour les parties 1 à 3 : nous avons quitté le Wi-Fi et nous sommes passés au partage de connexion d'un téléphone. Comme l'adresse IP est attribuée par le réseau, celle du serveur a changé : l'adresse 192.168.1.21 du réseau Wi-Fi est devenue 172.20.10.2. Toutes les commandes de cette partie utilisent donc 172.20.10.2.

Nous l'avons d'ailleurs vu en pratique : quand nous avons relancé une commande avec l'ancienne adresse, elle est restée bloquée sans réponse et nous avons dû l'interrompre avec Ctrl+C, puisque cette adresse n'était plus valable sur le nouveau réseau.

### 4.2 Préparation du serveur web

Pour tester le tunnel, il faut un service à atteindre sur le serveur. Nous avons utilisé le serveur web Apache. Il était déjà installé sur notre Kali (version 2.4.69-1), nous n'avons donc eu qu'à démarrer le service :

```bash
sudo apt install apache2
sudo systemctl start apache2
```

![Figure 13 : Installation (déjà présente) et démarrage d'Apache2 sur le serveur](images/figure-13.png)

*Figure 13 : Installation (déjà présente) et démarrage d'Apache2 sur le serveur*

Avant de passer par le tunnel, nous avons vérifié qu'Apache fonctionne en ouvrant `http://127.0.0.1` dans le navigateur de Kali. La page par défaut d'Apache s'affiche, donc le serveur web répond bien sur son port 80 :

![Figure 14 : Page par défaut d'Apache affichée en local sur le serveur](images/figure-14.png)

*Figure 14 : Page par défaut d'Apache affichée en local sur le serveur*

### 4.3 Tunnel vers le serveur web (port 1024)

Nous avons d'abord essayé la commande directement sur Kali, en visant sa propre adresse (172.20.10.2). SSH a demandé de valider l'empreinte du serveur, puis le mot de passe, comme lors de la première connexion de la partie 2 :

```bash
ssh -L 1024:127.0.0.1:80 titeuf@172.20.10.2
```

![Figure 15 : Premier essai du tunnel lancé depuis Kali vers sa propre adresse](images/figure-15.png)

*Figure 15 : Premier essai du tunnel lancé depuis Kali vers sa propre adresse*

En relançant ensuite la commande, nous avons obtenu l'erreur « Address already in use » : le port 1024 était déjà occupé, sans doute par le tunnel lancé juste avant et toujours ouvert. La connexion SSH s'est quand même ouverte, mais la redirection n'a pas pu être créée (« Could not request local forwarding »). Un port local ne peut servir qu'à un seul tunnel à la fois : il faut fermer l'ancien tunnel ou choisir un autre port. On voit aussi sur cette capture l'essai avec l'ancienne adresse 192.168.1.21, interrompu avec Ctrl+C.

![Figure 16 : Erreur « Address already in use » : le port 1024 est déjà utilisé](images/figure-16.png)

*Figure 16 : Erreur « Address already in use » : le port 1024 est déjà utilisé*

Nous sommes ensuite passés au vrai test depuis le client, le Mac. Nous nous sommes d'abord trompés d'adresse en tapant 172.20.10.0 : c'est l'adresse du réseau et non celle d'une machine, et la connexion a été refusée (« Permission denied »). Avec l'adresse du serveur, 172.20.10.2, le tunnel s'est bien établi et nous sommes arrivés sur le prompt de Kali :

![Figure 17 : Création du tunnel depuis le Mac : erreur avec 172.20.10.0, puis succès avec 172.20.10.2](images/figure-17.png)

*Figure 17 : Création du tunnel depuis le Mac : erreur avec 172.20.10.0, puis succès avec 172.20.10.2*

Le tunnel étant ouvert, nous avons lancé un navigateur sur le Mac et ouvert `http://localhost:1024`. La page par défaut d'Apache s'affiche, alors que nous n'avons jamais tapé l'adresse du serveur dans le navigateur : cette page vient bien du port 80 de Kali, à travers le tunnel SSH.

![Figure 18 : Page d'Apache affichée sur le Mac via localhost:1024](images/figure-18.png)

*Figure 18 : Page d'Apache affichée sur le Mac via localhost:1024*

### 4.4 Tunnel vers la base de données (port 3307)

Nous avons refait le même test avec MariaDB, qui écoute sur le port 3306. Sur Kali, nous avons démarré le service puis ouvert le moniteur MariaDB pour vérifier qu'il fonctionne :

```bash
systemctl start mariadb
sudo mariadb
```

![Figure 19 : Démarrage de MariaDB et ouverture du moniteur sur le serveur](images/figure-19.png)

*Figure 19 : Démarrage de MariaDB et ouverture du moniteur sur le serveur*

Le principe est le même, avec un autre port local (3307) pour ne pas entrer en conflit avec le tunnel du serveur web :

```bash
ssh -L 3307:127.0.0.1:3306 titeuf@172.20.10.2
```

![Figure 20 : Tunnel 3307 vers le port 3306 de MariaDB](images/figure-20.png)

*Figure 20 : Tunnel 3307 vers le port 3306 de MariaDB*

Depuis le Mac, une première tentative de connexion avec le client `mysql` a échoué (ERROR 2003, connexion refusée sur 127.0.0.1:3307), ce qui est normal puisque le tunnel n'était pas encore ouvert. Après avoir lancé le tunnel avec la bonne adresse (172.20.10.2, après un essai avec l'ancienne adresse interrompu avec Ctrl+C), nous avons lancé le client `mysql` en passant par le tunnel :

```bash
mysql -h 127.0.0.1 -P 3307 -u testuser -p
```

![Figure 22 : Erreur avant le tunnel, ouverture du tunnel 3307 puis lancement du client mysql](images/figure-22.png)

*Figure 22 : Erreur avant le tunnel, ouverture du tunnel 3307 puis lancement du client mysql*

### 4.5 Bilan de la partie 4

Ces tests montrent qu'un tunnel SSH permet d'atteindre un service du serveur, ici le serveur web et la base de données, en faisant passer tout le trafic dans la connexion SSH chiffrée. Côté client, on ne contacte jamais directement le serveur web : on se connecte à un port local (1024 ou 3307), et c'est SSH qui s'occupe du reste.

Nous avons rencontré trois difficultés : le changement d'adresse IP du serveur après le passage au partage de connexion, un port local déjà utilisé par un ancien tunnel, et une mauvaise adresse (172.20.10.0) tapée au lieu de celle du serveur. Dans les trois cas, il suffisait de bien vérifier l'adresse de la machine et l'état des tunnels déjà ouverts.

## Conclusion

Ce TP nous a permis de voir concrètement comment fonctionne SSH. Nous avons installé et vérifié un serveur SSH, nous nous y sommes connectés avec un mot de passe, puis nous avons mis en place l'authentification par clés et testé des tunnels pour protéger l'accès à un serveur web et à une base de données.

Ce qui nous a le plus marqués, c'est l'erreur de la partie 3 : copier un fichier `.pub` ne suffit pas, il faut aussi se demander quelle machine reçoit la clé publique et laquelle garde la clé privée. La règle à retenir est la suivante : **la clé publique va sur la machine à laquelle on se connecte, et la clé privée reste sur la machine d'où l'on se connecte.**

Le changement de réseau en cours de TP nous a rappelé qu'une adresse IP peut changer et qu'il faut la revérifier avant de se connecter. Enfin, les tunnels SSH montrent que SSH ne sert pas seulement à ouvrir un terminal à distance : il peut aussi protéger d'autres services qui ne sont pas chiffrés.
