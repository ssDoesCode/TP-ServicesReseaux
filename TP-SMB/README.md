# TP — Partage de ressources en environnement hétérogène (SMB/CIFS et Samba)

| | |
|---|---|
| **Établissement** | École Supérieure Polytechnique (ESP) — Université Cheikh Anta Diop (UCAD) |
| **Formation** | Licence 3 Génie Logiciel et Systèmes d'Information (GLSI) — 2026-2027 |
| **Enseignant** | Dr Kéba GUEYE |
| **Étudiante** | Seynabou Sow |
| **Environnement** | Machine physique Windows 11 (`SNB-SW`) + VM Ubuntu 26.04 (`seynUX`) |

---

## Table des matières

1. [Configuration du serveur SMB sous Windows 11](#1-configuration-du-serveur-smb-sous-windows-11)
2. [Accès au partage Windows depuis Ubuntu (smbclient et mount.cifs)](#2-accès-au-partage-windows-depuis-ubuntu-smbclient-et-mountcifs)
3. [Partage Linux vers Windows : serveur Samba (smbd)](#3-partage-linux-vers-windows--serveur-samba-smbd)
4. [Réponses aux questions du cours](#4-réponses-aux-questions-du-cours)

---

## 1. Configuration du serveur SMB sous Windows 11

### 1.1 Profil réseau et passage en mode Privé

Par défaut, Windows classe le réseau Wi-Fi de l'école (`Etudiant_ESP`) en profil **Public**, ce qui bloque le partage de fichiers. Nous avons vérifié le profil puis basculé l'interface Wi-Fi en **Private**.

```powershell
Get-NetConnectionProfile
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
```

![Profil réseau initial Public](images/01-profil-reseau-public.png)

*Profil réseau initial : Public.*

![Passage du profil Wi-Fi en Private](images/02-profil-reseau-prive.png)

*Passage du profil Wi-Fi en Private.*

### 1.2 Vérification et désactivation de SMBv1

Le protocole SMB 1.0 (CIFS) étant obsolète et vulnérable (EternalBlue / WannaCry), nous vérifions qu'il est bien désactivé et que SMB 2/3 (`EnableSMB2Protocol`) est actif.

```powershell
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol | Select-Object FeatureName, State
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

![SMB1Protocol Disabled](images/03-smb1-desactive.png)

*`SMB1Protocol` : Disabled.*

![EnableSMB1Protocol False / EnableSMB2Protocol True](images/04-smb-server-configuration.png)

*`EnableSMB1Protocol` : False / `EnableSMB2Protocol` : True.*

### 1.3 Création du dossier et du partage `Projets`

Nous créons le répertoire `C:\Partages\Projets`, puis nous le publions avec `New-SmbShare` en activant `-FolderEnumerationMode AccessBased` pour masquer aux utilisateurs les fichiers auxquels ils n'ont pas accès.

```powershell
New-Item -Path "C:\Partages\Projets" -ItemType Directory

New-SmbShare -Name "Projets" -Path "C:\Partages\Projets" `
  -Description "Partage TP L3 GLSI" `
  -FullAccess "$env:COMPUTERNAME\$env:USERNAME" `
  -FolderEnumerationMode AccessBased

Get-SmbShare
Get-SmbShareAccess -Name "Projets"
```

![Création du dossier C:\Partages\Projets](images/05-creation-dossier-projets.png)

*Création du dossier `C:\Partages\Projets`.*

![Création du partage Projets](images/06-creation-partage-projets.png)

*Création du partage `Projets`.*

![Inventaire Get-SmbShare](images/07-get-smbshare.png)

*Inventaire des partages avec `Get-SmbShare`.*

![Permissions initiales Get-SmbShareAccess](images/08-get-smbshareaccess.png)

*Permissions initiales avec `Get-SmbShareAccess`.*

### 1.4 Gestion des groupes et utilisateurs locaux Windows

Nous créons le groupe `GRP_Etudiants`, puis les comptes locaux `Seynabou` et `Sow` (chacun avec un mot de passe défini à la création), et nous les ajoutons au groupe.

```powershell
New-LocalGroup -Name "GRP_Etudiants" -Description "Etudiants L3 GLSI-A acces au partage Projets"
Get-LocalGroup

$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "Seynabou" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"
New-LocalUser -Name "Sow" -Password $password -FullName "Etudiant L3 GLSI"

Add-LocalGroupMember -Group "GRP_Etudiants" -Member "Seynabou", "Sow"
Get-LocalGroupMember -Group "GRP_Etudiants"
net user Seynabou
```

![Création du groupe GRP_Etudiants](images/09-creation-groupe-grp-etudiants.png)

*Création du groupe `GRP_Etudiants`.*

![Liste des groupes locaux](images/10-get-localgroup.png)

*Liste des groupes locaux.*

![Saisie du mot de passe masquée](images/11-mot-de-passe-masque.png)

*Saisie du mot de passe avec `Read-Host -AsSecureString` : les caractères sont masqués.*

![Création de l'utilisateur Seynabou](images/12-creation-utilisateur-seynabou.png)

*Création de l'utilisateur `Seynabou`.*

![Création de l'utilisateur Sow](images/13-creation-utilisateur-sow.png)

*Création de l'utilisateur `Sow`.*

![Ajout des membres au groupe GRP_Etudiants](images/14-ajout-membres-groupe.png)

*Ajout des membres au groupe `GRP_Etudiants`.*

![Détails du compte net user Seynabou](images/15-net-user-seynabou.png)

*Détails du compte avec `net user Seynabou`.*

### 1.5 Droits de partage et premier test de connectivité (en classe)

Nous accordons le droit **Change** (Modification) au groupe `SNB-SW\GRP_Etudiants` sur le partage `Projets`, puis nous testons l'accessibilité du port TCP 445 depuis Ubuntu.

```powershell
Grant-SmbShareAccess -Name "Projets" -AccountName "SNB-SW\GRP_Etudiants" -AccessRight Change -Force
```

![Grant-SmbShareAccess pour GRP_Etudiants](images/16-grant-smbshareaccess.png)

*`Grant-SmbShareAccess` pour `GRP_Etudiants`.*

![Relevé IPv4 Windows 192.168.32.1](images/17-ipconfig-windows.png)

*Relevé de l'adresse IPv4 Windows : `192.168.32.1`.*

```bash
nc -zv 192.168.32.1 445
```

![Test netcat sur le port 445](images/18-nc-port-445.png)

*Test `nc -zv 192.168.32.1 445` depuis Ubuntu : connexion réussie.*

> **Note de transition (changement d'environnement réseau)**
>
> La première partie de ce TP (configuration du profil réseau Windows, désactivation de SMBv1, création du partage `Projets`, du groupe `GRP_Etudiants` et des utilisateurs locaux `Seynabou` / `Sow`) a été réalisée en séance sur le réseau Wi-Fi de l'école (`Etudiant_ESP`), avec l'adresse IPv4 Windows `192.168.32.1`.
>
> La suite des manipulations (tests clients depuis Ubuntu, montage sécurisé `cifs` et mise en place du serveur Samba) a été poursuivie sur un autre réseau. L'ensemble de la configuration Windows étant persistante, aucune étape précédente n'a été refaite ; seules deux vérifications ont été effectuées avant de poursuivre :
>
> 1. Passage du nouveau réseau Wi-Fi en profil Privé (`Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private`).
> 2. Passage de la carte `enp0s8` de la VM Ubuntu (`seynUX`) en **Accès par pont (Bridged)** et relevé des nouvelles adresses IPv4 du sous-réseau `192.168.1.0/24` : Windows `192.168.1.189` et Ubuntu `192.168.1.196`.

---

## 2. Accès au partage Windows depuis Ubuntu (smbclient et mount.cifs)

### 2.1 Vérification du port 445 et connexion avec smbclient

Depuis `seynUX`, nous vérifions le port 445 et les dialectes SMB exposés par Windows (`192.168.1.189`), puis nous listons les partages et ouvrons une session interactive en imposant SMB3.

```bash
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.189
smbclient -L //192.168.1.189 -U Seynabou -W SNB-SW
smbclient //192.168.1.189/Projets -U Seynabou -W SNB-SW -m SMB3
```

![Vérification réseau du 30/12 avec nmap](images/19-nmap-smb-protocols.png)

*Vérification / reprise réseau du 30/12 : port 445 ouvert, dialectes SMB 2.0.2 à 3.1.1.*

![Liste des partages et connexion smbclient SMB3](images/20-smbclient-liste-et-connexion.png)

*Liste des partages et connexion `smbclient` en SMB3.*

### 2.2 Montage sécurisé (cifs-utils) et test d'écriture

Pour éviter d'exposer le mot de passe dans l'historique ou dans `/etc/fstab`, les identifiants sont stockés dans `/root/.smbcred-win` avec des droits stricts (`600`), puis le partage est monté sur `/mnt/partage_win` en `vers=3.1.1`.

Contenu du fichier d'identifiants :

```ini
username=Seynabou
password=<mot_de_passe>
domain=SNB-SW
```

> 🔒 Le mot de passe est masqué dans la capture ci-dessous : un fichier d'identifiants réel ne doit jamais être publié.

![Fichier credentials /root/.smbcred-win](images/21-fichier-credentials.png)

```bash
sudo nano /root/.smbcred-win        # saisie des identifiants ci-dessus
sudo mkdir -p /mnt/partage_win
sudo chown root:root /root/.smbcred-win
sudo chmod 600 /root/.smbcred-win

sudo mount -t cifs //192.168.1.189/Projets /mnt/partage_win \
  -o credentials=/root/.smbcred-win,vers=3.1.1,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775

echo "Test depuis Linux" > /mnt/partage_win/test-linux.txt
ls -l /mnt/partage_win/
```

![Droits du fichier credentials](images/22-droits-credentials.png)

*Droits du fichier d'identifiants : `-rw-------` (root:root).*

![Montage CIFS et vérification](images/23-montage-cifs.png)

*Montage CIFS vérifié avec `mount | grep cifs` : `vers=3.1.1`.*

![Création et vérification de test-linux.txt](images/24-test-ecriture-linux.png)

*Création et vérification de `test-linux.txt` depuis Linux.*

---

## 3. Partage Linux vers Windows : serveur Samba (`smbd`)

### 3.1 Groupe `glsi`, utilisateur Samba et dossier partagé

Nous créons le groupe Linux `glsi`, l'utilisateur `seynabou_smb` sans shell (`/usr/sbin/nologin`), son mot de passe dans la base `tdbsam` (`smbpasswd -a`), et le répertoire `/srv/samba/partage` avec le bit `setgid` (`2770`).

```bash
sudo groupadd -f glsi
sudo useradd -M -s /usr/sbin/nologin -G glsi seynabou_smb
sudo smbpasswd -a seynabou_smb
sudo mkdir -p /srv/samba/partage
sudo chown root:glsi /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
ls -ld /srv/samba/partage
```

![Installation et état du service Samba](images/25-samba-version-service.png)

*Installation / état du service Samba (`smbd -V`, service actif).*

![Création du groupe glsi et de l'utilisateur seynabou_smb](images/26-groupe-glsi-utilisateur-samba.png)

*Création du groupe `glsi` et de l'utilisateur `seynabou_smb`.*

![Création et droits 2770 de /srv/samba/partage](images/27-dossier-partage-2770.png)

*Création et droits `2770` de `/srv/samba/partage`.*

### 3.2 Configuration de `/etc/samba/smb.conf` et validation

Le serveur est configuré en mode `standalone server`, sans accès invité (`map to guest = Never`), avec `server min protocol = SMB2_10` et le partage `[partage]` réservé au groupe `@glsi` (`force group = glsi`).

```ini
[global]
   workgroup = WORKGROUP
   server string = Serveur Samba L3 GLSI
   server role = standalone server
   security = user
   map to guest = Never
   server min protocol = SMB2_10
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes

[partage]
   comment = Partage Linux pour postes Windows
   path = /srv/samba/partage
   browseable = yes
   read only = no
   valid users = @glsi
   force group = glsi
   create mask = 0660
   directory mask = 02770
```

![Édition de /etc/samba/smb.conf](images/28-smb-conf.png)

*Édition de `/etc/samba/smb.conf`.*

```bash
testparm -s
sudo systemctl restart smbd
```

![Validation testparm et redémarrage smbd](images/29-testparm-restart-smbd.png)

*Validation avec `testparm -s` (rôle `ROLE_STANDALONE`) et redémarrage de `smbd`.*

### 3.3 Ouverture du pare-feu UFW (durcissement au LAN)

Le pare-feu `ufw` d'Ubuntu bloquait initialement les connexions SMB entrantes depuis Windows (erreur système 67). Nous autorisons uniquement le sous-réseau local `192.168.1.0/24` à accéder à l'application Samba.

```bash
sudo ufw allow from 192.168.1.0/24 to any app Samba
sudo ufw reload
sudo ufw status
```

![Règle pare-feu UFW Samba autorisée sur 192.168.1.0/24](images/30-ufw-samba.png)

*Règle UFW `Samba` autorisée uniquement depuis `192.168.1.0/24`.*

### 3.4 Connexion depuis Windows et vérifications finales

Depuis PowerShell Windows, nous montons le partage Linux sur le lecteur `S:`, créons le fichier `depuis-windows.txt`, puis vérifions la version SMB négociée (`3.1.1`) et les droits côté Ubuntu.

```powershell
net use S: "\\192.168.1.196\partage" /user:seynabou_smb *
Set-Content -Path S:\depuis-windows.txt -Value "Cree depuis Windows"
Get-ChildItem S:\
Get-SmbConnection | Format-Table ServerName, ShareName, Dialect, Signed, Encrypted
```

![Montage réussi net use S:](images/31-net-use-s.png)

*Montage réussi avec `net use S:`.*

![Création de depuis-windows.txt et Get-SmbConnection en 3.1.1](images/32-depuis-windows-smbconnection.png)

*Création de `depuis-windows.txt` et `Get-SmbConnection` : dialecte `3.1.1`.*

```bash
sudo ls -l /srv/samba/partage/
sudo smbstatus
```

![Vérification côté Ubuntu : ls -l et smbstatus](images/33-verification-ubuntu-smbstatus.png)

*Côté Ubuntu : le fichier appartient à `seynabou_smb:glsi` avec les droits `-rw-rw----`. `smbstatus` n'affiche aucune session ni aucun fichier verrouillé à cet instant : la connexion n'était plus active au moment de la capture.*

---

## 4. Réponses aux questions du cours

### Q1. Pourquoi un même poste peut-il être à la fois client et serveur SMB ? Citez les composants sous Windows et sous Linux.

Le protocole SMB fonctionne selon un modèle client-serveur : un même système peut exécuter simultanément le service serveur (qui expose ses dossiers locaux) et le composant client (qui se connecte aux dossiers d'un autre poste).

| Système | Serveur | Client |
|---|---|---|
| **Windows** | Service `LanmanServer` (Server) | Service `LanmanWorkstation` (Workstation / redirecteur SMB) |
| **Linux** | Démon `smbd` (paquet `samba`) | Outil `smbclient` (espace utilisateur) et module noyau `cifs.ko` (utilisé par `mount -t cifs` via `cifs-utils`) |

### Q2. Que montre `Get-SmbShareAccess -Name Projets` ? Pourquoi `-FolderEnumerationMode AccessBased` améliore-t-il la confidentialité ?

- `Get-SmbShareAccess -Name Projets` affiche la liste des **permissions de partage** : comptes ou groupes autorisés, type `Allow`/`Deny` et niveau d'accès (`Read`, `Change`, `Full`).
- L'option `-FolderEnumerationMode AccessBased` active l'**énumération basée sur l'accès (ABE)** : un utilisateur ne voit dans le partage que les dossiers et fichiers sur lesquels il possède au moins un droit de lecture. Cela empêche la découverte de noms de dossiers ou de fichiers confidentiels par les utilisateurs non autorisés.

### Q3. La connexion réussit mais l'écriture est refusée, alors que le partage accorde « Modifier » au groupe. Quel est le second niveau de permission qui bloque ?

Il s'agit des **permissions NTFS** (système de fichiers local). Lors d'un accès réseau sous Windows, l'accès effectif est toujours l'**intersection la plus restrictive** entre les permissions de partage et les permissions NTFS. Si NTFS n'accorde que la lecture au groupe `GRP_Etudiants`, l'écriture est bloquée tant qu'on n'ajoute pas le droit de modification via `icacls` (ou l'onglet Sécurité).

### Q4. Pourquoi le fichier `depuis-windows.txt` appartient-il au groupe `glsi` et non au groupe principal de l'utilisateur ? Que se passerait-il sans `force group` ni bit `setgid` si un second utilisateur voulait le modifier ?

- Le fichier appartient au groupe `glsi` grâce à deux mécanismes combinés : le **bit `setgid`** (le `2` dans `chmod 2770 /srv/samba/partage`), qui fait hériter aux nouveaux fichiers le groupe du dossier parent, et la directive **`force group = glsi`** dans `/etc/samba/smb.conf`.
- Sans ces deux réglages, tout fichier créé par `seynabou_smb` appartiendrait à son groupe principal personnel. Un second utilisateur membre du groupe `glsi` ne pourrait alors pas le modifier (refus d'accès), ce qui empêcherait le travail collaboratif.

---

*ESP / UCAD — L3 GLSI | TP Partage SMB/CIFS et Samba — Seynabou Sow*
