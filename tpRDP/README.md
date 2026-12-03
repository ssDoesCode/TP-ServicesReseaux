# Compte Rendu de TP : Configuration et Utilisation de Remote Desktop Protocol (RDP)

**Administration graphique distante entre un hôte Windows 11 Professionnel et un client/VM Ubuntu Linux**

| | |
|---|---|
| **Établissement** | DGI – École Supérieure Polytechnique (ESP) / UCAD |
| **Formation** | Licence 3 – Génie Logiciel et Systèmes d'Information (L3 GLSI) |
| **Année académique** | 2026 – 2027 |
| **Module** | Services Réseaux Avancés |
| **Professeur** | Dr. GUEYE |
| **Réalisé par** | Seynabou SOW |

---

## Table des matières

1. [Objectif et architecture expérimentale](#1-objectif-et-architecture-expérimentale)
2. [Partie 1 : Activation du Bureau à distance sur le serveur Windows](#2-partie-1--activation-du-bureau-à-distance-sur-le-serveur-windows)
3. [Partie 2 : Exploration du client RDP natif sous Windows (mstsc)](#3-partie-2--exploration-du-client-rdp-natif-sous-windows-mstsc)
4. [Partie 3 : Connexion au serveur Windows depuis le client Linux (Remmina)](#4-partie-3--connexion-au-serveur-windows-depuis-le-client-linux-remmina)
5. [Partie 4 : Activation du serveur VRDP sous VirtualBox](#5-partie-4--activation-du-serveur-vrdp-sous-virtualbox)
6. [Conclusion](#conclusion)

---

## 1. Objectif et architecture expérimentale

L'objectif de ce travail pratique est de déployer, sécuriser et exploiter le protocole propriétaire **RDP (Remote Desktop Protocol)** sur le port TCP **3389** (ainsi que sur un port dédié **3390** pour la virtualisation) afin de prendre le contrôle graphique complet d'un système distant.

L'environnement de test s'appuie sur un réseau privé virtuel **Host-Only** reliant :

| Machine | Rôle | Nom | Adresse IPv4 |
|---|---|---|---|
| Poste physique | Hôte Windows 11 Professionnel | `SNB-SW` | `192.168.56.1` |
| Machine virtuelle | Invité Ubuntu Linux (Oracle VM VirtualBox) | `seynUX` | `192.168.56.102` |

---

## 2. Partie 1 : Activation du Bureau à distance sur le serveur Windows

L'activation du service serveur RDP natif de Microsoft nécessite une **édition professionnelle ou entreprise** du système d'exploitation.

### 2.1 Vérification de l'édition Windows

Dans **Paramètres > Système > Informations système**, nous avons confirmé que le poste exécute **Windows 11 Professionnel**, édition compatible avec le rôle serveur RDP.

![Édition Windows 11 Professionnel](images/01-edition-windows11-pro.png)

### 2.2 Activation du service et relevé réseau

Dans **Paramètres > Système > Bureau à distance**, l'interrupteur a été basculé sur **Activé**.

L'exécution de `ipconfig` a permis d'identifier l'adresse IPv4 de l'interface virtuelle Host-Only (*Carte Ethernet Ethernet 2*) : **`192.168.56.1`**.

```cmd
C:\Users\USER> ipconfig
```

![Résultat de ipconfig](images/02-ipconfig.png)

### 2.3 Vérification du pare-feu Windows Defender

Nous avons contrôlé dans les règles d'applications autorisées que **Bureau à distance** et **Bureau à distance (WebSocket)** sont bien autorisés pour le trafic entrant.

---

## 3. Partie 2 : Exploration du client RDP natif sous Windows (`mstsc`)

Sur l'environnement Windows, l'utilitaire natif **Connexion Bureau à distance** (lancé via la commande `mstsc`) permet d'initier une session RDP vers un serveur distant.

L'ouverture du panneau **Afficher les options** met en évidence les onglets de paramétrage fin de la session :

| Onglet | Rôle |
|---|---|
| **Général** | Adresse IP / port et identifiants |
| **Affichage** | Résolution et profondeur des couleurs |
| **Ressources locales** | Redirection du presse-papiers, de l'audio et des lecteurs disques |
| **Expérience** | Optimisation selon la bande passante |

![Interface de Connexion Bureau à distance (mstsc)](images/03-mstsc-options.png)

---

## 4. Partie 3 : Connexion au serveur Windows depuis le client Linux (Remmina)

### 4.1 Installation de Remmina

Depuis la machine virtuelle Ubuntu, nous avons installé le client multi-protocole **Remmina** et son greffon RDP :

```bash
sudo apt install remmina remmina-plugin-rdp -y
```

![Installation de remmina-plugin-rdp](images/04-install-remmina.png)

Au premier lancement, la liste des connexions de Remmina est vide :

![Fenêtre d'accueil de Remmina](images/05-remmina-accueil.png)

### 4.2 Création du profil de connexion

Nous avons créé le profil **`Windows-Hote`** pointant vers `192.168.56.1` avec le compte local `rdpuser` :

| Paramètre | Valeur |
|---|---|
| Nom | `Windows-Hote` |
| Protocole | RDP — Remote Desktop Protocol |
| Serveur | `192.168.56.1` |
| Nom d'utilisateur | `rdpuser` |

![Profil de connexion Remmina](images/06-remmina-profil.png)

### 4.3 Gestion de l'authentification (code PIN vs compte local) et session unique

Lors des essais de connexion, deux comportements caractéristiques de Windows 11 Professionnel ont été mis en évidence et résolus :

- **Rejet du code PIN Windows Hello** : l'authentification réseau RDP (**NLA**) ne supporte pas les codes PIN locaux liés à la puce TPM matérielle. Nous avons donc créé un **compte local dédié (`rdpuser`)** et ajouté ce compte au groupe **Utilisateurs du Bureau à distance** pour établir la liaison.
- **Politique de session graphique unique** : contrairement à Windows Server, Windows 11 Professionnel n'autorise qu'**une seule session graphique active à la fois**. Dès que Remmina ouvre la session de `rdpuser`, Windows verrouille automatiquement la session physique locale de l'hôte afin de basculer l'affichage complet vers le client Linux (et inversement lors du déverrouillage local).

### 4.4 Résultat

Le bureau Windows 11 s'affiche dans Remmina sous Ubuntu XFCE :

![Bureau Windows 11 affiché dans Remmina](images/07-bureau-windows-dans-remmina.png)

---

## 5. Partie 4 : Activation du serveur VRDP sous VirtualBox

Afin d'administrer la machine virtuelle Ubuntu directement depuis le client Windows `mstsc` **sans installer de serveur `xrdp`** dans le système invité, nous avons activé le serveur RDP intégré de l'hyperviseur VirtualBox (**VRDP**).

### 5.1 Configuration de l'hyperviseur

Machine virtuelle éteinte, dans **Configuration > Affichage > Bureau à distance** :

| Paramètre | Valeur |
|---|---|
| Activer le serveur | Coché |
| Server Port | `3390` (évite tout conflit avec le port 3389 déjà occupé par le serveur RDP natif de l'hôte Windows) |
| Security Method | `TLS` |
| Authentication Method | `Aucune` |
| Authentication Timeout | `5000` ms |
| Multiple Connections | Décoché |

![Activation du serveur VRDP sur le port 3390](images/08-virtualbox-vrdp.png)

### 5.2 Prise de contrôle depuis Windows

Après redémarrage de la VM, la connexion via `mstsc` sur l'adresse de l'hôte suivie du port dédié (**`192.168.56.1:3390`**) ouvre l'écran complet d'Ubuntu dans la fenêtre Windows.

![Connexion mstsc sur 192.168.56.1:3390](images/09-mstsc-3390.png)

![Bureau complet de la VM Ubuntu affiché dans le client Bureau à distance Windows](images/10-bureau-ubuntu-dans-mstsc.png)

---

## Conclusion

Ce travail pratique a permis de maîtriser le protocole RDP dans deux architectures complémentaires :

1. **L'administration d'un poste Windows Professionnel depuis un client Linux (Remmina)**, en gérant les contraintes d'authentification NLA et de session unique ;
2. **Le déport d'affichage au niveau de l'hyperviseur (VirtualBox VRDP)**, permettant d'administrer une VM Linux directement depuis l'outil natif Windows.

---

*ESP / UCAD – L3 GLSI | Compte Rendu TP RDP (Seynabou SOW)*
