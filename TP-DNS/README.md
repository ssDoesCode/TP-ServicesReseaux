# Compte Rendu de TP — Infrastructure Réseau, DNS (BIND9) & DHCP (Kea)

| | |
|---|---|
| **Étudiante** | Seynabou Sow |
| **Formation** | Licence 3 — Génie Logiciel et Systèmes d'Information (ESP / UCAD) |
| **Module** | Services Réseaux Avancés |
| **Domaine** | `groupe54.lab` |
| **Sous-réseau ZeroTier** | `192.168.54.0/24` |
| **Interface virtuelle ZeroTier** | `ztxoofjbcb` |
| **Date** | Décembre 2026 |

---

## Table des matières

1. [Architecture et plan d'adressage](#1-architecture-et-plan-dadressage)
2. [Partie B : Cache récursif et ACL (BIND9 sur ns1)](#2-partie-b--cache-récursif-et-acl-bind9-sur-ns1)
3. [Parties C & D : Zone directe et zone inverse](#3-parties-c--d--zone-directe-et-zone-inverse)
4. [Partie E : Intégration DHCP Kea](#4-partie-e--intégration-dhcp-kea)
5. [Partie F : Serveur DNS secondaire (ns2) et transfert de zone](#5-partie-f--serveur-dns-secondaire-ns2-et-transfert-de-zone)
6. [Sécurisation de l'infrastructure](#6-sécurisation-de-linfrastructure)

---

## 1. Architecture et plan d'adressage

L'infrastructure repose sur un réseau privé virtuel **ZeroTier** (organisation `DNS-Seynabou-G54`) interconnectant trois machines virtuelles Ubuntu. Les adresses IP fixes ont été assignées manuellement dans ZeroTier Central (*Members > Managed IPs*), en désactivant l'auto-assignation et en saisissant les IP statiques pour chaque nœud.

| Machine / Rôle | Nom DNS | Adresse IP ZeroTier | Device ID ZeroTier | Statut |
| :--- | :--- | :--- | :--- | :--- |
| Serveur DNS primaire (`ns1`) | `ns1.groupe54.lab` | `192.168.54.10` | `74e615c724` | Authorized |
| Serveur DHCP (`dhcp`) | `dhcp.groupe54.lab` | `192.168.54.5` | `74e615c724` | Authorized |
| Serveur Web / SSH / noVNC | `srv-web.groupe54.lab` | `192.168.54.20` | `74e615c724` | Authorized |
| Serveur DNS secondaire (`ns2`) | `ns2.groupe54.lab` | `192.168.54.11` | `e1370162dd` | Authorized |
| Machine cliente (`client1`) | `client1` | `192.168.54.100` (DHCP) | `2d2229cd42` | Authorized |

> Les trois rôles `ns1`, `dhcp` et `srv-web` sont hébergés sur la même machine virtuelle (`seynUX`), d'où le Device ID identique.

![Création de l'organisation et du réseau dans ZeroTier Central](images/01-zerotier-creation-reseau.png)

*Création de l'organisation `DNS-Seynabou-G54` et du réseau dans ZeroTier Central.*

![Sous-réseau IPv4 192.168.54.0/24, auto-assignation désactivée](images/02-zerotier-sous-reseau-ipv4.png)

*Définition du sous-réseau `192.168.54.0/24` avec l'auto-assignation désactivée.*

![Membres du réseau et IP statiques](images/03-zerotier-membres-ip-statiques.png)

*Les trois appareils (`ns1-dhcp-srvweb`, `ns2`, `client1`) sont autorisés et portent leurs IP statiques.*

### Vérification de la connectivité ZeroTier

Après adhésion des trois machines virtuelles au réseau ZeroTier, les identifiants matériels ont été vérifiés via `sudo zerotier-cli info`. La connectivité inter-VM a été validée depuis `seynUX` vers `ns2` (`192.168.54.11`) avec **0 % de perte de paquets**.

```bash
ip -br a && ping -c 3 192.168.54.11
```

![ip -br a et ping vers ns2](images/04-ip-br-a-ping-ns2.png)

---

## 2. Partie B : Cache récursif et ACL (BIND9 sur ns1)

### Installation et configuration

Les paquets BIND9 ont été installés sur `seynUX` (ns1) et `ns2` :

```bash
sudo apt update && sudo apt install -y bind9 bind9-utils dnsutils
```

Une ACL `lan` restreignant l'accès au réseau local (`127.0.0.1` et `192.168.54.0/24`) ainsi que des redirecteurs externes (`8.8.8.8` et `1.1.1.1`) ont été configurés dans `/etc/bind/named.conf.options` sur ns1 :

```bind
acl "lan" {
    127.0.0.1;
    192.168.54.0/24;
};

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.54.10; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    dnssec-validation auto;
};
```

![Configuration de named.conf.options](images/05-named-conf-options.png)

La syntaxe a été validée et le service démarré :

```bash
sudo named-checkconf && sudo systemctl restart named
sudo systemctl status named --no-pager
```

![Statut active (running) de named](images/06-named-status.png)

### Validation du cache récursif et de l'ACL

**Test du cache récursif** : la résolution de `www.ucad.sn` via `192.168.54.10` renvoie l'adresse IP `154.65.39.1` avec un `Query time: 0 msec` (réponse servie directement depuis le cache).

```bash
dig @192.168.54.10 www.ucad.sn
```

![dig www.ucad.sn avec Query time 0 msec](images/07-dig-cache-ucad.png)

**Test du filtrage ACL** : une requête simulée depuis l'interface NAT externe (`10.0.3.15`, hors ACL `lan`) est explicitement rejetée avec le statut `REFUSED`.

```bash
dig @192.168.54.10 -b 10.0.3.15 www.ucad.sn
```

![dig depuis 10.0.3.15 : status REFUSED](images/08-dig-acl-refused.png)

---

## 3. Parties C & D : Zone directe et zone inverse

### Déclaration des zones

Les deux zones primaires ont été déclarées dans `/etc/bind/named.conf.local` sur `seynUX` (ns1) :

```bind
zone "groupe54.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe54.lab";
};

zone "54.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.54";
};
```

![Déclaration des zones dans named.conf.local](images/09-named-conf-local-zones.png)

### Fichiers de zone

**Zone directe** (`/etc/bind/zones/db.groupe54.lab`) : contient les enregistrements SOA, NS, MX, TXT, A (`ns1`, `ns2`, `dhcp`, `srv-web`) et CNAME (`ssh`, `novnc` pointant vers `srv-web`).

![Fichier de zone directe db.groupe54.lab](images/10-db-groupe54-lab.png)

**Zone inverse** (`/etc/bind/zones/db.192.168.54`) : contient les enregistrements PTR associés aux adresses fixes `.10`, `.11`, `.5` et `.20`.

![Fichier de zone inverse db.192.168.54](images/11-db-192-168-54.png)

### Validation syntaxique

```bash
sudo named-checkzone groupe54.lab /etc/bind/zones/db.groupe54.lab
sudo named-checkzone 54.168.192.in-addr.arpa /etc/bind/zones/db.192.168.54
sudo named-checkconf -z && sudo systemctl restart named
```

![named-checkzone OK, serial 2026121701](images/12-named-checkzone.png)

### Tests des enregistrements DNS

Les tests `dig` réalisés depuis ns1 confirment le flag `aa` (réponse autoritaire) pour l'ensemble des enregistrements.

**Enregistrement A** (`srv-web.groupe54.lab`) : résout vers `192.168.54.20`.

![dig A srv-web](images/13-dig-a.png)

**Enregistrement CNAME** (`ssh.groupe54.lab`) : pointe vers `srv-web.groupe54.lab` (`192.168.54.20`).

![dig CNAME ssh](images/14-dig-cname.png)

**Enregistrement MX** (`groupe54.lab`) : priorité 10 vers `srv-web.groupe54.lab`.

![dig MX](images/15-dig-mx.png)

**Enregistrement TXT** (`groupe54.lab`) : `"Infrastructure DNS Groupe 54 - Seynabou Sow - ESP/UCAD"`.

![dig TXT +short](images/16-dig-txt.png)

**Enregistrements NS** (`groupe54.lab`) : `ns1.groupe54.lab.` et `ns2.groupe54.lab.`.

![dig NS +short](images/17-dig-ns.png)

**Enregistrements PTR** (zone inverse) : résolution inverse validée pour `.20`, `.10`, `.11` et `.5`.

![dig -x et boucle sur les IP 10, 11 et 5](images/18-dig-ptr.png)

---

## 4. Partie E : Intégration DHCP Kea

### Configuration et validation de Kea DHCPv4

Le serveur `kea-dhcp4-server` a été configuré dans `/etc/kea/kea-dhcp4.conf` pour écouter sur l'interface ZeroTier `ztxoofjbcb/192.168.54.5`, distribuer la plage `192.168.54.100 - 192.168.54.150` et transmettre les options DNS (`192.168.54.10`, `192.168.54.11`) et le domaine `groupe54.lab`.

```bash
sudo apt install -y kea-dhcp4-server
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.tp-dhcp
```

![Installation de kea-dhcp4-server et sauvegarde](images/19-kea-installation.png)

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ztxoofjbcb/192.168.54.5" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 54,
        "subnet": "192.168.54.0/24",
        "pools": [ { "pool": "192.168.54.100 - 192.168.54.150" } ],
        "option-data": [
          { "name": "domain-name-servers", "data": "192.168.54.10, 192.168.54.11" },
          { "name": "domain-name", "data": "groupe54.lab" },
          { "name": "domain-search", "data": "groupe54.lab" }
        ]
      }
    ]
  }
}
```

![Création de /etc/kea/kea-dhcp4.conf](images/20-kea-dhcp4-conf.png)

En raison des restrictions de droits sur `/etc/kea` (`drwxr-x--- _kea:_kea`), la validation syntaxique a été exécutée sous l'utilisateur `_kea` :

![Droits du répertoire /etc/kea](images/21-kea-droits-etc-kea.png)

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl status kea-dhcp4-server --no-pager
```

![Validation de la configuration sous _kea](images/22-kea-test-syntaxe.png)

![Statut active (running) de kea-dhcp4-server](images/23-kea-status.png)

### Vérification côté serveur et client (`client1`)

Le bail `192.168.54.100` a bien été enregistré pour `client1` dans la base de baux Kea (`/var/lib/kea/kea-leases4.csv`).

```bash
sudo cat /var/lib/kea/kea-leases4.csv
```

![Contenu de kea-leases4.csv](images/24-kea-leases-csv.png)

Sur `client1`, `resolvectl` confirme la prise en compte des serveurs DNS `192.168.54.10` / `192.168.54.11` et du domaine de recherche `groupe54.lab`. Le test de connectivité par nom (`srv-web.groupe54.lab` → `192.168.54.20`) aboutit avec 0 % de perte de paquets.

```bash
resolvectl status ztxoofjbcb
ping -c 3 srv-web.groupe54.lab
```

![resolvectl status et ping vers srv-web sur client1](images/25-client1-resolvectl-ping.png)

---

## 5. Partie F : Serveur DNS secondaire (ns2) et transfert de zone

### Configuration maître/esclave

Sur **ns1** (`seynUX`), `/etc/bind/named.conf.local` a été mis à jour avec `allow-transfer { 192.168.54.11; };` et `also-notify { 192.168.54.11; };` pour chacune des deux zones.

![named.conf.local sur ns1 avec allow-transfer et also-notify](images/26-ns1-allow-transfer.png)

```bash
sudo named-checkconf && sudo systemctl reload named
```

![Validation et rechargement sur ns1](images/27-ns1-reload.png)

Sur **ns2** (`192.168.54.11`), `named.conf.options` reprend l'ACL `lan` avec `listen-on { 127.0.0.1; 192.168.54.11; };`, et les deux zones sont déclarées en `type secondary;` pointant vers `primaries { 192.168.54.10; };` avec stockage dans `/var/cache/bind/`.

![named.conf.options sur ns2](images/28-ns2-options.png)

![named.conf.local sur ns2 (zones secondaires)](images/29-ns2-zones-secondary.png)

![Statut active (running) de named sur ns2](images/30-ns2-status.png)

### Vérification du transfert et tests de résolution sur ns2

Les deux fichiers de zone (`db.groupe54.lab` et `db.192.168.54`) ont été transférés automatiquement dans `/var/cache/bind/` sur ns2.

```bash
ls -la /var/cache/bind/
```

![Fichiers de zone transférés dans /var/cache/bind sur ns2](images/31-ns2-ls-cache-bind.png)

Les requêtes `dig @192.168.54.11` retournent le flag autoritaire `aa`.

![dig srv-web.groupe54.lab sur ns2](images/32-ns2-dig-a.png)

![dig -x 192.168.54.20 sur ns2](images/33-ns2-dig-ptr.png)

### Tolérance aux pannes et propagation automatique (serial)

**Arrêt de ns1** : le service `named` a été stoppé sur `seynUX`.

```bash
sudo systemctl stop named
```

![Arrêt de named sur ns1](images/34-ns1-stop-named.png)

Depuis `client1`, la requête `dig @192.168.54.11 srv-web.groupe54.lab +short` continue de répondre `192.168.54.20`.

![client1 interroge ns2 pendant l'arrêt de ns1](images/35-client1-dig-ns2.png)

`named` a ensuite été relancé sur ns1 :

```bash
sudo systemctl start named
```

![Redémarrage de named sur ns1](images/36-ns1-start-named.png)

**Incrément du serial (`2026121702`)** : l'enregistrement `test-sync IN A 192.168.54.99` a été ajouté à `db.groupe54.lab` sur ns1 avec incrément du serial, puis rechargé avec succès.

```bash
sudo sed -i 's/2026121701/2026121702/' /etc/bind/zones/db.groupe54.lab
echo "test-sync   IN  A   192.168.54.99" | sudo tee -a /etc/bind/zones/db.groupe54.lab
sudo named-checkzone groupe54.lab /etc/bind/zones/db.groupe54.lab && sudo systemctl reload named
```

![Ajout de test-sync et serial 2026121702](images/37-serial-2026121702.png)

<!-- À AJOUTER : capture sur ns2 de `dig @192.168.54.11 test-sync.groupe54.lab +short` affichant 192.168.54.99 -->

---

## 6. Sécurisation de l'infrastructure

### 6.1 Refus d'AXFR non autorisé

Depuis `client1`, une tentative de transfert de zone complet vers ns1 est refusée :

```bash
dig @192.168.54.10 groupe54.lab AXFR
# Résultat : ; Transfer failed.
```

![AXFR refusé : Transfer failed](images/38-axfr-refuse.png)

### 6.2 Authentification des transferts de zone par clé TSIG

Une clé symétrique HMAC-SHA256 (`tsig-g54`) a été générée sur ns1 avec `tsig-keygen`, puis déployée dans `/etc/bind/tsig-g54.key` (droits `root:bind`, `640`) sur ns1 et ns2.

```bash
sudo tsig-keygen -a hmac-sha256 tsig-g54 | sudo tee /etc/bind/tsig-g54.key
sudo chown root:bind /etc/bind/tsig-g54.key
sudo chmod 640 /etc/bind/tsig-g54.key
```

> 🔒 Le secret de la clé est masqué dans les captures ci-dessous : une clé réelle ne doit jamais être publiée.

![Génération de la clé tsig-g54 sur ns1](images/39-tsig-keygen.png)

La clé est ensuite activée dans `/etc/bind/named.conf.local` du primaire (`allow-transfer { key tsig-g54; };`) :

![Configuration TSIG sur ns1](images/40-ns1-tsig-conf.png)

Côté secondaire, la même clé est installée sur ns2 :

![Clé TSIG installée sur ns2](images/41-ns2-cle-tsig.png)

et `primaries { 192.168.54.10 key tsig-g54; };` est configuré dans les zones secondaires. Le transfert sécurisé est vérifié sur ns2 via `rndc retransfer` :

```bash
sudo named-checkconf && sudo systemctl restart named
sudo rndc retransfer groupe54.lab
sudo rndc retransfer 54.168.192.in-addr.arpa
```

![rndc retransfer sur ns2](images/42-ns2-rndc-retransfer.png)

### 6.3 Masquage de la version de BIND9

La directive `version "not disclosed";` a été ajoutée dans `/etc/bind/named.conf.options` sur ns1 afin d'empêcher la divulgation de la version du serveur DNS.

![named.conf.options avec version "not disclosed"](images/43-version-not-disclosed.png)

<!-- À AJOUTER : capture de `dig @192.168.54.10 version.bind chaos txt +short` retournant "not disclosed" -->

### 6.4 Filtrage pare-feu (UFW) et journaux

Le pare-feu UFW a été activé sur ns1 pour autoriser le port 53 (TCP/UDP) exclusivement depuis le sous-réseau `192.168.54.0/24`, tout en maintenant l'accès SSH (`22/tcp`).

```bash
sudo ufw allow from 192.168.54.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.54.0/24 to any port 53 proto tcp
sudo ufw allow ssh
sudo ufw --force enable
sudo ufw status verbose
```

![ufw status verbose : 53/udp et 53/tcp limités à 192.168.54.0/24](images/44-ufw-status.png)

<!-- À AJOUTER : capture de `sudo journalctl -u named -n 20 --no-pager` pour l'analyse des journaux -->

### 6.5 Connexion SSH par nom de domaine

Depuis `client1`, la connexion SSH vers l'alias CNAME `ssh.groupe54.lab` se résout bien vers `192.168.54.20` (`srv-web`) et aboutit à la session Ubuntu distante.

```bash
ssh seynux@ssh.groupe54.lab
```

![Connexion SSH réussie depuis client1](images/45-ssh-client1.png)

---

*ESP / UCAD — L3 GLSI | Compte Rendu TP DNS (BIND9) & DHCP (Kea) — Seynabou Sow*
