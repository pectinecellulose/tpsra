<div align="center">

# 🌐 TP Services Réseaux Avancés

**Comptes rendus de travaux pratiques : SSH · RDP · VNC · noVNC**

![École](https://img.shields.io/badge/ESP-UCAD%20Dakar-0b5ea8?style=for-the-badge)
![Classe](https://img.shields.io/badge/Classe-L3%20GLSI--C-2ea44f?style=for-the-badge)
![Année](https://img.shields.io/badge/Ann%C3%A9e-2026--2027-orange?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Markdown-lightgrey?style=for-the-badge&logo=markdown)

*Accès distant sécurisé, de l'installation du service jusqu'aux tunnels chiffrés.*

</div>

---

## 📖 À propos

Ce dépôt rassemble les **comptes rendus de TP** du cours **Services Réseaux Avancés** (Département Génie Informatique, École Supérieure Polytechnique, UCAD).

Chaque rapport suit la même démarche : installer et configurer un service d'accès distant, s'y connecter depuis un client, puis analyser les problèmes rencontrés et les moyens de sécuriser la connexion. Les rapports sont rédigés en Markdown, avec les captures d'écran de chaque manipulation.

| | |
|---|---|
| 🎓 **Cours** | Services Réseaux Avancés |
| 👨‍🏫 **Enseignant** | Dr. Keba GUEYE |
| 🏫 **Établissement** | DGI-ESP / UCAD |
| 👥 **Binôme** | Ken Bougoul Diop · Amadou Demba Sy |

---

## 📚 Les rapports

| # | Rapport | Technologies | Consulter |
|:-:|---|---|:-:|
| 1 | 🔐 **Mise en place du protocole SSH** | OpenSSH, Kali Linux, macOS, MariaDB, Apache | [📄 Lire](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_SSH) |
| 2 | 🖥️ **Configuration et utilisation de RDP** | Windows 11, `mstsc`, Remmina, VirtualBox | [📄 Lire](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_RDP) |
| 3 | 🧩 **Configuration et utilisation de VNC et noVNC** | TigerVNC, XFCE, RealVNC Viewer, websockify, noVNC | [📄 Lire](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_VNC_noVNC) |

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

➡️ [**Ouvrir le rapport SSH**](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_SSH)

---

## 🖥️ 2. RDP : Remote Desktop Protocol

> Prendre le contrôle du bureau d'une machine distante via le port TCP **3389**.

**Ce qui est couvert :**

- ✅ Activation du Bureau à distance sur Windows 11 Professionnel et vérification du pare-feu
- ✅ Connexion depuis un client Windows (`mstsc`) et gestion de l'avertissement de certificat auto-signé
- ✅ Connexion depuis un client Linux avec **Remmina**
- ✅ Serveur RDP intégré de **VirtualBox** pour accéder à une machine virtuelle Kali à distance

**💡 À retenir :** RDP est pratique mais doit être sécurisé : mots de passe robustes, accès limité aux utilisateurs autorisés, et VPN plutôt que port 3389 exposé sur Internet.

➡️ [**Ouvrir le rapport RDP**](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_RDP)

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

➡️ [**Ouvrir le rapport VNC / noVNC**](https://github.com/pectinecellulose/tpsra/tree/main/Rapport_TP_VNC_noVNC)

---

## 🔌 Les protocoles en bref

| Protocole | Port par défaut | Interface | Chiffrement natif |
|---|:-:|---|:-:|
| **SSH** | 22 | Terminal | ✅ Oui |
| **RDP** | 3389 | Bureau Windows | ✅ TLS (certificat auto-signé par défaut) |
| **VNC** | 5900 + n° d'affichage | Bureau graphique | ❌ Non (tunnel SSH recommandé) |
| **noVNC** | 6080 (proxy websockify) | Navigateur web | ❌ Non (HTTPS ou tunnel SSH recommandé) |

---

## 🗂️ Structure du dépôt

```text
tpsra/
├── Rapport_TP_SSH/          # TP SSH : rapport + captures
├── Rapport_TP_RDP/          # TP RDP : rapport + captures
├── Rapport_TP_VNC_noVNC/    # TP VNC et noVNC : rapport + captures
└── README.md
```

---

## 🛠️ Outils utilisés

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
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
