<div align="center">

# 🌐 TP Services Réseaux Avancés

**Comptes rendus de travaux pratiques : SSH · RDP · VNC/noVNC · DHCP · TP de synthèse (DNS, SSH, RDP, noVNC, SMB)**

![École](https://img.shields.io/badge/ESP-UCAD%20Dakar-0b5ea8?style=for-the-badge)
![Classe](https://img.shields.io/badge/Classe-L3%20GLSI--C-2ea44f?style=for-the-badge)
![Année](https://img.shields.io/badge/Ann%C3%A9e-2026--2027-orange?style=for-the-badge)
![Rapports](https://img.shields.io/badge/Rapports-5-blueviolet?style=for-the-badge)

*De l'installation d'un service isolé jusqu'à l'intégration de plusieurs services autour d'un même domaine.*

</div>

---

## 📖 À propos

Ce dépôt rassemble les **comptes rendus de TP** du cours **Services Réseaux Avancés** (Département Génie Informatique, École Supérieure Polytechnique, UCAD).

Les quatre premiers rapports traitent chacun un service : l'**accès distant** (SSH, RDP, VNC et noVNC) et l'**attribution automatique d'adresses IP** (DHCP couplé à une base de données). Le cinquième, le **TP de synthèse**, les fait fonctionner ensemble autour du domaine `glsi.lan` de la PME fictive SMARTTECH, avec un nouveau service : le partage de fichiers SMB. Chaque rapport est rédigé en Markdown, avec les captures d'écran des manipulations.

| | |
|---|---|
| 🎓 **Cours** | Services Réseaux Avancés |
| 👨‍🏫 **Enseignant** | Dr. Keba GUEYE |
| 🏫 **Établissement** | DGI-ESP / UCAD |
| 👥 **Auteurs** | Ken Bougoul Diop · Amadou Demba Sy |

---

## 📚 Les rapports

|  #  | Rapport                                             | Technologies                                                   | Auteur(s)                         |                                                                        Consulter                                                                        |
| :-: | --------------------------------------------------- | -------------------------------------------------------------- | --------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------------------: |
|  1  | 🔐 **Mise en place du protocole SSH**               | OpenSSH, Kali Linux, macOS, MariaDB, Apache                    | Ken Bougoul Diop, Amadou Demba Sy |                                                       [📄 Lire](Rapport_TP_SSH/Rapport_TP_SSH.md)                                                       |
|  2  | 🖥️ **Configuration et utilisation de RDP**         | Windows 11, `mstsc`, Remmina, VirtualBox                       | Ken Bougoul Diop, Amadou Demba Sy |                                                       [📄 Lire](Rapport_TP_RDP/Rapport_TP_RDP.md)                                                       |
|  3  | 🧩 **Configuration et utilisation de VNC et noVNC** | TigerVNC, XFCE, RealVNC Viewer, websockify, noVNC              | Ken Bougoul Diop, Amadou Demba Sy |                                                 [📄 Lire](Rapport_TP_VNC_noVNC/Rapport_TP_VNC_noVNC.md)                                                 |
|  4  | 📡 **Serveur DHCP et base de données MariaDB**      | isc-dhcp-server, Linux Mint, Alpine Linux, MariaDB, VirtualBox | Amadou Demba Sy,Ken Bougoul Diop  |                                                  [📄 Lire](Rapport_TP_DHCP/Rapport_TP_DHCP_MariaDB.md)                                                  |
|  5  | 🏢 **TP de synthèse : SMARTTECH (glsi.lan)**        | Kea, BIND9, OpenSSH, xrdp, noVNC, SMB/CIFS, Windows 11         | Ken Bougoul Diop, Amadou Demba Sy | [📄 Lire](Rapport_TP_Synthese/Rapport%20TP%20Synthese%20Services%20Reseaux.md) · [📕 PDF](Rapport_TP_Synthese/Rapport_TP_Synthese_Services_Reseaux.pdf) |

---

## 🔐 1. SSH : Secure Shell

> Sécuriser l'accès à une machine distante en chiffrant toute la communication.

**Environnement :** serveur Kali Linux (machine virtuelle) et client macOS sur le même réseau local.

**Ce qui est couvert :**

- ✅ Installation, activation et vérification du serveur `openssh-server` (port 22)
- ✅ Première connexion par mot de passe et rôle du fichier `known_hosts`
- ✅ Authentification par clés (`ssh-keygen`, `scp`, `ssh-copy-id`)
- ✅ Tunnels SSH par redirection de port locale : **Apache** (port 1024) et **MariaDB** (port 3307)

**💡 À retenir :** la clé publique va sur la machine à laquelle on se connecte, la clé privée reste sur la machine d'où l'on se connecte.

➡️ [**Ouvrir le rapport SSH**](Rapport_TP_SSH/Rapport_TP_SSH.md)

---

## 🖥️ 2. RDP : Remote Desktop Protocol

> Prendre le contrôle du bureau d'une machine distante via le port TCP **3389**.

**Ce qui est couvert :**

- ✅ Activation du Bureau à distance sur Windows 11 Professionnel et vérification du pare-feu
- ✅ Connexion depuis un client Windows (`mstsc`) et gestion de l'avertissement de certificat auto-signé
- ✅ Connexion depuis un client Linux avec **Remmina**
- ✅ Serveur RDP intégré de **VirtualBox** pour accéder à une machine virtuelle Kali à distance

**💡 À retenir :** RDP est pratique mais doit être sécurisé : mots de passe robustes, accès limité aux utilisateurs autorisés, et VPN plutôt que port 3389 exposé sur Internet.

➡️ [**Ouvrir le rapport RDP**](Rapport_TP_RDP/Rapport_TP_RDP.md)

---

## 🧩 3. VNC et noVNC

> Partager un bureau graphique, d'abord avec un client natif, puis directement depuis un navigateur web.

**Ce qui est couvert :**

- ✅ Installation de **TigerVNC** et d'un bureau **XFCE**, session sur l'affichage `:1` (port 5901)
- ✅ Connexion avec **RealVNC Viewer**
- ✅ Chiffrement du trafic avec un tunnel SSH (port local 5902) et vérification dans `/var/log/auth.log`
- ✅ Accès par navigateur avec **noVNC** et **websockify** (port 6080), puis tunnel SSH (port 6081)
- ✅ Service `systemd` qui redémarre automatiquement avec la machine
- ✅ Questions de réflexion : rôle de websockify, noVNC face aux clients natifs, avantages et inconvénients

**💡 À retenir :** websockify fait le pont entre WebSocket (navigateur) et TCP brut (protocole RFB de VNC).

➡️ [**Ouvrir le rapport VNC / noVNC**](Rapport_TP_VNC_noVNC/Rapport_TP_VNC_noVNC.md)

---

## 📡 4. DHCP et base de données MariaDB

> Distribuer automatiquement des adresses IP sur un réseau interne VirtualBox, et garder la trace de chaque attribution dans une base de données.

**Environnement :** trois machines virtuelles reliées par le réseau interne `tp_reseau` : un serveur Linux Mint (192.168.10.1/24) et deux clients Alpine Linux.

**Ce qui est couvert :**

- ✅ Création des trois machines virtuelles sur un réseau interne VirtualBox
- ✅ Adresse statique du serveur avec `nmcli` et installation de **isc-dhcp-server**
- ✅ Distribution des adresses 192.168.10.50 à 192.168.10.100, avec passerelle, DNS et bail de 600 secondes
- ✅ Obtention automatique de l'adresse par les clients avec `udhcpc` (192.168.10.50 et 192.168.10.51)
- ✅ Base **MariaDB** `dhcp` avec la table `leases` (adresse MAC, adresse IP, durée et début du bail)
- ✅ Script appelé par le bloc `on commit` de `dhcpd.conf` pour enregistrer chaque attribution

**💡 À retenir :** le bloc `on commit` du serveur DHCP permet d'exécuter un script à chaque attribution de bail, ce qui relie le DHCP à la base de données.

➡️ [**Ouvrir le rapport DHCP / MariaDB**](Rapport_TP_DHCP/Rapport_TP_DHCP_MariaDB.md)

---

## 🏢 5. TP de synthèse : SMARTTECH (glsi.lan)

> Faire fonctionner ensemble DHCP (Kea), DNS, SSH, RDP et noVNC autour d'un partage de fichiers SMB, pour la PME SMARTTECH.

**Architecture (réseau hôte uniquement `192.168.56.0/24`) :**

| Machine | Rôle | Adresse IP |
|---|---|---|
| **PC-WIN** | Portable Windows 11 (client, partage `Direction`) | 192.168.56.1 |
| **srv** (nom d'hôte `amzosy`) | Serveur : Kea, BIND9, SSH, xrdp, noVNC | 192.168.56.10 (+ une carte en pont pour Internet) |
| **cli-linux** | Client Linux, adresse réservée par DHCP | 192.168.56.50 |

**Ce qui est couvert dans ce rapport :**

- ✅ Dépôt Git et cartes réseau du serveur (hôte uniquement + pont)
- ✅ **Kea** : réservation de 192.168.56.50 pour `cli-linux`, distribution du DNS 192.168.56.10 et du domaine `glsi.lan`, écoute limitée à la carte hôte uniquement
- ✅ **DNS (BIND9)** : zones directe et inverse, enregistrements `amzosy`, `pc-win`, `cli-linux`, alias `fichiers` et `bureau`
- ✅ **Windows** : résolution des noms `glsi.lan` grâce à une règle ciblée `Add-DnsClientNrptRule`
- ✅ **SSH par clé uniquement**, depuis Linux et depuis Windows
- ✅ **RDP** (xrdp) et **noVNC** accessibles par le nom `bureau.glsi.lan`
- ✅ **Partage SMB `Direction`** sur Windows (groupe, utilisateur, droits NTFS et de partage), monté de façon permanente par `cli-linux` en SMB 3.0 avec des identifiants protégés

**Fichiers de configuration versionnés** (dossier [`Rapport_TP_Synthese/config`](Rapport_TP_Synthese/config)) :

| Fichier | Rôle |
|---|---|
| [`kea-dhcp4.conf`](Rapport_TP_Synthese/config/kea-dhcp4.conf) | Serveur DHCP Kea : interface, réservation, options DNS et domaine |
| [`named.conf.options`](Rapport_TP_Synthese/config/named.conf.options) | Options BIND9 : écoute, requêtes autorisées, redirecteurs |
| [`named.conf.local`](Rapport_TP_Synthese/config/named.conf.local) | Déclaration des zones `glsi.lan` et `56.168.192.in-addr.arpa` |
| [`db.glsi.lan`](Rapport_TP_Synthese/config/db.glsi.lan) | Zone directe |
| [`db.192.168.56`](Rapport_TP_Synthese/config/db.192.168.56) | Zone inverse |

**💡 À retenir :** chaque service a été validé par un test (bail Kea, `dig`, connexion SSH par clé, accès au partage monté), ce qui prouve que l'ensemble fonctionne et pas seulement chaque service isolé.

➡️ [**Ouvrir le rapport de synthèse**](Rapport_TP_Synthese/Rapport%20TP%20Synthese%20Services%20Reseaux.md) · [**Version PDF**](Rapport_TP_Synthese/Rapport_TP_Synthese_Services_Reseaux.pdf)

---

## 🔌 Les protocoles en bref

| Protocole | Port par défaut | Rôle / interface | Chiffrement natif |
|---|:-:|---|:-:|
| **SSH** | 22 | Terminal distant | ✅ Oui |
| **RDP** | 3389 | Bureau distant | ✅ TLS (certificat auto-signé par défaut) |
| **VNC** | 5900 + n° d'affichage | Bureau graphique | ❌ Non (tunnel SSH recommandé) |
| **noVNC** | 6080 (proxy websockify) | Navigateur web | ❌ Non (HTTPS ou tunnel SSH recommandé) |
| **DHCP** | UDP 67 (serveur) / 68 (client) | Attribution automatique d'adresses IP | ❌ Non |
| **DNS** | 53 | Résolution de noms | ❌ Non |
| **SMB** | 445 | Partage de fichiers | ✅ SMB 3 (chiffrement selon la configuration) |

---

## 🗂️ Structure du dépôt

```text
tpsra/
├── Rapport_TP_SSH/                    # TP SSH : rapport + captures
├── Rapport_TP_RDP/                    # TP RDP : rapport + captures
├── Rapport_TP_VNC_noVNC/              # TP VNC et noVNC : rapport + captures
├── Rapport_TP_DHCP/                   # TP DHCP et MariaDB : rapport + captures
├── Rapport_TP_Synthese/               # TP de synthèse
│   ├── config/                        #   configurations Kea et BIND9
│   ├── images/                        #   captures
│   ├── Rapport TP Synthese Services Reseaux.md
│   └── Rapport_TP_Synthese_Services_Reseaux.pdf
└── README.md
```

---

## 🛠️ Outils utilisés

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Linux Mint](https://img.shields.io/badge/Linux%20Mint-87CF3E?style=flat-square&logo=linuxmint&logoColor=white)
![Alpine Linux](https://img.shields.io/badge/Alpine%20Linux-0D597F?style=flat-square&logo=alpinelinux&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

---

## 👥 Auteurs

| | |
|---|---|
| **Ken Bougoul Diop** | Étudiant en L3 GLSI-C, ESP / UCAD |
| **Amadou Demba Sy** | Étudiant en L3 GLSI-C, ESP / UCAD |

<div align="center">

*Département Génie Informatique · École Supérieure Polytechnique · UCAD Dakar · 2026-2027*

</div>
