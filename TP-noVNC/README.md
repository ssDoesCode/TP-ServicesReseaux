# Mise en place d'un accès noVNC via navigateur web

**Déploiement d'une passerelle WebSockets (Websockify) et sécurisation par redirection de port SSH**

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

1. [Objectif et principe de fonctionnement](#1-objectif-et-principe-de-fonctionnement)
2. [Étapes 1 et 2 : Vérification du serveur VNC et installation de noVNC](#2-étapes-1-et-2--vérification-du-serveur-vnc-et-installation-de-novnc)
3. [Étape 3 : Démarrage du proxy Websockify sur le port 6080](#3-étape-3--démarrage-du-proxy-websockify-sur-le-port-6080)
4. [Étape 4 : Test d'accès direct depuis le navigateur web (Windows)](#4-étape-4--test-daccès-direct-depuis-le-navigateur-web-windows)
5. [Étape 5 : Sécurisation de l'accès noVNC via un tunnel SSH](#5-étape-5--sécurisation-de-laccès-novnc-via-un-tunnel-ssh)
6. [Réponses aux questions de réflexion et synthèse comparative](#6-réponses-aux-questions-de-réflexion-et-synthèse-comparative)

---

## 1. Objectif et principe de fonctionnement

L'objectif de ce travail pratique est de configurer un accès graphique distant basé sur **noVNC** afin de contrôler une machine serveur Linux directement depuis un navigateur web standard (Microsoft Edge, Chrome ou Firefox), sans installer de client lourd sur le poste client.

Un navigateur web ne pouvant pas établir de sockets TCP bruts directement vers un serveur VNC classique (protocole RFB), l'architecture repose sur l'association de deux composants complémentaires :

- **noVNC** : une application cliente développée en HTML5, CSS et JavaScript (Canvas et WebSockets), servie via HTTP sur le port TCP `6080`.
- **Websockify** : une passerelle protocolaire (proxy) qui reçoit les trames WebSockets émises par le navigateur sur le port `6080` et les traduit en temps réel en flux TCP VNC standard vers le serveur TigerVNC actif sur `localhost:5902`.

---

## 2. Étapes 1 et 2 : Vérification du serveur VNC et installation de noVNC

Dans la continuité du précédent TP, le serveur TigerVNC du compte dédié `tpuser` a été vérifié sur l'affichage `:2` (port `5902`). Après actualisation des dépôts Ubuntu, les paquets `git` et `websockify` ont été installés, puis le dépôt officiel de noVNC a été cloné dans le répertoire système `/opt/noVNC`.

```bash
ss -tulpn | grep 5902
sudo apt update
```

![Vérification du port 5902 avec ss -tulpn puis actualisation des dépôts avec sudo apt update](images/01-verification-vnc-apt-update.png)
*Figure 1 : Vérification du serveur VNC sur le port 5902 et actualisation des dépôts.*

```bash
sudo apt install git websockify -y
```

![Installation des paquets git et websockify](images/02-install-git-websockify.png)
*Figure 2 : Installation de `git` et `websockify`.*

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

![Clonage du dépôt noVNC dans /opt](images/03-clone-novnc.png)
*Figure 3 : Clonage du dépôt officiel noVNC dans `/opt/noVNC`.*

```bash
ls /opt/noVNC
```

![Contenu du répertoire /opt/noVNC avec vnc.html et le dossier utils](images/04-contenu-opt-novnc.png)
*Figure 4 : Contenu du répertoire `/opt/noVNC` (`vnc.html`, `utils`, etc.).*

---

## 3. Étape 3 : Démarrage du proxy Websockify sur le port 6080

Depuis le répertoire `/opt/noVNC`, le script `./utils/novnc_proxy` a été exécuté avec l'option `--vnc localhost:5902`. Cette commande démarre simultanément le serveur web embarqué servant l'interface HTML5 et le proxy Websockify assurant le relais entre le port d'écoute externe `6080` et le serveur VNC local sur le port `5902`.

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

![Sortie du script novnc_proxy : Starting webserver and WebSockets proxy on port 6080, proxying from :6080 to localhost:5902](images/05-demarrage-novnc-proxy.png)
*Figure 5 : Démarrage du proxy — `Starting webserver and WebSockets proxy on port 6080` et `proxying from :6080 to localhost:5902`.*

La sortie du script indique également `No SSL/TLS support (no cert file)` : aucun certificat n'est configuré, le flux n'est donc pas chiffré (voir étapes 4 et 5).

---

## 4. Étape 4 : Test d'accès direct depuis le navigateur web (Windows)

Depuis le poste client Windows, nous avons ouvert Microsoft Edge à l'adresse `http://192.168.56.102:6080/vnc.html`. Après avoir cliqué sur le bouton **Connecter** et renseigné le mot de passe VNC de `tpuser`, l'environnement graphique XFCE s'est affiché directement dans l'onglet du navigateur.

On remarque toutefois l'avertissement **« Non sécurisé »** dans la barre d'adresse, confirmant que les échanges HTTP/WebSocket transitent en clair sur le réseau.

![Page d'accueil noVNC sur http://192.168.56.102:6080/vnc.html avec l'avertissement Non sécurisé](images/06-novnc-acces-direct.png)
*Figure 6 : Page noVNC sur `http://192.168.56.102:6080/vnc.html` (avertissement « Non sécurisé » et bouton Connecter).*

![Fenêtre d'authentification noVNC demandant le mot de passe VNC](images/07-novnc-mot-de-passe.png)
*Figure 7 : Écran d'authentification noVNC (saisie du mot de passe VNC).*

![Bureau XFCE affiché dans le navigateur en connexion directe](images/08-bureau-xfce-direct.png)
*Figure 8 : Bureau XFCE affiché dans le navigateur en connexion directe sur `192.168.56.102:6080`.*

---

## 5. Étape 5 : Sécurisation de l'accès noVNC via un tunnel SSH

En l'absence de certificat SSL/TLS configuré sur Websockify, l'accès direct sur le port `6080` expose le flux graphique aux interceptions réseau. Pour pallier cette vulnérabilité, nous avons mis en place une redirection de port local SSH depuis un terminal PowerShell sous Windows.

**1. Création du tunnel chiffré**

```powershell
ssh -L 6080:localhost:6080 tpuser@192.168.56.102
```

Tout le trafic envoyé vers le port local `6080` du poste Windows est encapsulé et chiffré jusqu'au port `6080` de la machine virtuelle Ubuntu.

![Commande ssh -L 6080:localhost:6080 tpuser@192.168.56.102 dans PowerShell et ouverture de la session](images/09-tunnel-ssh-6080.png)
*Figure 9 : Tunnel SSH `ssh -L 6080:localhost:6080 tpuser@192.168.56.102` établi depuis PowerShell.*

**2. Connexion via l'interface locale**

Ouverture de l'URL `http://localhost:6080/vnc.html` dans le navigateur client, puis authentification VNC.

![Page noVNC sur http://localhost:6080/vnc.html](images/10-novnc-localhost.png)
*Figure 10 : Connexion sur `http://localhost:6080/vnc.html` à travers le tunnel.*

![Bureau XFCE actif via le tunnel chiffré sur localhost:6080](images/11-bureau-xfce-tunnel.png)
*Figure 11 : Bureau XFCE actif via le tunnel SSH chiffré.*

---

## 6. Réponses aux questions de réflexion et synthèse comparative

| Critère | Client VNC lourd (TigerVNC Viewer) | Client web (noVNC + Websockify) |
|---|---|---|
| **Déploiement client** | Nécessite l'installation préalable d'un logiciel natif sur chaque poste d'administration. | Approche « zéro-client » : accessible immédiatement depuis n'importe quel navigateur HTML5. |
| **Protocole & port** | Protocole RFB direct sur TCP `5902`. | HTTP/WebSockets sur TCP `6080`, relayé vers RFB `5902` via `websockify`. |
| **Performances** | Latence minimale et bande passante optimisée grâce au décodage natif. | Légère surcharge liée à l'encapsulation WebSocket et au rendu JavaScript/Canvas. |
| **Sécurisation** | Tunnel SSH (`-L 5902:localhost:5902`) ou extension TLS intégrée (`TLSVnc`). | Tunnel SSH (`-L 6080:localhost:6080`) ou activation de HTTPS/WSS via certificat TLS (`self.pem`). |

### Synthèse sur l'utilité de Websockify

Websockify joue le rôle de **passerelle de traduction protocolaire** indispensable entre le monde du Web et le protocole VNC. Pour des raisons de sécurité, les navigateurs web interdisent aux pages JavaScript d'ouvrir des connexions sockets TCP brutes ; Websockify encapsule donc le flux binaire VNC dans des trames WebSockets standardisées.

### Questions de réflexion

**1. Quelle est l’utilité de Websockify dans l’architecture de noVNC ?**

Websockify sert de traducteur (passerelle) entre le navigateur web et le serveur VNC. Comme un navigateur web ne peut pas communiquer directement avec un serveur VNC classique (qui utilise des sockets TCP brutes sur le port 5902), Websockify récupère les requêtes WebSockets envoyées par le navigateur (port 6080) et les convertit en trafic VNC compréhensible par TigerVNC, et inversement.

**2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

* **Support d'exécution :** noVNC est une application web (HTML5 / JavaScript) qui s'exécute directement dans un navigateur, alors que les clients VNC standards (TigerVNC, RealVNC) sont des logiciels lourds installés sur le système d'exploitation.
* **Protocole réseau :** noVNC fait transiter le flux VNC à l'intérieur de WebSockets (HTTP/HTTPS), tandis que les clients natifs utilisent directement le protocole RFB sur des connexions TCP brutes.
* **Architecture :** noVNC nécessite un composant intermédiaire côté serveur (Websockify), alors qu'un client VNC standard se connecte directement au serveur VNC.

**3. Quels sont les avantages et inconvénients de l’utilisation de noVNC par rapport à une application VNC native ?**

* **Avantages :** Aucune installation n'est nécessaire sur le poste client (« zéro-client »), l'accès est possible depuis n'importe quel appareil équipé d'un navigateur moderne (PC, tablette, téléphone) et les ports web traversent plus facilement les pare-feu d'entreprise.
* **Inconvénients :** L'affichage est légèrement moins fluide (latence plus élevée due à la double encapsulation et au rendu JavaScript), la mise en place côté serveur demande un service supplémentaire (Websockify + chiffrement SSL ou tunnel SSH), et certains raccourcis clavier système sont interceptés par le navigateur (comme Ctrl+W ou Alt+Tab).
