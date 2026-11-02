# Nexora Infra : infrastructure Linux d'une PME fictive

> **Projet en cours** : les phases 0 à 3 sont réalisées et documentées. Ce README est mis à jour au fil de l'avancement.
> Dernière mise à jour : novembre 2026.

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
| `srv-infra` | Serveur principal : DNS, DHCP, web, GLPI, autorité de certification, passerelle des clients (puis FTP, stockage, NFS, Samba, Linux Manager) | 192.168.10.10 |
| `srv-ad` | Contrôleur de domaine Samba AD (`ad.nexora.lan`) | 192.168.10.11 |
| `srv-supervision` | Zabbix et dépôt de sauvegardes restic | 192.168.10.12 |
| `client-deb` | Poste Debian avec bureau (tests DHCP, HTTPS, NFS) | DHCP |
| `client-win` | Poste Windows 10 (domaine, GPO) | DHCP |

**Réseau** : VMware Host-only `192.168.10.0/24` (le DHCP de VMware est désactivé, c'est Kea qui distribue les adresses, de `.100` à `.200`). Les serveurs ont une seconde carte en NAT pour accéder à Internet ; `srv-infra` sert de passerelle (routage et NAT) aux clients.

**Noms** : zone DNS `nexora.lan` ; sites `www`, `glpi` et `admin` ; domaine Active Directory `ad.nexora.lan`.

### Choix techniques

- **Pas de Windows Server** : l'annuaire est assuré par **Samba AD sur Debian**. Les GPO se gèrent depuis un poste Windows Pro ou Enterprise avec les outils RSAT.
- **Kea** plutôt qu'ISC DHCP, qui n'est plus maintenu depuis 2022.
- **GLPI 12** : GLPI 10 est incompatible avec PHP 8.4, la version de Debian 13.
- **Sauvegardes** : restic, avec une copie du dépôt hors des machines virtuelles.

---

## Avancement

| Phase | Contenu | Statut | Documentation |
|---|---|---|---|
| 0 | Préparation : VMware, réseau dédié, machines Debian, Git | Réalisée | À rédiger |
| 1 | DNS Bind9 : zones directe et inverse, redirecteurs | ✅ Terminée | [PDF](phase01_dns.pdf) |
| 2 | DHCP Kea, routage et NAT, clients Debian et Windows | ✅ Terminée | [PDF](phase02_dhcp.pdf) |
| 3 | Nginx, site vitrine, GLPI, autorité de certification, HTTPS | ✅ Terminée | [PDF](phase03_web.pdf) |
| 4 | Déploiement de Linux Manager (`admin.nexora.lan`) | ⬜ À venir | |
| 5 | ProFTPD, FileZilla, FTPS | ⬜ À venir | |
| 6 | LVM : disque plein et extension à chaud | ⬜ À venir | |
| 7 | Dossier partagé `/srv/projet`, groupe `developpeur` | ⬜ À venir | |
| 8 | NFS | ⬜ À venir | |
| 9 | Sécurité : UFW, clés SSH, Fail2ban | ⬜ À venir | |
| 10 | Samba AD, jonction des postes, GPO, partage Samba | ⬜ À venir | |
| 11 | Sauvegardes, supervision Zabbix, panne simulée | ⬜ À venir | |
| 12 | Tests de bout en bout et relecture | ⬜ À venir | |

---

## Contenu du dépôt

```
nexora-infra/
├── README.md
├── image/
│   └── topologie-nexora.png
├── phase01_dns.pdf
├── phase02_dhcp.pdf
└── phase03_web.pdf
```

### Comment lire la documentation

Les documents de phase sont disponibles au format PDF : [phase 1 — DNS](phase01_dns.pdf), [phase 2 — DHCP](phase02_dhcp.pdf) et [phase 3 — Web](phase03_web.pdf).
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

- [Linux Manager](https://github.com/hdmanoach/linux-manager) : application web d'administration Linux (utilisateurs, groupes, ACL, pare-feu, tâches planifiées, journal d'audit), déployée en phase 4.
- [windows-server-cybersecurity-lab](https://github.com/hdmanoach/windows-server-cybersecurity-lab) : laboratoire précédent, sur Windows Server 2022 et Linux.

---

## Auteur

**Manoach HOSSOU DODO**, projet personnel en administration système et réseau.

## Licence

À définir.
