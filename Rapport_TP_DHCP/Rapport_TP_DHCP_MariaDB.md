![Logo École Supérieure Polytechnique](images/image-01.png)

# DEPARTEMENT GENIE INFORMATIQUE

## Rapport TP Réseau : Configuration d'un serveur DHCP et d'une base de données MariaDB sous VirtualBox

**Fait par :** Amadou Demba SY et Ken Bougoul Diop

**Classe :** L3GLSI C

---

## Introduction

Ce TP a pour objectif de mettre en place, sous VirtualBox, un petit réseau interne dans lequel un serveur DHCP attribue automatiquement des adresses IP à deux clients, puis de conserver la trace de chaque attribution (adresse MAC, adresse IP, durée du bail, date de début) dans une base de données MariaDB.

Le rapport suit trois étapes : la création des machines virtuelles, la configuration du serveur DHCP, puis l'enregistrement des baux dans la base de données.

## Étape 1 : Création de trois machines virtuelles (réseau interne)

J'ai créé trois machines virtuelles : un serveur (Linux Mint)et deux clients (Alpine Linux). Elles sont reliées par un réseau interne VirtualBox nommé tp_reseau, et chacune possède une adresse MAC différente.

Les captures ci-dessous montrent les paramètres réseau des trois machines (`am-mint` pour le serveur, `alpine-vm` et `alpine-vm2` pour les clients). Sur chacune, l'adaptateur 1 est attaché au **Réseau interne** nommé `tp_reseau`. Un réseau interne VirtualBox isole les machines du reste du réseau : elles ne communiquent qu'entre elles, ce qui évite qu'un serveur DHCP de test n'interfère avec un autre serveur DHCP.

![Paramètres réseau de la machine am-mint (serveur) : réseau interne tp_reseau](images/image-02.png)

![Paramètres réseau de la machine alpine-vm (client) : réseau interne tp_reseau](images/image-03.png)

![Paramètres réseau de la machine alpine-vm2 (client) : réseau interne tp_reseau](images/image-04.png)

## Étape 2 : Configuration du serveur DHCP

J'ai donné l'adresse statique 192.168.10.1/24 au serveur, puis installé isc-dhcp-server. Il distribue les adresses de 192.168.10.50 à 192.168.10.100, avec le masque, la passerelle et le DNS, pour un bail de 600 secondes. Les deux clients ont obtenu leur configuration automatiquement.

### Adresse statique du serveur

Le serveur doit avoir une adresse fixe pour pouvoir distribuer celles des autres machines. Elle est définie avec `nmcli` sur l'interface `enp0s3` (connexion nommée `interne`), puis la connexion est activée. La commande `ip a show enp0s3` confirme que l'interface porte bien l'adresse 192.168.10.1/24.

![Terminal du serveur : nmcli con add, nmcli con up interne, ip a show enp0s3](images/image-05.png)

### Interface d'écoute du service

Dans le fichier `/etc/default/isc-dhcp-server`, la variable `INTERFACESv4` est réglée sur `enp0s3` : le serveur DHCP n'écoute ainsi que sur l'interface reliée au réseau interne.

![Terminal : cat /etc/default/isc-dhcp-server, INTERFACESv4="enp0s3"](images/image-06.png)

### Fichier de configuration

Voici ce que montre le cat /etc/dhcp/dhcpd.conf :

![Contenu de /etc/dhcp/dhcpd.conf](images/image-07.png)

Ce fichier déclare le serveur comme faisant autorité sur le réseau (`authoritative`), avec un bail par défaut de 600 secondes (`default-lease-time`) et un bail maximal de 7200 secondes (`max-lease-time`). Le sous-réseau 192.168.10.0/24 distribue les adresses de 192.168.10.50 à 192.168.10.100 (`range`), avec 192.168.10.1 comme passerelle (`option routers`) et 8.8.8.8 comme serveur DNS (`option domain-name-servers`).

### État du service

La commande `systemctl status isc-dhcp-server` montre que le service est « enabled » et « active (running) », et les journaux indiquent qu'il écoute sur l'interface `enp0s3`.

![Terminal : sudo systemctl status isc-dhcp-server, service actif](images/image-08.png)

### Obtention d'une adresse par le premier client

Sur le client `alpine-vm`, l'interface `eth0` est activée avec `ip link set eth0 up`, puis le client DHCP `udhcpc` est lancé. Il diffuse une requête (discover), choisit l'offre du serveur 192.168.10.1 et obtient l'adresse **192.168.10.50** avec un bail de 600 secondes. La commande `ip a` confirme que `eth0` porte bien 192.168.10.50/24.

![alpine-vm : udhcpc -i eth0, bail de 192.168.10.50 obtenu depuis 192.168.10.1](images/image-09.png)

### Obtention d'une adresse par le deuxième client

Sur le client `alpine-vm2`, la même démarche donne l'adresse **192.168.10.51**, toujours avec un bail de 600 secondes.

![alpine-vm2 : udhcpc -i eth0, bail de 192.168.10.51 obtenu depuis 192.168.10.1](images/image-10.png)

### Journaux du serveur

![Terminal : sudo grep -i dhcp /var/log/syslog | tail -20](images/image-11.png)

## Étape 3 : Configuration de la base de données (IP, MAC, bail)

J'ai installé MariaDB et créé la base dhcp avec la table leases (adresse MAC, adresse IP, durée du bail, date de début). Un script, appelé par le serveur DHCP à chaque attribution (on commit), enregistre ces informations dans la table. La requête SELECT confirme que les deux clients sont enregistrés.

### Vérification côté client

Avant d'enregistrer les baux, le client `alpine-vm2` est de nouveau testé. Une première commande tapée avec une faute (`udhcp` au lieu de `udhcpc`) renvoie « not found » ; avec la bonne commande, `udhcpc -i eth0`, le client obtient 192.168.10.51 depuis 192.168.10.1.

![alpine-vm2 : erreur « udhcp: not found », puis udhcpc -i eth0 réussi](images/image-12.png)

### Structure de la table `leases`

La commande `DESCRIBE leases;` montre la table de la base `dhcp`, composée de quatre champs :

| Champ | Type | Remarque |
|---|---|---|
| `mac_address` | varchar(17) | Clé primaire |
| `ip_address` | varchar(15) | |
| `lease_seconds` | int(11) | Durée du bail en secondes |
| `lease_start` | datetime | Date et heure de début du bail |

![MariaDB : DESCRIBE leases; (4 lignes)](images/image-13.png)

### Script d'enregistrement

Le script `/usr/local/bin/dhcp_log.sh` reçoit trois arguments du serveur DHCP (adresse IP, adresse MAC, durée du bail) et les insère dans la table avec une requête `REPLACE INTO leases VALUES ('$2','$1',$3,NOW());`. Comme l'adresse MAC est la clé primaire, `REPLACE` met à jour la ligne existante quand un client renouvelle son bail, au lieu de créer un doublon. Le `ls -l` qui suit liste le contenu du répertoire personnel.

![Terminal : cat /usr/local/bin/dhcp_log.sh puis ls -l](images/image-14.png)

### Nouvelle configuration du serveur DHCP

Voici la nouvelle version de la commande cat /etc/dhcp/dhcpd.conf :

![Nouveau contenu de /etc/dhcp/dhcpd.conf avec le bloc on commit](images/image-15.png)

Aux paramètres précédents s'ajoute un bloc `on commit`, exécuté à chaque attribution de bail. Il calcule l'adresse IP attribuée (`clip`), l'adresse MAC du client (`clmac`) et la durée du bail (`clbail`), puis appelle le script `/usr/local/bin/dhcp_log.sh` avec ces trois valeurs.

### Nouveau test côté client

Le client `alpine-vm` relance `udhcpc -i eth0` pour déclencher une nouvelle attribution : il récupère 192.168.10.50 depuis 192.168.10.1, avec un bail de 600 secondes. Cette attribution passe par le bloc `on commit` et est donc enregistrée dans la base.

![alpine-vm : nouvelle obtention de 192.168.10.50 avec udhcpc](images/image-16.png)

![alpine-vm2 : erreur « udhcp: not found », puis udhcpc -i eth0 réussi](images/image-17.png)

## Conclusion

Ce TP a permis de configurer un réseau interne VirtualBox composé d'un serveur et de deux clients, de mettre en service un serveur DHCP (`isc-dhcp-server`) qui distribue les adresses 192.168.10.50 à 192.168.10.100, puis de relier ce serveur à une base MariaDB. À chaque attribution, un script enregistre l'adresse MAC, l'adresse IP, la durée et la date de début du bail dans la table `leases`.
