# Nexora Infra : infrastructure Linux d'une PME fictive

[![Linux](https://img.shields.io/badge/Linux-Debian%2013-A81D33?logo=debian&logoColor=white)](https://www.debian.org/)
[![Client](https://img.shields.io/badge/Client-Windows%2010-0078D6?logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Virtualisation](https://img.shields.io/badge/Virtualisation-VMware-607078?logo=vmware&logoColor=white)](https://www.vmware.com/)
[![DNS](https://img.shields.io/badge/DNS-Bind9-005A9C)](https://www.isc.org/bind/)
[![DHCP](https://img.shields.io/badge/DHCP-Kea-005A9C)](https://www.isc.org/kea/)
[![Web](https://img.shields.io/badge/Web-Nginx-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Partage](https://img.shields.io/badge/Partage-NFS%20%7C%20Samba-4479A1)](https://www.samba.org/)
[![Application](https://img.shields.io/badge/Application-Python%20%7C%20Flask-3776AB?logo=python&logoColor=white)](https://flask.palletsprojects.com/)
[![Administration](https://img.shields.io/badge/Administration-Linux%20Manager-6A5ACD)](https://github.com/hdmanoach/linux-manager)
![Type de projet](https://img.shields.io/badge/Type-Laboratoire%20infrastructure-8A2BE2)

> **Projet en cours** : les phases 0 à 7 sont réalisées et documentées. Ce README est mis à jour au fil de l'avancement.
> Dernière mise à jour : décembre 2026.

## Résumé recruteur

**Laboratoire end-to-end d'administration systèmes, réseaux et stockage** réalisé sur Debian 13 dans une infrastructure virtualisée VMware, représentant le système d'information d'une PME hybride Windows/Linux.

Ce projet démontre ma capacité à :

- concevoir et exploiter des services d'infrastructure : **DNS Bind9, DHCP Kea, routage/NAT, Nginx, GLPI, FTPS et HTTPS** ;
- administrer le système et les droits : **utilisateurs, groupes, sudo limité, LVM, ACL, setgid et journal d'audit** ;
- sécuriser et documenter une installation, puis **diagnostiquer les incidents réels rencontrés** ;
- livrer des procédures reproductibles avec commandes, captures, tests de validation et analyses comparatives.

**Commencer par :** [Architecture](#architecture) · [Avancement](#avancement) · [Linux Manager](https://github.com/hdmanoach/linux-manager) · [Phase 7 — Dossier de projet](phase07_projet.pdf)

Reconstruction pas à pas du système d'information de **Nexora Systems**, une PME fictive, sous **Debian 13** avec un **parc hybride Windows / Linux**. Chaque phase est réalisée sur des machines virtuelles VMware, puis documentée comme un mémoire technique (étapes, commandes, captures, tests, problèmes rencontrés), pour que n'importe qui puisse la reproduire.

Le projet reconstruit progressivement le système d'information de Nexora : DNS, DHCP, web, FTP, LVM et NFS, avec un annuaire Active Directory sans Windows Server, des GPO, HTTPS avec autorité de certification interne, de la supervision, des sauvegardes et un outil d'administration maison, [Linux Manager](https://github.com/hdmanoach/linux-manager).

---

## L'histoire de Nexora

Nexora Systems conçoit des applications sur mesure pour des PME. Six ans après sa création, elle compte **38 employés**, et son informatique a grandi au fil des urgences : un vieux PC dans un placard fait office de serveur, les fichiers circulent sur des clés USB, le site web est en panne depuis des mois.

Un vendredi soir, le disque du vieux serveur sature en silence pendant la livraison d'un gros client. Le lundi, plus personne ne peut enregistrer, et personne n'avait été prévenu. Nexora a failli perdre le contrat.

La direction décide de tout reconstruire avec un budget serré : **pas de licences serveur, donc Debian et logiciels libres**. Le parc restant hybride (Windows pour la direction et la comptabilité, Debian pour les développeurs), tout doit cohabiter.

> **Fil rouge** : chaque service installé répond à un vrai problème de Nexora, et le projet se termine par la revanche sur le vendredi du disque plein : la panne est rejouée, mais cette fois détectée avant les utilisateurs.

| Service | Problème de Nexora résolu |
|---|---|
| DNS (Bind9) | Retrouver les machines par leur nom |
| DHCP (Kea) | Plus d'adresses IP configurées à la main |
| Site vitrine (Nginx) | Un site web enfin en ligne |
| GLPI | Inventaire du parc et tickets de support |
| HTTPS (CA interne) | Des échanges chiffrés, sans avertissement dans les navigateurs |
| Linux Manager | Administrer comptes, groupes et droits depuis une interface tracée |
| LVM | Un stockage qui s'agrandit sans coupure |
| Samba AD et GPO | Un compte unique par employé, des règles de sécurité communes |
| Zabbix | Savoir qu'il y a un problème avant les utilisateurs |

---

## Architecture

![Topologie du laboratoire](image/topologie-nexora.png)


| Machine | Rôle | Adresse |
|---|---|---|
| `srv-infra` | Serveur principal : DNS, DHCP, web, GLPI, autorité de certification, Linux Manager, passerelle des clients (puis FTP, stockage, NFS, Samba) | 192.168.10.10 |
| `srv-ad` | Contrôleur de domaine Samba AD (`ad.nexora.lan`) | 192.168.10.11 |
| `srv-supervision` | Zabbix et dépôt de sauvegardes restic | 192.168.10.12 |
| `client-deb` | Poste Debian avec bureau (tests DHCP, HTTPS, NFS) | DHCP |
| `client-win` | Poste Windows 10 (domaine, GPO) | DHCP |

**Réseau** : VMware Host-only `192.168.10.0/24` (le DHCP de VMware est désactivé, c'est Kea qui distribue les adresses, de `.100` à `.200`). Les serveurs ont une seconde carte en NAT pour accéder à Internet ; `srv-infra` sert de passerelle (routage et NAT) aux clients.

**Filiale** (phases 12 et 13) : le site LinuxCorp (`192.168.20.0/24`, serveur `srv-linuxcorp`) est relié au siège par un tunnel WireGuard.

**Noms** : zone DNS `nexora.lan` ; sites `www`, `glpi` et `admin` ; domaine Active Directory `ad.nexora.lan`.

### Choix techniques

- **Pas de Windows Server** : l'annuaire est assuré par **Samba AD sur Debian**. Les GPO se gèrent depuis un poste Windows Pro ou Enterprise avec les outils RSAT.
- **Kea** plutôt qu'ISC DHCP, qui n'est plus maintenu depuis 2022.
- **GLPI 12** : GLPI 10 est incompatible avec PHP 8.4, la version de Debian 13.
- **Linux Manager** : application Flask exécutée par Gunicorn sous un compte système dédié, derrière Nginx en HTTPS.
- **Droits d'un dossier partagé** : propriétaire, setgid (héritage du groupe) et ACL par défaut, réglés avec Linux Manager.
- **LVM** pour le stockage : un volume qui s'étend à chaud en ajoutant un disque, sans démontage. Sans redondance dans le laboratoire : la sauvegarde (phase 11) est indispensable.
- **FTPS explicite** (et non SFTP) pour le dépôt de fichiers, avec le certificat de la CA interne ; le FTP en clair est interdit.
- **Sauvegardes** : restic, avec une copie du dépôt hors des machines virtuelles.

---

## Avancement

| Phase | Contenu | Statut | Documentation |
|---|---|---|---|
| 0 | Préparation : VMware, réseau dédié, machines Debian, Git | ✅ Terminée | [PDF](phase00_preparation.pdf) |
| 1 | DNS Bind9 : zones directe et inverse, redirecteurs | ✅ Terminée | [PDF](phase01_dns.pdf) |
| 2 | DHCP Kea, routage et NAT, clients Debian et Windows | ✅ Terminée | [PDF](phase02_dhcp.pdf) |
| 3 | Nginx, site vitrine, GLPI, autorité de certification, HTTPS | ✅ Terminée | [PDF](phase03_web.pdf) |
| 4 | Linux Manager : service systemd, Nginx HTTPS, sudo limité, journal d'audit (`admin.nexora.lan`) | ✅ Terminée | [PDF](phase04_linux_manager.pdf) |
| 5 | ProFTPD : utilisateur cloisonné, FileZilla, FTPS explicite avec le certificat de la CA interne | ✅ Terminée | [PDF](phase05_proftpd.pdf) |
| 6 | LVM : disque plein simulé et extension à chaud, sans démontage | ✅ Terminée | [PDF](phase06_lvm.pdf) |
| 7 | Dossier partagé `/srv/projet` : groupe `developpeur`, setgid, ACL par défaut, géré avec Linux Manager | ✅ Terminée | [PDF](phase07_projet.pdf) |
| 8 | NFS | ⬜ À venir | |
| 9 | Sécurité : UFW, clés SSH, Fail2ban | ⬜ À venir | |
| 10 | Samba AD, jonction des postes, GPO, partage Samba | ⬜ À venir | |
| 11 | Sauvegardes, supervision Zabbix, panne simulée | ⬜ À venir | |
| 12 | Filiale LinuxCorp : `srv-linuxcorp`, DHCP, DNS relayé, LVM, Linux Manager, NFS | ⬜ À venir | |
| 13 | Tunnel VPN WireGuard entre les deux sites, supervision et sauvegardes centralisées | ⬜ À venir | |
| 14 | Tests de bout en bout et relecture | ⬜ À venir | |

> **Limite connue (phase 4)** : l'envoi par courriel du code de vérification des journaux demande un relais SMTP externe, pas encore configuré ; le journal d'audit se lit pour l'instant directement sur le serveur.

---

## Contenu du dépôt

```
nexora-infra/
├── README.md
├── image/
│   └── topologie-nexora.png
├── phase00_preparation.pdf
├── phase01_dns.pdf
├── phase02_dhcp.pdf
├── phase03_web.pdf
├── phase04_linux_manager.pdf
├── phase05_proftpd.pdf
├── phase06_lvm.pdf
└── phase07_projet.pdf
```

### Comment lire la documentation

Les documents de phase sont disponibles au format PDF : [phase 0 — Préparation](phase00_preparation.pdf), [phase 1 — DNS](phase01_dns.pdf), [phase 2 — DHCP](phase02_dhcp.pdf), [phase 3 — Web](phase03_web.pdf), [phase 4 — Linux Manager](phase04_linux_manager.pdf), [phase 5 — ProFTPD](phase05_proftpd.pdf) et [phase 6 — LVM](phase06_lvm.pdf) et [phase 7 — Dossier de projet](phase07_projet.pdf).
Ils présentent l'objectif, les notions abordées, les prérequis, les étapes avec commandes et captures, les tests de validation, les **problèmes rencontrés et leurs solutions**, ainsi qu'une comparaison avec les pratiques d'entreprise.
Les procédures couvrent un ordinateur hôte **Linux** et un hôte **Windows** avec VMware.


---

## Quelques problèmes réels rencontrés

Les problèmes ne sont pas cachés : ils sont documentés avec leur cause, leur solution et la pratique professionnelle correspondante.

- **DNS** : un serveur interrogeait en silence le DNS de VMware à la place de Bind, car `dhclient` réécrivait `/etc/resolv.conf`.
- **DHCP** : les clients avaient une adresse mais pas d'Internet : routage désactivé et aucune règle NAT sur la passerelle.
- **Kea et AppArmor** : le profil de sécurité fourni par Debian interdisait à Kea d'ouvrir son propre fichier de baux, et un contournement mal pensé a aggravé le problème.
- **HTTPS** : Firefox refusait un certificat que `curl` acceptait, car il utilise sa propre liste d'autorités de confiance.
- **GLPI** : la version 10 refuse de s'installer avec PHP 8.4.
- **Linux Manager** : sous systemd, le service ne trouvait plus `sudo` ni les commandes système, car il ne reçoit qu'un `PATH` réduit.
- **ProFTPD** : sous Debian 13, le module TLS est dans un paquet séparé, et un fichier de configuration réécrit en entier perdait l'inclusion des modules (commandes `TYPE` et `LIST` inconnues).
- **FTP et TLS** : FileZilla ne reconnaît pas la CA interne, car il a sa propre liste de certificats de confiance ; le FTP en clair est refusé par `TLSRequired on`.
- **LVM** : un disque ajouté à chaud n'apparaît pas tout de suite (il faut forcer la détection SCSI), et `lvextend -l 100%FREE` sans le signe `+` ne change rien, car la valeur est une taille absolue.
- **Droits du dossier de projet** : l'ACL seule ne suffisait pas (dossier encore ouvert à tous, setgid absent, ACL par défaut périmée) ; il faut vérifier l'état final avec `ls -ld` et `getfacl`.
- **Identifiants** : sur un poste client, le groupe `developpeur` n'existe pas et l'UID 1000 est celui d'un autre compte : point à traiter avant le NFS.
- **Droits `sudo`** : la liste des commandes autorisées à l'application (`usermod`, `chmod`, `chown`, `crontab`) équivaut presque à un accès root, ce qui impose de protéger l'interface comme un accès administrateur.

---

## Compétences travaillées

- Administration Linux (Debian 13) : services, réseau, stockage, droits
- DNS, DHCP, serveur web, base de données, routage et NAT
- Infrastructure de certificats : autorité interne, HTTPS, distribution aux postes
- Annuaire Active Directory (Samba) et stratégies de groupe
- Interopérabilité Windows / Linux
- Sécurité : pare-feu, SSH, durcissement
- Supervision, sauvegardes, gestion d'incident
- Scripting Bash, application Flask
- Rédaction technique reproductible

---

## Projets liés

- [Linux Manager](https://github.com/hdmanoach/linux-manager) : application web d'administration Linux (utilisateurs, groupes, ACL, pare-feu, tâches planifiées, journal d'audit), déployée en phase 4 sur `admin.nexora.lan`, derrière Nginx en HTTPS.
- [windows-server-cybersecurity-lab](https://github.com/hdmanoach/windows-server-cybersecurity-lab) : laboratoire précédent, sur Windows Server 2022 et Linux.

---

## Auteur

**Manoach HOSSOU DODO**, projet personnel en administration système et réseau.

## Licence

À définir.
