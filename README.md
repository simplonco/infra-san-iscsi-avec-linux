---
title: "SAN iSCSI avec Linux"
description: "Mettre en place un SAN iSCSI sur Debian avec tgt et y connecter des clients Windows et Linux"
show_toc: true
---

## Introduction

Dans le monde des infrastructures informatiques, le stockage des données est une composante cruciale pour assurer la disponibilité, la résilience et la performance des services déployés.

À mesure que les entreprises se tournent vers des environnements virtualisés et des infrastructures hautement disponibles, le besoin de solutions de stockage partagées devient essentiel.

Le protocole iSCSI (Internet Small Computer Systems Interface) se présente comme une solution flexible et économique pour répondre à ces besoins, permettant aux administrateurs de créer des environnements de stockage centralisés accessibles sur un réseau IP.

Cette ressource te guidera à travers les concepts et les étapes pratiques nécessaires pour mettre en place un SAN iSCSI sur une machine Debian. Tu découvriras comment configurer un serveur iSCSI, créer des cibles (LUNs) et connecter des machines virtuelles Windows et Linux à ces cibles, transformant ainsi ton infrastructure en un environnement de stockage partagé et résilient.

![](images/san-iscsi-illustration.png)

## 🎯 Objectifs

- ✅ Comprendre les principes fondamentaux du stockage SAN et du protocole iSCSI.
- ✅ Configurer un serveur Linux Debian en tant que SAN iSCSI.
- ✅ Créer des partitions logiques (LUNs) sur un disque et les partager via iSCSI.
- ✅ Connecter des machines virtuelles Windows et Linux aux cibles iSCSI et configurer ces dernières pour une utilisation en production.
- ✅ Appréhender les bénéfices d'une infrastructure de stockage partagée, notamment en termes de flexibilité, de résilience, et de continuité de service.

## 👉 Prérequis

Avant de réaliser cette ressource, assure-toi que tu maîtrises les concepts de gestion du stockage sous Linux.

## 🔏Concept de stockage en entreprise

### Principes et cas de figure

Le stockage des données est l'une des préoccupations importantes des administrateurs systèmes et réseaux.

✨Pourquoi ?  
Parce que toutes les applications et services que tu mets en place dans ton infrastructure ont besoin d'un support pour stocker leurs données.

Tu connais déjà le stockage local, que l'on appelle aussi **DAS (Direct Attached Storage)**.  
Il s'agit simplement d'une forme de stockage où l'espace de stockage est directement connecté à un serveur via une interface comme SATA ou USB.  
Typiquement, un disque dur ou un SSD installé directement dans un ordinateur ou un serveur via une interface comme SATA, SAS ou NVMe est un DAS. Les clés USB connectées aux machines sont aussi un type de stockage DAS.

Ce type de stockage est parfait pour un accès direct et rapide aux données depuis une machine spécifique.

Maintenant, imaginons que tu gères un petit datacenter avec deux hyperviseurs, chacun avec son propre espace de stockage DAS.  
Sur ces hyperviseurs, tu héberges des machines virtuelles (VM) qui utilisent la puissance de calcul de chaque serveur pour fonctionner : la RAM, le processeur, le réseau ... Le stockage de ces VM, c’est-à-dire les fichiers qui représentent leurs disques durs, est directement sur le DAS de chaque hyperviseur.

Tout roule jusqu’au jour où tu dois faire de la maintenance sur l’un des hyperviseurs, ce qui implique un redémarrage de celui-ci.  
Là, problème : si tu redémarres l’hyperviseur, les VM qu’il héberge vont aussi s’arrêter.  
Résultat ? Une indisponibilité des services que ces VM fournissent, et dans beaucoup d’entreprises, c’est quelque chose qu’on veut absolument éviter.

C’est ici qu’intervient l’idée du cluster d'hyperviseurs, et donc, du **stockage partagé**.  
Plutôt que chaque hyperviseur ait son propre stockage local, tu utilises un espace de **stockage partagé accessible par tous les hyperviseurs du cluster**.

Dans cette configuration, les disques des VM ne sont plus sur un DAS local, mais sur un stockage partagé par tes hyperviseurs.  
Quand tu as besoin de migrer une VM d'un hyperviseur à un autre, les disques de la VM restent au même endroit, sur ce stockage partagé. La seule chose qui bouge, c’est la puissance de calcul (opérations du processeur, état de la mémoire ...) qui est simplement « rebranchée » sur l’autre hyperviseur.

**Résultat** : tu as un système flexible, résilient, et hautement disponible, où la migration des VM se fait en un clin d’œil.

En gros, le stockage partagé dans un cluster d’hyperviseurs, c’est une des clés pour éviter les interruptions et garantir que tes services restent disponibles, même en cas de maintenance, de défaillance d'un nœud d'hyperviseur, d'indisponibilité d'un nœud au niveau réseau ...

Qui dit cluster d'hyperviseurs dit aussi :

- [Haute disponibilité - High Availability ou HA](https://fr.wikipedia.org/wiki/Haute_disponibilit%C3%A9)
- [Répartition de charge - Load Balancing](https://fr.wikipedia.org/wiki/R%C3%A9partition_de_charge)
- [Tolérance aux pannes](https://fr.wikipedia.org/wiki/Tol%C3%A9rance_aux_pannes)

Mais il s'agit d'un sujet que nous traiterons ultérieurement ...

### Qu'est-ce qu'un SAN (Storage Area Network) ?

Pour une petite introduction au stockage, tu peux visionner cette vidéo de Cookie Connecté :

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=37Qhsz6qojs)

Un [SAN, ou Storage Area Network](https://fr.wikipedia.org/wiki/R%C3%A9seau_de_stockage_SAN), est une architecture de stockage dédiée qui permet à plusieurs serveurs d'accéder à un ensemble commun de disques durs ou de périphériques de stockage.

Contrairement à un [NAS (Network Attached Storage)](https://fr.wikipedia.org/wiki/Serveur_de_stockage_en_r%C3%A9seau), qui fonctionne principalement au niveau des fichiers, **un SAN opère au niveau des blocs**, ce qui permet des performances optimisées et une gestion granulaire des ressources de stockage.

**Tu peux parcourir cette ressource pour une introduction aux formats de stockage fichier, bloc ou encore objet :**

[https://www.redhat.com/fr/topics/data-storage/file-block-object-storage](https://www.redhat.com/fr/topics/data-storage/file-block-object-storage)
{:.alert-info}

> Dans une grande entreprise où les applications critiques nécessitent un accès rapide et fiable à des volumes de données importants, un SAN peut être utilisé pour **centraliser** et **partager** ces ressources de stockage entre **plusieurs serveurs**.

### Introduction au protocole iSCSI

iSCSI (Internet Small Computer Systems Interface) est un protocole qui permet de transporter des commandes SCSI (utilisées pour accéder aux disques durs) sur un réseau IP.

Avec iSCSI, un serveur (**initiateur**) peut se connecter à un périphérique de stockage distant (**cible ou target**) comme s'il s'agissait d'un disque local.

Dans cet échange en mode client/serveur, l'initiateur est le client, et la cible le serveur.

### Concept de LUN

La notion de **LUN**, qui signifie **Logical Unit Number**, est essentielle dans le monde du stockage en réseau, notamment avec des systèmes comme le SAN.

Un LUN est en fait un **identifiant** qui permet de **repérer une unité logique de stockage au sein d'un ensemble plus large**.

Imagine que tu as un gros espace de stockage partagé sur un SAN, et que tu veux le diviser en plusieurs parties pour les allouer à différents serveurs ou machines virtuelles. **Chaque partie sera un LUN**.

Pour simplifier, pense à un LUN comme à une "partition" que tu crées sur un grand disque dur. Chaque LUN représente une portion spécifique de ce disque, à laquelle un serveur peut accéder comme s'il s'agissait de son propre disque.  
Quand un serveur se connecte à un SAN, il ne voit pas tout l'espace de stockage disponible, mais seulement les LUNs qui lui sont assignés.

Par exemple, si tu as un volume de 500 Go et que tu veux le partager entre deux serveurs, tu pourrais créer deux LUNs : un de 300 Go pour le premier serveur, et un de 200 Go pour le second.  
Chaque serveur verra uniquement son LUN et l'utilisera comme un disque dur local, même s'il s'agit en réalité d'une partie d'un espace de stockage partagé.

Les LUNs permettent donc une gestion fine et flexible du stockage, en donnant à chaque serveur ou VM juste la portion de stockage dont ils ont besoin, tout en gardant le reste sécurisé et isolé.

### Concept de IQN

Le **nom IQN**, qui signifie **iSCSI Qualified Name**, est une sorte d'**adresse unique** utilisée dans les réseaux iSCSI pour **identifier de manière précise chaque LUN, ou "cible", sur le réseau**.

> C'est un peu comme une adresse IP pour un ordinateur, mais dédiée au monde du stockage.

L'IQN est construit selon un format bien défini : il commence généralement par "iqn", suivi d'une date (qui indique l'année et le mois où le domaine a été enregistré), du nom de domaine à l'envers (pour garantir l'unicité), et enfin d'un identifiant unique.

Par exemple, un IQN pourrait ressembler à ceci : `iqn.2024-08.com.example:storage1`

Grâce à cet identifiant unique, les serveurs (initiateurs) peuvent facilement se connecter aux bonnes cibles (LUN) sur le réseau iSCSI sans risque de confusion.

> C'est un élément essentiel pour que l'initiateur sache exactement à quel stockage se connecter, surtout dans des environnements complexes où il y a beaucoup de dispositifs.

### Authentification CHAP

L'authentification **CHAP** (Challenge-Handshake Authentication Protocol) est un **mécanisme de sécurité** utilisé pour **vérifier l'identité d'un client ou d'un initiateur lors d'une connexion**, souvent dans les environnements de stockage comme avec iSCSI.

Le fonctionnement de CHAP est simple mais efficace : lorsqu'un initiateur (par exemple, un serveur qui veut accéder à un volume iSCSI) essaie de se connecter à une cible, le serveur SAN envoie un "challenge" aléatoire au client.  
Le client doit alors répondre à ce challenge en utilisant un mot de passe partagé (que les deux parties connaissent) pour générer une réponse chiffrée.  
Si la réponse est correcte, l'accès est autorisé.

Ce processus se répète périodiquement même après l'établissement de la connexion, pour s'assurer que l'initiateur reste authentifié pendant toute la durée de la session.

CHAP ajoute donc une couche de sécurité essentielle en s'assurant que seules les machines autorisées peuvent accéder aux ressources de stockage critiques.

Dans la démo qui suit, nous n'utiliserons pas l'authentification CHAP afin de simplifier ta compréhension.  
Mais sache qu'en environnement de production, il s'agit d'un élément à configurer pour des raisons évidentes de sécurité.
{:.alert-warning}

---

## 🔬Mise en place d'un SAN iSCSI avec Linux

Dans cette démonstration, nous allons configurer un serveur Linux Debian pour qu'il joue le rôle de SAN iSCSI en utilisant le paquet `tgt`.

L'objectif est de créer deux LUNs (Logical Unit Numbers) sur un disque de 30 Go, chaque LUN étant dédié à une machine, l'une sous Windows et l'autre sous Linux.

Pour suivre cette démonstration, tu peux utiliser des machines virtuelles sur l'environnement de ton choix (VirtualBox, VMware, Proxmox, etc.).

Dans la démonstration, nous utilisons :

- 1 machine Debian 12 pour le SAN iSCSI
  - hostname : san-iscsi
  - @ IP fixe : 10.10.10.98/24
- 1 machine Debian 12 pour le client iSCSI Linux
  - hostname : client-iscsi-deb
  - @ IP via DHCP : 10.10.10.54/24
- 1 machine Windows 11 pour le client iSCSI Windows
  - hostname : client-iscsi-w
  - @ IP via DHCP : 10.10.10.38/24

### Configuration de la machine Linux Debian SAN

#### ETAPE 1 : Installation de Debian et des outils nécessaires

✨ Crée une machine virtuelle Debian avec 2 disques :

- `sda` : disque principal pour le système d'exploitation.
- `sdb` : disque secondaire de 30 Go pour le stockage iSCSI.

✨ Mets à jour le système et installe le paquet `tgt` :

```bash
root@san-iscsi:~# apt update
root@san-iscsi:~# apt install tgt -y
```

✨ Vérifie que tu disposes d'un second disque de 30 Go (sdb) :

```bash
root@san-iscsi:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   20G  0 disk
├─sda1   8:1    0  953M  0 part /boot
├─sda2   8:2    0    1K  0 part
├─sda5   8:5    0  1,9G  0 part [SWAP]
├─sda6   8:6    0   14G  0 part /
├─sda7   8:7    0  953M  0 part /home
└─sda8   8:8    0  1,9G  0 part /var
sdb      8:16   0   30G  0 disk
sr0     11:0    1 1024M  0 rom
```

#### ETAPE 2 : Configuration du disque de 30 Go (sdb)

Nous allons créer une partition de type `Etendue` de 30 Go, puis, dans cette partition, nous créerons 2 partitions logiques de 15 Go chacune.

Ces 2 partitions logiques représenteront chacune un LUN.

**Si tu n'es pas à l'aise avec le partitionnement avec `fdisk`, je t'invite à parcourir ce tutoriel plutôt bien fait :**

[https://www.informatiweb-pro.net/admin-systeme/linux/partitionner-son-disque-dur-avec-fdisk.html](https://www.informatiweb-pro.net/admin-systeme/linux/partitionner-son-disque-dur-avec-fdisk.html)
{:.alert-info}

✨ Lance `fdisk` pour partitionner le disque `sdb` :

```bash
root@san-iscsi:~# fdisk /dev/sdb
```

- tape `n` puis `e` pour créer une partition de type étendue
- Pour le numéro de partition, tu peux laisser la valeur par défaut `1` et appuyer sur `Entrée`
- Pour le premier secteur, laisse aussi la valeur par défaut et appuie sur `Entrée`
- Pour le dernier secteur, laisse aussi la valeur par défaut et appuie sur `Entrée`

```bash
root@san-iscsi:~# fdisk /dev/sdb

Bienvenue dans fdisk (util-linux 2.38.1).
Les modifications resteront en mémoire jusqu'à écriture.
Soyez prudent avant d'utiliser la commande d'écriture.

Le périphérique ne contient pas de table de partitions reconnue.
Created a new DOS (MBR) disklabel with disk identifier 0x6a0b5c28.

Commande (m pour l'aide) : n
Type de partition
   p   primaire (0 primaire, 0 étendue, 4 libre)
   e   étendue (conteneur pour partitions logiques)
Sélectionnez (p par défaut) : e
Numéro de partition (1-4, 1 par défaut) :
Premier secteur (2048-62914559, 2048 par défaut) :
Dernier secteur, +/-secteurs ou +/-taille{K,M,G,T,P} (2048-62914559, 62914559 par défaut) :

Une nouvelle partition 1 de type « Extended » et de taille 30 GiB a été créée.

Commande (m pour l'aide) :
```

✨ Tu peux vérifier les résultats de tes commandes en tapant `p` dans le terminal :

```text
Commande (m pour l'aide) : p
Disque /dev/sdb : 30 GiB, 32212254720 octets, 62914560 secteurs
Modèle de disque : VMware Virtual S
Unités : secteur de 1 × 512 = 512 octets
Taille de secteur (logique / physique) : 512 octets / 512 octets
taille d'E/S (minimale / optimale) : 512 octets / 512 octets
Type d'étiquette de disque : dos
Identifiant de disque : 0x6a0b5c28

Périphérique Amorçage Début      Fin Secteurs Taille Id Type
/dev/sdb1              2048 62914559 62912512    30G  5 Étendue
```

Nous avons créé une partition étendue de 30 Go.  
Maintenant, il nous faut créer les 2 partitions logiques dans cette partition étendue.

✨ Pour créer la première partition de 15 Go, tape `n` (nouvelle partition), laisse par défaut le début du premier secteur, et indique la valeur du dernier secteur à `+15360M`.

La taille peut être indiquée en Ko, en Mo ou en Go, mais doit être précédée du caractère `+`.  
Pour rappel, 1 Go est égal à 1024 Mo. Donc si l'on veut 15 Go, il suffit de renseigner la valeur 15 X 1024 = 15360.

```text
Commande (m pour l'aide) : n
Tout l’espace des partitions primaires est utilisé.
Ajout de la partition logique 5
Premier secteur (4096-62914559, 4096 par défaut) :
Dernier secteur, +/-secteurs ou +/-taille{K,M,G,T,P} (4096-62914559, 62914559 par défaut) : +15360M

Une nouvelle partition 5 de type « Linux » et de taille 15 GiB a été créée.

Commande (m pour l'aide) :
```

✨ Réitère l'opération pour la seconde partition logique, en laissant tout par défaut, afin de prendre l'espace restant de 15 Go :

```text
Commande (m pour l'aide) : n
Tout l’espace des partitions primaires est utilisé.
Ajout de la partition logique 6
Premier secteur (31463424-62914559, 31463424 par défaut) :
Dernier secteur, +/-secteurs ou +/-taille{K,M,G,T,P} (31463424-62914559, 62914559 par défaut) :

Une nouvelle partition 6 de type « Linux » et de taille 15 GiB a été créée.

Commande (m pour l'aide) :
```

✨ Vérifie la configuration en renseignant `p` dans le terminal :

```text
Commande (m pour l'aide) : p
Disque /dev/sdb : 30 GiB, 32212254720 octets, 62914560 secteurs
Modèle de disque : VMware Virtual S
Unités : secteur de 1 × 512 = 512 octets
Taille de secteur (logique / physique) : 512 octets / 512 octets
taille d'E/S (minimale / optimale) : 512 octets / 512 octets
Type d'étiquette de disque : dos
Identifiant de disque : 0x6a0b5c28

Périphérique Amorçage    Début      Fin Secteurs Taille Id Type
/dev/sdb1                 2048 62914559 62912512    30G  5 Étendue
/dev/sdb5                 4096 31461375 31457280    15G 83 Linux
/dev/sdb6             31463424 62914559 31451136    15G 83 Linux
```

✨ Enfin valide en tapant `w`, ce qui permet d'écrire sur le disque la configuration et quitter `fdisk`.

```text
Commande (m pour l'aide) : w
La table de partitions a été altérée.
Appel d'ioctl() pour relire la table de partitions.
Synchronisation des disques.

root@san-iscsi:~#
```

Tant que tu ne valides pas les configurations avec `w`, aucune action n'est gravée sur le disque.
{:.alert-info}

✨ Tu peux vérifier l'état de ton second disque à l'aide de la commande `lsblk` :

```bash
root@san-iscsi:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   20G  0 disk
├─sda1   8:1    0  953M  0 part /boot
├─sda2   8:2    0    1K  0 part
├─sda5   8:5    0  1,9G  0 part [SWAP]
├─sda6   8:6    0   14G  0 part /
├─sda7   8:7    0  953M  0 part /home
└─sda8   8:8    0  1,9G  0 part /var
sdb      8:16   0   30G  0 disk
├─sdb1   8:17   0    1K  0 part
├─sdb5   8:21   0   15G  0 part
└─sdb6   8:22   0   15G  0 part
sr0     11:0    1 1024M  0 rom
```

Tes 2 partitions de 15 Go chacune sont créées (`/dev/sdb5` et `/dev/sdb6`).  
Chacune d'elles sera une cible iSCSI après configuration du paquet `tgt`.  
Note bien le nom qu'elles ont, tu en auras besoin lors de la configuration de `tgt`.

#### ETAPE 3 : Configuration des targets iSCSI

✨ Crée le fichier de configuration de `tgt` pour définir les cibles iSCSI :

```bash
root@san-iscsi:~# nano /etc/tgt/conf.d/iscsi_targets.conf
```

Tu peux nommer le fichier `.conf` comme tu le souhaites, mais c'est quand même pas mal d'utiliser un nom explicite ;)

✨ Ajoute les configurations suivantes pour définir deux cibles iSCSI :

```text
<target iqn.2024-08.labo.example:windows.lun01>
	backing-store /dev/sdb5
	initiator-address ALL
</target>

<target iqn.2024-08.labo.example:linux.lun02>
	backing-store /dev/sdb6
	initiator-address ALL
</target>
```

Remarque que chaque section `target` contient un nom `IQN` unique.

En respectant le format IQN abordé dans la section [Concept de IQN](#concept-de-iqn), tu pourrais déclarer le nom IQN que tu souhaites.

✨ Enregistre le fichier et quitte.

✨ Redémarre le service `tgt` pour prendre en compte les nouvelles configurations, puis active le daemon `tgt` au démarrage de la machine :

```bash
root@san-iscsi:~# systemctl restart tgt
root@san-iscsi:~# systemctl enable tgt.service
Synchronizing state of tgt.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable tgt
```

Si ton service redémarre sans problème, tout est 🆗, sinon, vérifie la syntaxe du fichier `/etc/tgt/conf.d/iscsi_targets.conf`, il doit y avoir une erreur.

✨ Enfin, vérifie ta configuration `tgt` avec la commande `tgtadm` :

```bash
root@san-iscsi:~# tgtadm --mode target --op show

Target 1: iqn.2024-08.labo.example:linux.lun02
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00010000
            SCSI SN: beaf10
            Size: 0 MB, Block size: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: null
            Backing store path: None
            Backing store flags:
        LUN: 1
            Type: disk
            SCSI ID: IET     00010001
            SCSI SN: beaf11
            Size: 16103 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: rdwr
            Backing store path: /dev/sdb6
            Backing store flags:
    Account information:
    ACL information:
        ALL
Target 2: iqn.2024-08.labo.example:windows.lun01
    System information:
        Driver: iscsi
        State: ready
    I_T nexus information:
    LUN information:
        LUN: 0
            Type: controller
            SCSI ID: IET     00020000
            SCSI SN: beaf20
            Size: 0 MB, Block size: 1
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: null
            Backing store path: None
            Backing store flags:
        LUN: 1
            Type: disk
            SCSI ID: IET     00020001
            SCSI SN: beaf21
            Size: 16106 MB, Block size: 512
            Online: Yes
            Removable media: No
            Prevent removal: No
            Readonly: No
            SWP: No
            Thin-provisioning: No
            Backing store type: rdwr
            Backing store path: /dev/sdb5
            Backing store flags:
    Account information:
    ACL information:
        ALL
```

La configuration de ton serveur iSCSI est terminée.

## 🔍 Connexion aux cibles iSCSI depuis les machines virtuelles

### Connexion depuis la machine virtuelle Windows

Windows embarque une fonctionnalité iSCSI par défaut.

Tu trouveras ci-dessous un tutoriel complet pour la connexion d'un initiateur iSCSI à une cible iSCSI sous Windows :

[https://www.it-connect.fr/comment-connecter-une-cible-iscsi-sous-windows/](https://www.it-connect.fr/comment-connecter-une-cible-iscsi-sous-windows/)

✨ Ouvre l'Initiateur iSCSI dans le Panneau de configuration de Windows.

![](images/windows-ouvrir-initiateur-iscsi.png)

![](images/windows-demarrer-service-iscsi.png)

✨ Dans l'onglet `Découverte`, sélectionne `Découvrir un portail` :

![](images/windows-decouvrir-portail.png)

✨ Puis renseigne l'adresse IP de ton serveur iSCSI et valide.

✨ Dans l'onglet `Cibles`, tu retrouves tes 2 LUNs :

![](images/windows-onglet-cibles-luns.png)

✨ Pour se connecter à un LUN, il suffit de le sélectionner et de cliquer sur `Connexion` :

![](images/windows-selection-cible-connexion.png)

![](images/windows-se-connecter-a-la-cible.png)

![](images/windows-cible-connectee.png)

La cible iSCSI est maintenant connectée.

✨ Initialise le disque depuis la gestion des disques, crée une partition, et formate le disque :

![](images/windows-gestion-disques-initialiser.png)

![](images/windows-gestion-disques-partition.png)

![](images/windows-gestion-disques-formatage.png)

![](images/windows-volume-disponible.png)

Ton volume est disponible au niveau du système d'exploitation.

---

### Connexion depuis la machine virtuelle Linux

Utilise le wiki Debian pour comprendre les différentes manipulations réalisées ci-après :

[https://wiki.debian.org/SAN/iSCSI/open-iscsi](https://wiki.debian.org/SAN/iSCSI/open-iscsi)

Tu trouveras sur le site suivant toute une procédure pour réaliser la configuration et la connexion d'un client iSCSI Linux :

[https://www.informatiweb-pro.net/admin-systeme/linux/debian-ubuntu-configurer-un-serveur-et-un-client-iscsi.html](https://www.informatiweb-pro.net/admin-systeme/linux/debian-ubuntu-configurer-un-serveur-et-un-client-iscsi.html)

✨ Installation des outils nécessaires :

```bash
root@client-iscsi-deb:~# apt install open-iscsi -y
```

✨ Pour démarrer le client iSCSI automatiquement, modifie la ligne `node.startup` du fichier `/etc/iscsi/iscsid.conf` :

```bash
root@client-iscsi-deb:~# nano /etc/iscsi/iscsid.conf
```

Change la ligne comme ceci :

```text
node.startup = automatic
```

Enregistre le fichier puis redémarre le service `open-iscsi` :

```bash
root@client-iscsi-deb:~# systemctl restart open-iscsi.service
```

✨ Découverte des cibles iSCSI disponibles sur le serveur iSCSI.  
Cette commande affiche les LUNs accessibles, avec leur IQN : `iscsiadm -m discovery -t sendtargets -p [IP_du_Serveur_SAN]`

```bash
root@client-iscsi-deb:~# iscsiadm -m discovery -t sendtargets -p 10.10.10.98
10.10.10.98:3260,1 iqn.2024-08.labo.example:linux.lun02
10.10.10.98:3260,1 iqn.2024-08.labo.example:windows.lun01
```

✨ Cette commande génère aussi des répertoires et fichiers dans le répertoire `/etc/iscsi/nodes/`.  
Les fichiers `default` indiquent la configuration de chaque IQN découvert :

```bash
root@client-iscsi-deb:~# tree /etc/iscsi/nodes/
/etc/iscsi/nodes/
├── iqn.2024-08.labo.example:linux.lun02
│   └── 10.10.10.98,3260,1
│       └── default
└── iqn.2024-08.labo.example:windows.lun01
    └── 10.10.10.98,3260,1
        └── default

5 directories, 2 files
```

✨ Redémarre le client iSCSI :

```bash
root@client-iscsi-deb:~# systemctl restart open-iscsi.service
```

✨ Le client iSCSI se connecte automatiquement aux LUNs découverts précédemment à l'aide des informations contenues dans le répertoire `/etc/iscsi/nodes` ainsi que des informations déclarées dans le fichier `/etc/iscsi/iscsid.conf` (pour l'authentification par exemple).

On peut le vérifier avec la commande :

```bash
root@client-iscsi-deb:~# iscsiadm -m session
tcp: [1] 10.10.10.98:3260,1 iqn.2024-08.labo.example:windows.lun01 (non-flash)
tcp: [2] 10.10.10.98:3260,1 iqn.2024-08.labo.example:linux.lun02 (non-flash)
```

✨ Comme nous voulons nous connecter uniquement au LUN nommé `iqn.2024-08.labo.example:linux.lun02` et non au LUN `iqn.2024-08.labo.example:windows.lun01`, nous devons nous déconnecter du LUN Windows, et effacer les informations du nœud présentes dans le répertoire `/etc/iscsi/nodes/` :

```bash
root@client-iscsi-deb:~# iscsiadm -m node -T iqn.2024-08.labo.example:windows.lun01 -p 10.10.10.98 -u
Logging out of session [sid: 1, target: iqn.2024-08.labo.example:windows.lun01, portal: 10.10.10.98,3260]
Logout of [sid: 1, target: iqn.2024-08.labo.example:windows.lun01, portal: 10.10.10.98,3260] successful.
```

✨ Nous ne sommes plus connectés au LUN Windows, seulement au LUN Linux :

```bash
root@client-iscsi-deb:~# iscsiadm -m session
tcp: [2] 10.10.10.98:3260,1 iqn.2024-08.labo.example:linux.lun02 (non-flash)
```

✨ On peut supprimer les informations sur le nœud Windows :

```bash
root@client-iscsi-deb:~# iscsiadm -m node -o delete -T iqn.2024-08.labo.example:windows.lun01
```

✨ Et vérifier la prise en compte de cette commande :

```bash
root@client-iscsi-deb:~# tree /etc/iscsi/nodes/
/etc/iscsi/nodes/
└── iqn.2024-08.labo.example:linux.lun02
    └── 10.10.10.98,3260,1
        └── default

3 directories, 1 file
```

✨ Puis redémarre le service :

```bash
root@client-iscsi-deb:~# systemctl restart open-iscsi.service
```

✨ Vérifie que la session iSCSI a été initiée :

```bash
root@client-iscsi-deb:~# iscsiadm --mode session --print=1
Target: iqn.2024-08.labo.example:linux.lun02 (non-flash)
        Current Portal: 10.10.10.98:3260,1
        Persistent Portal: 10.10.10.98:3260,1
                **********
                Interface:
                **********
                Iface Name: default
                Iface Transport: tcp
                Iface Initiatorname: iqn.1993-08.org.debian:01:49eff0cae8af
                Iface IPaddress: 10.10.10.54
                Iface HWaddress: default
                Iface Netdev: default
                SID: 3
                iSCSI Connection State: LOGGED IN
                iSCSI Session State: LOGGED_IN
                Internal iscsid Session State: NO CHANGE
```

✨ Relance la commande précédente en modifiant le niveau de verbosité à `3` afin d'avoir plus d'informations :

```bash
root@client-iscsi-deb:~# iscsiadm --mode session --print=3
iSCSI Transport Class version 2.0-870
version 2.1.8
Target: iqn.2024-08.labo.example:linux.lun02 (non-flash)
...
                ************************
                Attached SCSI devices:
                ************************
                Host Number: 3  State: running
                scsi3 Channel 00 Id 0 Lun: 0
                scsi3 Channel 00 Id 0 Lun: 1
                        Attached scsi disk sdb          State: running
```

La sortie de cette commande t'indique que le partage iSCSI est utilisable comme un disque dur local (section `Attached SCSI devices`), dans notre exemple en tant que disque `/dev/sdb`.
{:.alert-info}

✨ Vérification du disque : le nouveau disque devrait apparaître sous `/dev/sdb`.  
Vérifie avec la commande `lsblk` :

```bash
root@client-iscsi-deb:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   20G  0 disk
├─sda1   8:1    0  953M  0 part /boot
├─sda2   8:2    0    1K  0 part
├─sda5   8:5    0  1,9G  0 part [SWAP]
├─sda6   8:6    0   14G  0 part /
├─sda7   8:7    0  953M  0 part /home
└─sda8   8:8    0  1,9G  0 part /var
sdb      8:16   0   15G  0 disk
```

✨ On va créer une partition primaire sur tout le disque avec `fdisk` :

```bash
root@client-iscsi-deb:~# fdisk /dev/sdb

Bienvenue dans fdisk (util-linux 2.38.1).
Les modifications resteront en mémoire jusqu'à écriture.
Soyez prudent avant d'utiliser la commande d'écriture.

Le périphérique ne contient pas de table de partitions reconnue.
Created a new DOS (MBR) disklabel with disk identifier 0x1cb1dbef.

Commande (m pour l'aide) : n
Type de partition
   p   primaire (0 primaire, 0 étendue, 4 libre)
   e   étendue (conteneur pour partitions logiques)
Sélectionnez (p par défaut) : p
Numéro de partition (1-4, 1 par défaut) :
Premier secteur (2048-31451135, 2048 par défaut) :
Dernier secteur, +/-secteurs ou +/-taille{K,M,G,T,P} (2048-31451135, 31451135 par défaut) :

Une nouvelle partition 1 de type « Linux » et de taille 15 GiB a été créée.

Commande (m pour l'aide) : w
La table de partitions a été altérée.
Appel d'ioctl() pour relire la table de partitions.
Synchronisation des disques.
```

✨ Puis on vérifie avec `lsblk` :

```bash
root@client-iscsi-deb:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   20G  0 disk
├─sda1   8:1    0  953M  0 part /boot
├─sda2   8:2    0    1K  0 part
├─sda5   8:5    0  1,9G  0 part [SWAP]
├─sda6   8:6    0   14G  0 part /
├─sda7   8:7    0  953M  0 part /home
└─sda8   8:8    0  1,9G  0 part /var
sdb      8:16   0   15G  0 disk
└─sdb1   8:17   0   15G  0 part
sr0     11:0    1 1024M  0 rom
```

La partition primaire `/dev/sdb1` de 15 Go est opérationnelle.

✨ On va maintenant formater cette partition, par exemple en système de fichiers `ext4` pour pouvoir l'utiliser :

```bash
root@client-iscsi-deb:~# mkfs.ext4 /dev/sdb1
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 3931136 4k blocks and 983040 inodes
Filesystem UUID: 6f1757c9-c829-4b5e-80b4-5ff87262e8a6
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208

Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done
```

✨ Puis monte le volume, par exemple dans un répertoire `/backup` :

```bash
root@client-iscsi-deb:~# mkdir /backup
root@client-iscsi-deb:~# mount /dev/sdb1 /backup
```

✨ Pour monter le volume à chaque démarrage, modifie le fichier `/etc/fstab` :

```bash
root@client-iscsi-deb:~# nano /etc/fstab
```

Ajoute une ligne à la fin du fichier comme cet exemple, en modifiant les valeurs pour correspondre à ta configuration :

```text
/dev/sdb1       /backup ext4    _netdev 0       0
```

L'option `_netdev` spécifie que le montage s'effectue une fois que le réseau est disponible.
{:.alert-info}

Puis applique la configuration :

```bash
root@client-iscsi-deb:~# mount -a
```

Si tu as une erreur en exécutant cette commande, vérifie la syntaxe de ton fichier `/etc/fstab`, les éléments sont séparés par des `tabulations`.

Maintenant, la partition `/dev/sdb1` sera montée à chaque démarrage de la machine.

✨ Tu peux vérifier en redémarrant le système et en vérifiant les disques :

```bash
root@client-iscsi-deb:~# systemctl reboot

root@client-iscsi-deb:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   20G  0 disk
├─sda1   8:1    0  953M  0 part /boot
├─sda2   8:2    0    1K  0 part
├─sda5   8:5    0  1,9G  0 part [SWAP]
├─sda6   8:6    0   14G  0 part /
├─sda7   8:7    0  953M  0 part /home
└─sda8   8:8    0  1,9G  0 part /var
sdb      8:16   0   15G  0 disk
└─sdb1   8:17   0   15G  0 part /backup
sr0     11:0    1 1024M  0 rom
```

---

## ☝️ Conclusion

Tu as maintenant configuré un serveur Linux Debian en tant que SAN iSCSI avec deux LUNs, chaque LUN étant dédié à une machine (Windows et Linux).

Cette configuration te permet de fournir un espace de stockage réseau partagé, accessible via le protocole iSCSI, ce qui est particulièrement utile dans des environnements nécessitant un stockage flexible et centralisé.

> Imagine maintenant les possibilités qui s'offrent à toi si tu utilises un cluster d'hyperviseurs comme Proxmox en tant qu'initiateurs iSCSI, relié à un SAN matériel professionnel.
>
> - Tu pourrais par exemple utiliser le stockage iSCSI pour y stocker tes machines virtuelles et mettre en place de la **haute disponibilité** au sein de ton cluster, ainsi que de l'équilibrage de charge.
> - Tu pourrais aussi utiliser cet espace de stockage distant pour tes **backups** et **snapshots**, offrant une solution de **sauvegarde centralisée**.
> - Une autre possibilité serait de configurer les nœuds Proxmox pour utiliser le **Multipathing**. Cela te permettrait d'utiliser des chemins multiples vers un même LUN iSCSI, ceci afin d'améliorer la performance en équilibrant la charge sur plusieurs liens réseaux, mais aussi de garantir la disponibilité du stockage même en cas de défaillance d'un chemin réseau.
>
> Lien vers la documentation de Proxmox sur le multipathing iSCSI :
>
> [https://pve.proxmox.com/wiki/ISCSI_Multipath](https://pve.proxmox.com/wiki/ISCSI_Multipath)
