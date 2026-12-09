# Compte Rendu de TP : Déploiement d'un Serveur DHCPv4 Moderne avec ISC Kea, MariaDB et API REST

| | |
|---|---|
| **Établissement** | Université Cheikh Anta Diop (UCAD) — École Supérieure Polytechnique (ESP) |
| **Formation** | L3 GLSIA |
| **Étudiante** | Seynabou Sow |
| **Enseignant** | Dr. Gueye |
| **Année** | 2026 |

---

## Table des matières

1. [Architecture et topologie réseau](#1-architecture-et-topologie-réseau)
2. [Mise en place de la base de données des baux (MariaDB)](#2-mise-en-place-de-la-base-de-données-des-baux-mariadb)
3. [Configuration du serveur DHCPv4 Kea et de l'API REST](#3-configuration-du-serveur-dhcpv4-kea-et-de-lapi-rest)
4. [Validation fonctionnelle et supervision](#4-validation-fonctionnelle-et-supervision)
5. [Analyse des incidents techniques résolus](#5-analyse-des-incidents-techniques-résolus)

---

## 1. Architecture et topologie réseau

Ce travail pratique consiste à déployer et administrer une infrastructure d'attribution dynamique d'adresses IPv4 basée sur **ISC Kea**, couplée à un stockage relationnel des baux sous **MariaDB** et supervisée via l'API REST `kea-ctrl-agent`.

L'environnement repose sur deux machines virtuelles Ubuntu hébergées sous Oracle VirtualBox et interconnectées via un réseau interne isolé nommé `intnet` (`192.168.10.0/24`).

| Machine virtuelle | Rôle dans l'architecture | Interfaces réseau | Paramètres IP / MAC |
|---|---|---|---|
| **Ubuntu-Serveur** (`seynUX`) | Serveur DHCPv4 (Kea 3.0.3), SGBD MariaDB, agent API REST | `enp0s3` : réseau interne (`intnet`)<br>`enp0s8` : NAT (accès Internet) | `192.168.10.1/24` (statique)<br>`10.0.3.15/24` (dynamique NAT) |
| **Ubuntu-Client** (`client-dhcp`) | Poste client DHCPv4 | `enp0s3` : réseau interne (`intnet`) | MAC : `08:00:27:1e:2f:63`<br>IP réservée : `192.168.10.50/24` |

### 1.1 Vérification réseau et installation des paquets

Sur Ubuntu-Serveur, l'adresse IP `192.168.10.1/24` est affectée à l'interface `enp0s3` et la connectivité externe est validée via l'interface NAT `enp0s8` avant d'installer `kea-dhcp4-server`, `kea-admin` et `mariadb-server`.

![Figure 1 : Vérification des interfaces réseau (ip -br a) et test de connectivité Internet](images/01-ip-br-a-ping.png)

*Figure 1 : Vérification des interfaces réseau (`ip -br a`) et test de connectivité Internet sur Ubuntu-Serveur.*

```bash
sudo apt install -y kea-dhcp4-server kea-admin mariadb-server
```

![Figure 2 : Installation de Kea et MariaDB](images/02-installation-kea-mariadb.png)

*Figure 2 : Installation du serveur DHCP ISC Kea (v3.0.3), de `kea-admin` et de MariaDB.*

> ⚠️ **Point de vigilance d'exploitation (persistance de l'adresse IP serveur)**
>
> L'adresse IP `192.168.10.1/24` ayant été ajoutée dynamiquement en mémoire via `iproute2`, elle n'est pas conservée après un redémarrage de la machine virtuelle. Avant tout redémarrage du service Kea (`sudo systemctl restart kea-dhcp4-server`), il est impératif de réexécuter la commande suivante sur le serveur :
>
> ```bash
> sudo ip addr add 192.168.10.1/24 dev enp0s3
> ```

---

## 2. Mise en place de la base de données des baux (MariaDB)

Afin de garantir la persistance et la traçabilité des baux DHCP dans un SGBD relationnel, une base de données dédiée est créée et initialisée avec le schéma officiel de Kea.

### 2.1 Création de la base `kea` et autorisation des triggers

Dans l'interpréteur SQL MariaDB, la variable globale `log_bin_trust_function_creators` est activée pour permettre la création des fonctions et déclencheurs du script d'initialisation, suivie de la création de la base `kea` et de l'utilisateur `'kea'@'localhost'`.

```sql
SET GLOBAL log_bin_trust_function_creators = 1;
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passe123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![Figure 3 : Création de la base kea](images/03-mariadb-creation-base-kea.png)

*Figure 3 : Création de la base de données `kea`, de l'utilisateur dédié et attribution des privilèges sous MariaDB.*

### 2.2 Initialisation du schéma SQL et écoute TCP (contournement AppArmor)

L'utilitaire `kea-admin db-init` génère l'ensemble des tables en version de schéma `30.0`.

```bash
sudo kea-admin db-init mysql -u kea -p passe123 -n kea
sudo kea-admin db-version mysql -u kea -p passe123 -n kea
```

![Figure 4 : Initialisation du schéma SQL](images/04-kea-admin-db-init.png)

*Figure 4 : Initialisation des tables SQL et vérification de la version du schéma (30.0) via `kea-admin`.*

Par ailleurs, le profil de sécurité **AppArmor** d'Ubuntu restreignant l'accès direct du démon Kea au socket Unix `/var/run/mysqld/mysqld.sock`, MariaDB est configuré en écoute TCP sur `0.0.0.0:3306` afin de permettre une connexion locale via `127.0.0.1:3306`.

```bash
sudo sed -i 's/^bind-address.*/bind-address = 0.0.0.0/' /etc/mysql/mariadb.conf.d/50-server.cnf
sudo systemctl restart mariadb
sudo ss -tlnp | grep 3306
```

![Figure 5 : Écoute TCP de MariaDB](images/05-mariadb-ecoute-tcp.png)

*Figure 5 : Activation de l'écoute TCP de MariaDB (`0.0.0.0:3306`) et vérification avec `ss -tlnp`.*

---

## 3. Configuration du serveur DHCPv4 Kea et de l'API REST

### 3.1 Identification du poste client et installation de l'agent API

Sur Ubuntu-Client, le nom d'hôte est défini sur `client-dhcp` et l'adresse MAC de l'interface `enp0s3` (`08:00:27:1e:2f:63`) est relevée pour configurer la réservation IP.

```bash
sudo hostnamectl set-hostname client-dhcp
ip -br link
```

![Figure 6 : Nom d'hôte et adresse MAC du client](images/06-hostname-mac-client.png)

*Figure 6 : Configuration du nom d'hôte `client-dhcp` et relevé de l'adresse MAC (`08:00:27:1e:2f:63`).*

Côté serveur, le fichier de configuration d'origine est sauvegardé et le paquet `kea-ctrl-agent` est installé avec définition du mot de passe API.

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
sudo apt install -y kea-ctrl-agent
```

![Figure 7 : Sauvegarde et installation de kea-ctrl-agent](images/07-sauvegarde-conf-ctrl-agent.png)

*Figure 7 : Sauvegarde de la configuration par défaut et installation du paquet `kea-ctrl-agent`.*

![Figure 8 : Assistant debconf de kea-ctrl-agent](images/08-debconf-kea-ctrl-agent.png)

*Figure 8 : Assistant de configuration debconf pour l'authentification de `kea-ctrl-agent` (utilisateur `kea-api`).*

### 3.2 Configuration JSON de Kea (`/etc/kea/kea-dhcp4.conf`)

La configuration JSON active deux bibliothèques d'extension (*hooks*) :

- `libdhcp_mysql.so` : pilote de stockage des baux sous MariaDB, modularisé dans Kea 3.0.3 ;
- `libdhcp_lease_cmds.so` : exposition des commandes de gestion des baux sur le socket Unix `/run/kea/kea4-ctrl-socket`.

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s3" ] },
    "control-socket": { "socket-type": "unix", "socket-name": "/run/kea/kea4-ctrl-socket" },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so" },
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
    "lease-database": {
      "type": "mysql", "name": "kea", "user": "kea", "password": "passe123",
      "host": "127.0.0.1", "port": 3306
    },
    "valid-lifetime": 3600, "renew-timer": 900, "rebind-timer": 1800, "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ],
        "reservations": [
          { "hw-address": "08:00:27:1e:2f:63", "ip-address": "192.168.10.50" }
        ]
      }
    ]
  }
}
```

| Paramètre | Valeur |
|---|---|
| Sous-réseau | `192.168.10.0/24` |
| Plage dynamique (pool) | `192.168.10.100` – `192.168.10.200` |
| Passerelle (routers) | `192.168.10.1` |
| Serveurs DNS | `1.1.1.1`, `8.8.8.8` |
| Domaine | `glsi.local` |
| Durée du bail | 3600 s (renouvellement 900 s, rebind 1800 s) |
| Réservation | MAC `08:00:27:1e:2f:63` → `192.168.10.50` |

![Figure 9 : Édition de kea-dhcp4.conf](images/09-nano-kea-dhcp4-conf.png)

*Figure 9 : Ouverture et édition du fichier de configuration `/etc/kea/kea-dhcp4.conf`.*

Sécurisation des droits, test syntaxique et démarrage des services :

```bash
sudo chown root:_kea /etc/kea/kea-dhcp4.conf
sudo chmod 640 /etc/kea/kea-dhcp4.conf
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl enable --now kea-dhcp4-server kea-ctrl-agent
sudo journalctl -u kea-dhcp4-server -n 20 --no-pager
```

![Figure 10 : Droits, test syntaxique et démarrage](images/10-droits-test-demarrage.png)

*Figure 10 : Sécurisation des droits (`root:_kea`, `640`), test syntaxique (`-t`) et démarrage des services Kea.*

---

## 4. Validation fonctionnelle et supervision

### 4.1 Attribution de l'adresse réservée côté client et persistance MariaDB

Après activation d'un profil DHCP automatique via NetworkManager, le poste client reçoit immédiatement l'adresse réservée `192.168.10.50/24` et le bail est inscrit dans la table `lease4` de MariaDB.

```bash
nmcli con add type ethernet ifname enp0s3 con-name dhcp-tp ipv4.method auto
```

![Figure 11 : Adresse réservée sur le client](images/11-ip-client-192-168-10-50.png)

*Figure 11 : Confirmation de l'attribution de l'adresse réservée `192.168.10.50/24` sur Ubuntu-Client.*

Vérification du bail côté serveur :

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

![Figure 12 : Bail actif dans lease4](images/12-bail-lease4-mariadb.png)

*Figure 12 : Vérification de l'enregistrement du bail actif dans la table `lease4` de MariaDB.*

### 4.2 Trace du cycle DORA et interrogation de l'API REST

Le filtrage du journal système de `kea-dhcp4-server` confirme le déroulement des échanges DHCP (`DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST`, `DHCPACK`) :

```bash
sudo journalctl -u kea-dhcp4-server --no-pager | grep -E "DHCPDISCOVER|DHCPOFFER|DHCPREQUEST|DHCPACK" | tail -n 4
```

![Figure 13 : Journaux DORA](images/13-journal-dora.png)

*Figure 13 : Journaux du service `kea-dhcp4-server` attestant la réception des requêtes et l'envoi des paquets `DHCPACK` vers `192.168.10.50`.*

L'interrogation de l'API REST sur le port `8000` (commande `lease4-get-all`) retourne le bail actif au format JSON :

```json
[
  {
    "arguments": {
      "leases": [
        {
          "client-id": "01:08:00:27:1e:2f:63",
          "cltt": 1796856373,
          "hostname": "client-dhcp",
          "hw-address": "08:00:27:1e:2f:63",
          "ip-address": "192.168.10.50",
          "state": 0,
          "subnet-id": 1,
          "valid-lft": 3600
        }
      ]
    },
    "result": 0,
    "text": "1 IPv4 lease(s) found."
  }
]
```

---

## 5. Analyse des incidents techniques résolus

### 1. Restriction AppArmor sur le socket Unix MariaDB

- **Symptôme** : refus d'accès du processus `kea-dhcp4` au socket local `/var/run/mysqld/mysqld.sock`.
- **Résolution** : configuration de MariaDB en écoute TCP (`bind-address = 0.0.0.0`) et connexion de Kea via l'interface locale `127.0.0.1:3306`.

### 2. Modularisation du pilote MySQL dans ISC Kea 3.0.3

- **Symptôme** : erreur au démarrage `DHCPSRV_UNKNOWN_DB unknown database type: mysql`.
- **Résolution** : chargement explicite de la bibliothèque d'extension `/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so` dans le bloc `hooks-libraries`.

### 3. Absence de profil client DHCP actif sur Ubuntu Desktop

- **Symptôme** : absence d'utilitaire `dhclient` et interface `enp0s3` sans connexion active sous NetworkManager.
- **Résolution** : création et activation d'un profil Ethernet dynamique dédié via `nmcli con add type ethernet ifname enp0s3 con-name dhcp-tp ipv4.method auto`.

---

*ESP / UCAD — L3 GLSIA | TP Administration Réseau (ISC Kea DHCPv4 & MariaDB)*
