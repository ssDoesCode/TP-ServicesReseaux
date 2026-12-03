# Configuration et sécurisation d'un serveur VNC

**Déploiement de TigerVNC avec environnement XFCE sous Ubuntu et encapsulation par tunnel SSH**

| | |
|---|---|
| **École** | DGI – École Supérieure Polytechnique (ESP) / UCAD |
| **Formation** | Licence 3 – Génie Logiciel et Systèmes d'Information (L3 GLSI) |
| **Année académique** | 2026 – 2027 |
| **Module** | Services Réseaux Avancés |
| **Professeur** | Dr. GUEYE |
| **Réalisé par** | Seynabou SOW |

---

## Sommaire

1. [Objectif et architecture de l'environnement](#1-objectif-et-architecture-de-lenvironnement)
2. [Étape 1 : Installation du serveur VNC et de l'environnement graphique](#2-étape-1--installation-du-serveur-vnc-et-de-lenvironnement-graphique)
3. [Étape 2 : Configuration initiale et test de connexion directe](#3-étape-2--configuration-initiale-et-test-de-connexion-directe)
4. [Analyse et résolution des incidents techniques](#4-analyse-et-résolution-des-incidents-techniques-rencontrés)
5. [Étape 3 : Sécurisation du flux VNC via un tunnel SSH](#5-étape-3--sécurisation-du-flux-vnc-via-un-tunnel-ssh)
6. [Conclusion](#6-conclusion)

---

## 1. Objectif et architecture de l'environnement

L'objectif de ce travail pratique est de déployer, configurer et sécuriser un serveur **VNC** (*Virtual Network Computing*) sur une machine Linux afin de permettre une prise de contrôle graphique distante fiable et chiffrée depuis un poste client.

Le protocole **RFB** (*Remote Framebuffer*) utilisé par VNC transmet les événements clavier/souris du client vers le serveur et renvoie en temps réel les mises à jour de l'affichage graphique.

L'infrastructure repose sur une architecture client-serveur virtualisée via **VirtualBox** :

| Rôle | Système & logiciels | Configuration réseau & fonction |
|---|---|---|
| **Machine serveur** (`seynUX`) | VM Ubuntu (VirtualBox), `tigervnc-standalone-server`, environnement `xfce4`, `dbus-x11` | Interface Host-Only : `192.168.56.102`. Héberge la session graphique distante sur l'affichage `:2` (port TCP `5902`) et le démon `sshd` (port `22`). |
| **Machine cliente** (hôte Windows) | Windows 10/11, client TigerVNC Viewer v1.16.2, client OpenSSH (PowerShell) | Interface hôte VirtualBox : `192.168.56.1`. Prend le contrôle à distance en accès direct, puis via une redirection de port local SSH. |

---

## 2. Étape 1 : Installation du serveur VNC et de l'environnement graphique

Sur la machine serveur Ubuntu, nous avons actualisé l'index des dépôts puis installé le serveur VNC autonome (`tigervnc-standalone-server`) accompagné d'un environnement de bureau léger (`xfce4` et `xfce4-goodies`), mieux adapté aux sessions distantes qu'un environnement lourd comme GNOME. Lors de la configuration des paquets, le gestionnaire de session graphique `lightdm` a été sélectionné.

```bash
sudo apt update && sudo apt upgrade -y
```

![Mise à jour de l'index des dépôts avec sudo apt update && sudo apt upgrade -y](images/01-apt-update-upgrade.png)
*Figure 1 : Actualisation des dépôts et mise à niveau du système.*

```bash
sudo apt install tigervnc-standalone-server xfce4 xfce4-goodies -y
```

![Installation de tigervnc-standalone-server, xfce4 et xfce4-goodies](images/02-installation-paquets.png)
*Figure 2 : Installation de `tigervnc-standalone-server`, `xfce4` et `xfce4-goodies`.*

![Boîte de dialogue de configuration de lightdm pour le choix du gestionnaire de session](images/03-choix-lightdm.png)
*Figure 3 : Configuration de `lightdm` — choix du gestionnaire graphique de session par défaut.*

---

## 3. Étape 2 : Configuration initiale et test de connexion directe

Après l'installation, le fichier de démarrage `~/.config/tigervnc/xstartup` a été édité pour initialiser une session XFCE via D-Bus.

```bash
cat ~/.config/tigervnc/xstartup
```

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec dbus-launch --exit-with-session startxfce4
```

![Contenu initial du fichier ~/.config/tigervnc/xstartup](images/04-xstartup-initial.png)
*Figure 4 : Contenu du fichier `~/.config/tigervnc/xstartup`.*

Le serveur a ensuite été démarré sur l'affichage virtuel `:2` (port TCP `5902`) avec l'option `-localhost no`, afin d'autoriser les connexions entrantes depuis le réseau privé hôte (`192.168.56.0/24`).

```bash
vncserver :2 -localhost no
```

![Démarrage du serveur Xtigervnc sur le port 5902 pour l'affichage :2](images/05-demarrage-vncserver.png)
*Figure 5 : Démarrage de `vncserver :2 -localhost no` (port 5902).*

Côté poste client Windows, le client graphique **TigerVNC Viewer** (v1.16.2) a été installé en ligne de commande via le gestionnaire de paquets Windows, puis configuré pour joindre l'adresse `192.168.56.102:5902`.

```powershell
winget install TigerVNC.TigerVNC
```

![Installation de TigerVNC via winget dans PowerShell](images/06-winget-tigervnc.png)
*Figure 6 : Installation du client via PowerShell avec `winget install TigerVNC.TigerVNC`.*

![Fenêtre TigerVNC Viewer avec l'adresse 192.168.56.102:5902](images/07-viewer-connexion-directe.png)
*Figure 7 : Fenêtre TigerVNC Viewer configurée sur `192.168.56.102:5902`.*

---

## 4. Analyse et résolution des incidents techniques rencontrés

Lors de la mise en service et des premiers tests de connexion depuis Windows, plusieurs blocages liés aux versions récentes d'Ubuntu (session Wayland et gestion D-Bus) sont apparus. Le tableau ci-dessous détaille le diagnostic et la résolution appliquée.

| Incident / Symptôme | Cause technique identifiée | Solution appliquée |
|---|---|---|
| **1. Port `:1` (5901) indisponible** (`Cannot establish any listening sockets`) | La session graphique locale d'Ubuntu sur la console VirtualBox occupait déjà le premier affichage X/Wayland. | Basculement explicite du serveur TigerVNC sur l'affichage secondaire `:2` (port TCP `5902`). |
| **2. Connexion refusée** (erreur 10061) depuis Windows | Par sécurité, TigerVNC n'écoute par défaut que sur l'interface de bouclage locale (`127.0.0.1`). | Ajout du paramètre `-localhost no` au lancement de `vncserver` pour écouter sur `192.168.56.102`. |
| **3. Arrêt prématuré (< 3 s)** (`dbus-launch not found`) | Le paquet `dbus-x11` n'est pas installé par défaut sur Ubuntu, empêchant XFCE d'initialiser son bus de session. | Installation de `dbus-x11` et appel explicite à `dbus-run-session` dans le script `xstartup`. |
| **4. Écran noir (Black Screen)** après authentification | L'utilisateur `seynux` possédait déjà une session graphique Wayland active sur la console principale, créant un verrou de session D-Bus/UID qui bloquait l'affichage de XFCE sur `:2`. | Création d'un compte utilisateur dédié `tpuser` (sans session Wayland locale ouverte) et exécution de `dbus-run-session -- startxfce4`. |

### Procédure complète ayant permis l'affichage graphique (compte dédié `tpuser`)

Pour résoudre l'incident n°4, nous avons créé l'utilisateur dédié `tpuser` et configuré son script `/home/tpuser/.config/tigervnc/xstartup` avec la variable `XDG_CURRENT_DESKTOP=XFCE` et le lanceur `dbus-run-session` :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_CURRENT_DESKTOP=XFCE
exec dbus-run-session -- startxfce4
```

![Édition de /home/tpuser/.config/tigervnc/xstartup avec GNU nano](images/08-xstartup-tpuser.png)
*Figure 8 : Éditeur GNU nano sur `/home/tpuser/.config/tigervnc/xstartup` (`exec dbus-run-session -- startxfce4`).*

La connexion directe sur `192.168.56.102:5902` affiche alors le bureau XFCE complet.

![Bureau XFCE complet dans la fenêtre seynUX:2 (tpuser) - TigerVNC](images/09-bureau-xfce-tpuser.png)
*Figure 9 : Fenêtre `seynUX:2 (tpuser) - TigerVNC` affichant le bureau XFCE (menu Applications et dock).*

---

## 5. Étape 3 : Sécurisation du flux VNC via un tunnel SSH

Bien que fonctionnelle, une connexion VNC directe présente une faille de sécurité majeure : le protocole RFB ne chiffre pas nativement le flux vidéo ni l'intégralité des échanges réseau, exposant la session aux attaques par écoute (*sniffing*).

Pour sécuriser la prise de contrôle distante, nous avons encapsulé le trafic VNC dans un **tunnel SSH chiffré** par redirection de port local (*Local Port Forwarding*).

### 5.1 Installation du serveur OpenSSH sur Ubuntu

Vérification et installation du démon `openssh-server` sur la VM serveur.

```bash
sudo apt install openssh-server -y
```

![Installation d'openssh-server avec le compte tpuser](images/10-install-openssh.png)
*Figure 10 : Installation d'`openssh-server` depuis le compte `tpuser`.*

### 5.2 Établissement du tunnel depuis Windows

Exécution de la commande suivante dans PowerShell :

```powershell
ssh -L 5902:localhost:5902 tpuser@192.168.56.102
```

Cette directive lie le port local `5902` du poste Windows au port `5902` de la machine serveur à travers une connexion SSH authentifiée et chiffrée (clé ED25519).

Lors de la première connexion, SSH demande de confirmer l'empreinte (*fingerprint*) de la clé ED25519 du serveur ; après validation par `yes`, la connexion est établie.

![Commande ssh -L 5902:localhost:5902 tpuser@192.168.56.102 dans PowerShell et confirmation de l'empreinte de la clé ED25519](images/11-tunnel-ssh.png)
*Figure 11 : Établissement du tunnel SSH depuis PowerShell (commande `ssh -L` et confirmation de l'empreinte de la clé du serveur).*

![Invite tpuser@seynUX:~$ après l'ouverture de la session SSH](images/12-session-ssh-tpuser.png)
*Figure 12 : Session SSH ouverte sur le serveur en tant que `tpuser` — le tunnel est actif.*

### 5.3 Connexion VNC via le tunnel

Fermeture de l'ancienne session directe dans TigerVNC Viewer, puis ouverture d'une nouvelle session pointant vers `localhost:5902`.

![Connexion TigerVNC Viewer sur localhost:5902](images/13-viewer-localhost.png)
*Figure 13 : Connexion TigerVNC sur `localhost:5902`.*

![Bureau XFCE de tpuser affiché via le tunnel SSH](images/14-bureau-xfce-tunnel.png)
*Figure 14 : Bureau XFCE de `tpuser` obtenu à travers le tunnel SSH.*

La preuve de l'authentification SSH figure dans le journal `/var/log/auth.log` du serveur :

![Ligne Accepted password for tpuser from 192.168.56.1 dans /var/log/auth.log](images/15-authlog-accepted-password.png)
*Figure 15 : Journal d'authentification — `Accepted password for tpuser from 192.168.56.1`.*

---

## 6. Conclusion

Ce travail pratique a permis de maîtriser l'architecture d'un accès graphique distant sous Linux avec **TigerVNC** et **XFCE**, de diagnostiquer les contraintes liées aux sessions Wayland/D-Bus modernes par l'isolation d'un compte utilisateur dédié (`tpuser`), et de garantir la confidentialité des échanges en encapsulant le protocole VNC dans un **tunnel SSH chiffré**.
