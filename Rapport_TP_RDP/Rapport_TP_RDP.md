![Logo École Supérieure Polytechnique](images/image-01.png)

# DEPARTEMENT GENIE INFORMATIQUE

## Rapport du TP sur Configuration et Utilisation de Remote Desktop Protocol (RDP)

**Fait par :** Ken Bougoul Diop et Amadou Demba SY

**Classe :** L3GLSI C

---

## Introduction

Le Remote Desktop Protocol (RDP) est un protocole de Microsoft qui permet d'accéder à distance au bureau d'un ordinateur, via le port TCP 3389. Ce TP a pour objectif de configurer un serveur RDP sur une machine Windows, puis de s'y connecter depuis un client Windows et un client Linux (Remmina). Nous avons également activé le serveur RDP intégré de VirtualBox pour accéder à une machine virtuelle à distance.

## Partie 1 : Activer le Bureau à Distance sur le Serveur Windows

### 1- Verification de la version du système

![Informations sur Windows : Windows 11 Professionnel, version 26H2](images/image-02.png)

### 2- Activation du bureau à distance

![Paramètres Système > Bureau à distance : option activée](images/image-03.png)

![Sortie de ipconfig : carte Wi-Fi 3, adresse IPv4 10.106.58.247](images/image-04.png)

L'adresse ip de cette machine est le : 10.106.58.247

### 3- Configuration de l'Accès des Utilisateurs

On utilise déjà un compte admin du coup on a pas besoin d'ajouter un autre compte utilisateur .

### 4- Vérification les paramètres du pare-feu

![Applications autorisées dans le Pare-feu Windows Defender : Bureau à distance](images/image-05.png)

Nous avons vérifié que les règles de pare-feu autorisent le trafic RDP entrant (port TCP/UDP 3389), afin que le client puisse atteindre le serveur.

## Partie 2 : Connexion au Serveur RDP depuis un Client Windows

### 1- Ouverture de l'Outil de Connexion Bureau à Distance

Nous avons lancé le client RDP intégré à Windows avec la commande mstsc.

![Fenêtre Connexion Bureau à distance](images/image-06.png)

### 2- Saisie de informations de connexion

![Connexion Bureau à distance : ordinateur 10.106.58.247, utilisateur hp](images/image-07.png)

![Avertissement de certificat de l'ordinateur distant AMO-SY](images/image-08.png)

Nous avons renseigné l'adresse du serveur puis nos identifiants. L'avertissement de certificat apparaît car le certificat du serveur est auto-signé.

### 3- Les options de connexion

Ici on a laissé les options de connexion par défaut.

![Onglet Affichage des options de connexion](images/image-09.png)

### 4- Prise de contrôle à distance

![Bureau du serveur affiché sur le client](images/image-10.png)

Une fois connecté, nous contrôlons le serveur comme si nous étions devant. Nous avons testé l'ouverture d'applications et la création de fichiers.

## Partie 3 : Connexion depuis un client Linux

### 1- Installation d'un client RDP (Remmina)

Nous avons installé Remmina et son plugin RDP, qui permettent à Linux de se connecter à un serveur Windows via RDP.

![Terminal Kali : sudo apt install remmina remmina-plugin-rdp](images/image-11.png)

### 2. Lancement de Remmina et configurer la connexion

Nous avons créé une connexion RDP dans Remmina vers l'IP du serveur Windows avec un compte autorisé.

![Profil de connexion à distance Remmina : serveur 10.106.58.247, utilisateur hp](images/image-12.png)

![Remmina : détails du certificat, accepter le certificat ?](images/image-13.png)

### 3- Test de la connexion

La connexion est établie depuis Linux. Nous avons aussi ajusté les options d'affichage de Remmina.

![Session Remmina affichée depuis la machine virtuelle Kali](images/image-14.png)

## Partie 4 : RDP sous VirtualBox

Dans les paramètres de la machine virtuelle, onglet Affichage > Bureau à distance, nous avons coché « Activer le serveur » et défini le port d'écoute (3389 par défaut). La machine virtuelle devient ainsi accessible à distance via le protocole RDP.

![Paramètres VirtualBox : Affichage > Bureau à distance, serveur activé, port 3389](images/image-15.png)

Pour se connecter à la machine virtuelle, il suffit de connaître l'adresse IP de la machine physique qui l'héberge, car c'est elle qui reçoit la connexion RDP. La commande ipconfig getifaddr en0 nous donne l'adresse 10.106.47.45.

![Terminal : ipconfig getifaddr en0 renvoie 10.106.47.45](images/image-16.png)

![Connexion Bureau à distance vers 10.106.47.45:3389](images/image-17.png)

![Avertissement de certificat : ordinateur distant 10.106.47.45, nom Kali Boie](images/image-18.png)

Depuis le client Windows, nous avons lancé l'outil Connexion Bureau à distance et saisi l'adresse IP de l'hôte (suivie du port si besoin). Un avertissement de certificat s'affiche car le certificat du serveur est auto-signé et non délivré par une autorité reconnue. Nous l'avons accepté pour poursuivre la connexion.

![Bureau Kali Linux affiché dans la fenêtre du client RDP](images/image-19.png)

La connexion est établie : le bureau de la machine virtuelle Kali Linux s'affiche dans la fenêtre du client RDP. Cela confirme que le serveur RDP de VirtualBox fonctionne et que la machine virtuelle est contrôlable à distance.

## Conclusion

Ce TP nous a permis de mettre en place et de tester un accès distant avec RDP, depuis les étapes d'activation du service et de configuration du pare-feu jusqu'aux connexions réussies depuis Windows, Linux et VirtualBox. Nous avons constaté que RDP est pratique, mais qu'il doit être sécurisé : mots de passe robustes, accès limité aux utilisateurs autorisés, et usage d'un VPN plutôt que d'exposer le port 3389 sur Internet.
