![Logo École Supérieure Polytechnique](images/image-01.png)

# DEPARTEMENT GENIE INFORMATIQUE

## Rapport TP de synthèse : Services Réseaux pour la PME SMARTTECH (domaine glsi.lan)

**Fait par :** Ken Bougoul Diop et Amadou Demba SY

**Classe :** L3GLSI C

---

## Introduction

Dans ce TP, nous faisons fonctionner ensemble les services déjà installés (DHCP avec Kea, DNS, SSH, RDP et VNC/noVNC) autour d'un nouveau service, le partage de fichiers SMB/CIFS, pour la PME fictive SMARTTECH dont le domaine est `glsi.lan`.

Ce rapport présente la partie réalisée par notre binôme : la préparation du dépôt, l'intégration des services existants (DHCP, DNS, SSH par clé, RDP et noVNC) et le partage de fichiers Windows vers Linux. Seules les captures importantes ont été conservées.

## Architecture et plan d'adressage

| Machine | Rôle | Système | Adresse IP |
|---|---|---|---|
| **PC-WIN** | Portable Windows, carte « hôte uniquement » | Windows 11 | 192.168.56.1 |
| **srv** | Serveur (nom d'hôte `amzosy`), DHCP, DNS, SSH, RDP, noVNC | Linux (VM) | 192.168.56.10 (hôte uniquement) + une carte en pont pour Internet |
| **cli-linux** | Client Linux, adresse réservée par DHCP | Linux (VM) | 192.168.56.50 |

Le réseau interne est `192.168.56.0/24`. Sur le serveur, le nom d'hôte est `amzosy` : c'est ce nom qui apparaît dans les zones DNS et les captures à la place de `srv`, les alias `fichiers` et `bureau` pointant vers lui.

---

## Phase 0 : Préparation du dépôt et du réseau du serveur

### Dépôt Git

Le dépôt `smarttech` versionne les configurations et les scripts. Son arborescence contient notamment les dossiers `conf` (avec `dns`, `kea`, `samba`, `ssh`), `docs/captures`, `scripts`, `spec`, `tests` et `windows`. Le `git log` montre le commit initial.

![Arborescence du dépôt smarttech et git log](images/image-02.png)

### Cartes réseau du serveur

La connexion NetworkManager `interne` (carte `enp0s3`, hôte uniquement) reçoit l'adresse statique 192.168.56.10/24 sans passerelle ; la connexion `Connexion filaire 1` (`enp0s8`, pont) reste en DHCP et assure l'accès à Internet.

![Connexions NetworkManager du serveur](images/image-03.png)

![ip -br a, ip route et ping de 192.168.56.1 depuis le serveur](images/image-04.png)

La route par défaut passe par la carte en pont (`enp0s8`), tandis que le réseau 192.168.56.0/24 est joint par `enp0s3`. Le ping vers 192.168.56.1 (PC-WIN) répond sans perte.

---

## 1. Intégration de Kea (DHCP)

Kea distribue l'adresse 192.168.56.50 à `cli-linux` grâce à une réservation. Le fichier de baux `/var/lib/kea/kea-leases4.csv` du serveur montre ce bail : l'adresse 192.168.56.50 est attribuée à l'adresse MAC de `cli-linux`, avec le nom d'hôte `cli-linux`.

![Fichier de baux de Kea : 192.168.56.50 attribuée à cli-linux](images/image-05.png)

Sur `cli-linux`, l'interface `enp0s3` a bien reçu 192.168.56.50/24. La commande `nmcli device show` confirme que le DNS distribué est 192.168.56.10 et que le domaine de recherche est `glsi.lan`.

![cli-linux : adresse, DNS et domaine reçus par DHCP](images/image-06.png)

---

## 2. Intégration du DNS (BIND9)

### Configuration du serveur

Dans `named.conf.options`, le serveur écoute uniquement sur 192.168.56.10 et 127.0.0.1. Les requêtes et la récursion sont limitées au réseau 192.168.56.0/24, et les requêtes externes sont transmises (`forwarders`) à la passerelle du réseau en pont, 10.106.63.254.

![Fichier named.conf.options](images/image-07.png)

Dans `named.conf.local`, deux zones maîtres sont déclarées : la zone directe `glsi.lan` et la zone inverse `56.168.192.in-addr.arpa`.

![Fichier named.conf.local : zones glsi.lan et 56.168.192.in-addr.arpa](images/image-08.png)

### Zones directe et inverse

La zone directe contient les enregistrements `amzosy` (192.168.56.10), `pc-win` (192.168.56.1) et `cli-linux` (192.168.56.50), ainsi que les alias `fichiers` et `bureau` (CNAME vers `amzosy`).

![Zone directe db.glsi.lan](images/image-09.png)

La zone inverse contient les enregistrements PTR correspondants pour les adresses .10, .1 et .50.

![Zone inverse db.192.168.56](images/image-10.png)

### Vérification et démarrage

`named-checkconf` ne signale aucune erreur et `named-checkzone` valide les deux zones (serial 2026121601, résultat `OK`). Le service est actif. `bind9` étant un alias de `named.service`, c'est `named` qui est activé au démarrage.

![named-checkconf, named-checkzone et état du service](images/image-11.png)

### Tests de résolution

Depuis le serveur, `dig` résout `amzosy.glsi.lan`, l'alias `bureau.glsi.lan` (qui renvoie vers `amzosy.glsi.lan`) et la résolution inverse de 192.168.56.50 (`cli-linux.glsi.lan`).

![dig : résolution directe, alias et inverse](images/image-12.png)

La résolution d'un nom externe (`debian.org`) fonctionne aussi, ce qui confirme que la redirection vers le DNS du réseau en pont est opérationnelle.

![dig @192.168.56.10 debian.org](images/image-13.png)

Le serveur utilise son propre DNS pour le domaine `glsi.lan` (`ipv4.dns` et `ipv4.dns-search` configurés avec `nmcli`) : `nslookup` et `ping` sur `amzosy.glsi.lan` répondent.

![Résolution et ping de amzosy.glsi.lan depuis le serveur](images/image-14.png)

Depuis `cli-linux`, l'alias `bureau.glsi.lan` est résolu comme nom canonique de `amzosy.glsi.lan`, la résolution inverse de 192.168.56.10 fonctionne et le ping répond.

![cli-linux : nslookup de bureau.glsi.lan, résolution inverse et ping](images/image-15.png)

### Résolution des noms glsi.lan depuis Windows

Sur PC-WIN, une règle ciblée `Add-DnsClientNrptRule` envoie uniquement les requêtes du domaine `.glsi.lan` vers le DNS 192.168.56.10, sans modifier le DNS utilisé pour le reste du trafic. Après vidage du cache, `Resolve-DnsName` résout `amzosy.glsi.lan` et l'alias `bureau.glsi.lan`.

![Règle NRPT et Resolve-DnsName sur Windows](images/image-16.png)

---

## 3. SSH par clé, depuis Linux et depuis Windows

### Depuis cli-linux

Une paire de clés ed25519 est générée sur `cli-linux` avec `ssh-keygen`, puis la clé publique est copiée sur le serveur avec `ssh-copy-id amzosy@amzosy.glsi.lan` (le mot de passe n'est demandé que cette fois-là).

![cli-linux : ssh-keygen et ssh-copy-id](images/image-17.png)

La connexion `ssh amzosy@amzosy.glsi.lan` s'ouvre ensuite directement, sans mot de passe.

![cli-linux : connexion SSH par clé](images/image-18.png)

### Depuis Windows

Sur PC-WIN (OpenSSH pour Windows), une paire de clés ed25519 est générée.

![Windows : ssh-keygen](images/image-19.png)

La clé publique est ajoutée au fichier `authorized_keys` du serveur en une commande (création du dossier `.ssh`, droits 700 et 600). Le mot de passe est demandé une seule fois, pour cette installation.

![Windows : envoi de la clé publique vers le serveur](images/image-20.png)

Le test avec `-o PasswordAuthentication=no` se connecte sans mot de passe, d'abord par l'adresse IP.

![Windows : connexion par clé avec l'adresse IP](images/image-21.png)

Puis par le nom `amzosy.glsi.lan`, ce qui valide aussi la résolution DNS depuis Windows.

![Windows : connexion par clé avec le nom amzosy.glsi.lan](images/image-22.png)

### Connexion par clé uniquement

Le fichier `/etc/ssh/sshd_config.d/10-hardening.conf` du serveur contient `PasswordAuthentication no` et `PermitRootLogin no`.

![Recherche de PasswordAuthentication dans la configuration SSH](images/image-23.png)

Pour le prouver, nous forçons la connexion sans clé avec `-o PubkeyAuthentication=no` : le serveur répond `Permission denied (publickey)`, depuis `cli-linux` comme depuis Windows.

![cli-linux : accès refusé sans clé](images/image-24.png)

![Windows : accès refusé sans clé](images/image-25.png)

---

## 4. RDP et noVNC par le nom bureau.glsi.lan

### RDP (xrdp)

Le service `xrdp` est activé et démarré, l'utilisateur `xrdp` est ajouté au groupe `ssl-cert`, et le fichier `~/.xsession` lance la session `cinnamon-session`. La commande `ss` montre que le port 3389 est en écoute.

![Installation et activation de xrdp, port 3389 en écoute](images/image-26.png)

Depuis Windows, `mstsc /v:bureau.glsi.lan` atteint le serveur. L'avertissement de certificat apparaît : le nom demandé (`bureau.glsi.lan`) ne correspond pas au nom figurant dans le certificat (`mint`), et le certificat n'est pas émis par une autorité de confiance.

![Connexion RDP vers bureau.glsi.lan : avertissement de certificat](images/image-27.png)

### noVNC

Les paquets `tigervnc-standalone-server`, `tigervnc-common`, `novnc` et `websockify` sont déjà installés, et le mot de passe VNC est défini avec `vncpasswd`.

![Paquets VNC et noVNC, vncpasswd](images/image-28.png)

Le service noVNC (websockify) écoute sur le port 6080.

![Port 6080 en écoute](images/image-29.png)

La page d'accueil noVNC est accessible par le nom `bureau.glsi.lan`, à l'adresse `http://bureau.glsi.lan:6080/vnc.html`. Le navigateur signale l'absence de HTTPS.

![Page noVNC ouverte avec bureau.glsi.lan:6080](images/image-30.png)

---

## 5. Partage de fichiers SMB : Windows vers Linux

### Préparation de Windows

Le profil du réseau Wi-Fi est passé de « Public » à « Privé » avec `Set-NetConnectionProfile`. Le groupe local `Direction` est ensuite créé.

![Profil réseau privé et création du groupe Direction](images/image-31.png)

L'utilisateur `dg` (directeur général) est créé avec un mot de passe saisi en mode masqué (`-AsSecureString`), puis ajouté au groupe `Direction`. Le dossier `C:\Direction` est créé.

![Création de l'utilisateur dg, ajout au groupe et création du dossier](images/image-32.png)

### Droits NTFS

L'héritage est désactivé sur `C:\Direction`, puis les droits sont attribués avec `icacls` : contrôle total pour les administrateurs et le système, modification pour le groupe `Direction`.

![Droits NTFS avec icacls](images/image-33.png)

### Droits de partage

Le partage `Direction` est créé avec `New-SmbShare` : contrôle total pour les administrateurs et droit de modification pour le groupe `Direction`. `Get-SmbShareAccess` confirme ces droits.

![Création du partage Direction et droits de partage](images/image-34.png)

Le port 445 (SMB) est en écoute sur le PC.

![Port 445 en écoute](images/image-35.png)

### Accès depuis cli-linux

Avec `smbclient`, `cli-linux` liste les partages de `pc-win.glsi.lan` avec l'utilisateur `dg` (le partage `Direction` apparaît) puis affiche le contenu du dossier. Le client indique que SMB1 est désactivé.

![smbclient : liste des partages et contenu de Direction](images/image-36.png)

### Montage permanent avec identifiants protégés

Le point de montage `/mnt/direction` est créé, et les identifiants sont placés dans un fichier réservé à root, hors du dépôt Git. Le fichier est rendu lisible uniquement par root (`chmod 600`, `chown root:root`).

![Création du point de montage et du fichier d'identifiants](images/image-37.png)

![Droits du fichier d'identifiants : -rw------- root root](images/image-38.png)

La sortie de `mount` montre le partage `//pc-win.glsi.lan/Direction` monté sur `/mnt/direction` en CIFS, protocole SMB 3.0 (`vers=3.0`), par le nom `pc-win.glsi.lan`, avec l'utilisateur `dg`. Les options `x-systemd.automount` et `_netdev` indiquent un montage permanent géré par systemd.

![mount | grep direction : montage CIFS en SMB 3.0 avec automount](images/image-39.png)

---

## Conclusion

Dans cette partie du TP, nous avons préparé le dépôt et les cartes réseau du serveur, puis intégré les services existants autour du domaine `glsi.lan` : réservation DHCP de 192.168.56.50 pour `cli-linux` avec distribution du DNS et du domaine, zones DNS directe et inverse avec les alias `fichiers` et `bureau`, résolution depuis Windows grâce à une règle NRPT ciblée, et connexion SSH par clé uniquement depuis Linux et depuis Windows.

Nous avons aussi mis en place l'accès RDP et noVNC par le nom `bureau.glsi.lan` et le partage `Direction` de Windows (groupe, utilisateur, droits NTFS et droits de partage), monté de façon permanente par `cli-linux` en SMB 3.0 avec des identifiants protégés.
