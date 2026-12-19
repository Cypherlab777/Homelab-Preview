# Grandstream GWN7822P — SW-CORE

## Présentation

**SW-CORE** est le switch central de mon infrastructure Homelab. Il assure l'interconnexion entre le firewall pfSense, les équipements Cisco, l'environnement de virtualisation Proxmox et les différents réseaux locaux.

Dans cette première architecture, le Grandstream assure principalement des fonctions de commutation de niveau 2, de segmentation VLAN et de sécurisation des accès réseau.

Les fonctions de routage inter-VLAN et de redondance des passerelles du laboratoire Cisco sont assurées par les deux Catalyst 3850 au sein d'une architecture Collapsed Core.

| Paramètre | Valeur |
|---|---|
| Constructeur | Grandstream |
| Modèle | GWN7822P |
| Hostname | SW-CORE |
| Rôle | Core Switch / Commutation L2 |
| Architecture | Baseline — HSRP & Rapid-PVST+ |
| Routage dynamique | Aucun |
| VLAN de management | 99 |
| Adresse de management | 192.168.99.2/24 |

> [!NOTE]
> Cette documentation présente la configuration de référence sauvegardée avant la migration vers l'architecture de routage dynamique OSPF.

---

## Architecture VLAN & Adressage IP

### Allocation des VLANs

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | FAMILLE | Réseau domestique |
| 50 | CISCO | Transit entre pfSense et les Catalyst 3850 |
| 99 | MGMT | Réseau de management |
| 100 | PROXMOX | Environnement de virtualisation |
| 999 | BLACKHOLE | Isolation des ports inutilisés et VLAN natif |

Les VLANs utilisateurs du laboratoire Cisco (200, 210, 220 et 230) restent au sein de l'infrastructure Cisco.

Le Grandstream transporte uniquement les VLANs nécessaires à l'interconnexion de cette infrastructure avec le reste du Homelab.

### Interfaces de niveau 3

| Interface | Adresse IP | Fonction |
|---|---|---|
| VLAN 1 | — | Administrativement désactivée |
| VLAN 99 | 192.168.99.2/24 | Management SW-CORE |
| Loopback1 | — | Aucune adresse IP configurée |

```text
interface loopback1
!
interface vlan1
 shutdown
 ip dhcp client
!
interface vlan99
 management-vlan
 ip address 192.168.99.2/24
```

Bien que les fonctionnalités de routage IPv4 et IPv6 soient activées globalement, SW-CORE assure principalement la commutation de niveau 2 dans cette architecture.

Le VLAN 50 est transporté entre pfSense et les Catalyst 3850 sans interface IP dédiée sur le Grandstream.

---

## Interconnexions physiques & Trunking

| Interface | Mode | Fonction |
|---|---|---|
| eth1/0/1 | Trunk 802.1Q | Interconnexion SW-DC1 |
| eth1/0/2 | Trunk 802.1Q | Interconnexion SW-DC2 |
| eth1/0/3 | Access VLAN 99 | Management |
| eth1/0/4 | Trunk 802.1Q | Uplink Zyxel |
| eth1/0/8 | Access VLAN 10 | Réseau domestique |
| eth1/0/21 | Access VLAN 99 | Management Proxmox |
| eth1/0/22 | Trunk 802.1Q | Réseaux virtuels Proxmox |
| eth1/0/23–24 | LACP — LAG1 | Interconnexion pfSense |

### Interconnexion avec les Catalyst 3850

Les deux Catalyst 3850 sont raccordés au Grandstream au moyen de trunks IEEE 802.1Q dédiés.

| Paramètre | SW-DC1 | SW-DC2 |
|---|---|---|
| Interface Grandstream | eth1/0/1 | eth1/0/2 |
| Interface Cisco | Gi1/0/1 | Gi1/0/2 |
| VLAN de transit | 50 | 50 |
| VLAN de management | 99 | 99 |
| VLAN natif | 999 | 999 |
| Spanning Tree Edge | Désactivé | Désactivé |

**Exemple de configuration — SW-DC1**

```text
interface eth1/0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan add 50,99,999
 switchport trunk allowed vlan remove 1
 authentication mac method radius
 spanning-tree edge false
 description "TRUNK_SW-DC1"
```

Le VLAN 1 est retiré de la liste des VLANs autorisés et le VLAN 999 est utilisé comme VLAN natif.

### Agrégation de liens vers pfSense

La configuration prévoit une agrégation de deux interfaces physiques au sein de l'interface logique LAG1 utilisant le protocole LACP.

| Paramètre | Configuration |
|---|---|
| Interface logique | LAG1 |
| Protocole | LACP |
| Mode | Active |
| Interfaces membres | eth1/0/23 et eth1/0/24 |
| Vitesse configurée | 2,5 Gbit/s |
| VLAN natif | 999 |
| VLANs autorisés | 10, 50, 99, 100, 999 |
| DHCP Snooping | Trusted |
| Dynamic ARP Inspection | Trusted |

```text
interface lag1
 switchport trunk native vlan 999
 switchport trunk allowed vlan add 10,50,99-100,999
 switchport trunk allowed vlan remove 1
 spanning-tree edge false
 speed 2500
 description "LACP_PFSENSE"
 ip dhcp snooping trust
 ip arp inspection trust
```

Cette configuration permet de regrouper plusieurs interfaces physiques au sein d'une interface logique et de transporter les différents VLANs de l'infrastructure vers pfSense.

### Interconnexion Proxmox

Deux interfaces physiques distinctes sont configurées pour l'environnement de virtualisation.

| Interface | Fonction | Configuration |
|---|---|---|
| eth1/0/21 | Management Proxmox | Access VLAN 99 |
| eth1/0/22 | Réseaux des machines virtuelles | Trunk 802.1Q |

Cette séparation permet de distinguer le trafic d'administration de l'hyperviseur du trafic généré par les machines virtuelles.

---

## Transit vers pfSense & Redondance HSRP

### Réseau de transit

Le VLAN 50 constitue le réseau de transit partagé entre pfSense et les deux Catalyst 3850.

SW-CORE assure la continuité de niveau 2 entre ces équipements.

| Équipement | Adresse IP | Fonction |
|---|---|---|
| pfSense | 192.168.50.1/24 | Passerelle vers les réseaux externes |
| SW-DC1 | 192.168.50.10/24 | Interface de transit |
| SW-DC2 | 192.168.50.11/24 | Interface de transit |
| HSRP Virtual IP | 192.168.50.254/24 | Next hop redondant pour pfSense |

### Répartition des rôles HSRP

Les Catalyst 3850 assurent la redondance des passerelles virtuelles et la répartition des rôles actifs.

| VLAN | Passerelle virtuelle | HSRP Active préféré | HSRP Standby |
|---|---|---|---|
| 50 | 192.168.50.254 | SW-DC1 | SW-DC2 |
| 200 | 192.168.200.1 | SW-DC1 | SW-DC2 |
| 210 | 192.168.210.1 | SW-DC1 | SW-DC2 |
| 220 | 192.168.220.1 | SW-DC2 | SW-DC1 |
| 230 | 192.168.230.1 | SW-DC2 | SW-DC1 |

Pour les VLANs utilisateurs, les rôles HSRP Active et Spanning Tree Root sont alignés afin de limiter les chemins de commutation inutiles.

### Chemin du trafic sortant

Les clients du laboratoire Cisco utilisent leur passerelle virtuelle HSRP respective.

Les Catalyst 3850 assurent ensuite le routage du trafic à destination des réseaux externes au moyen d'une route statique par défaut vers pfSense.

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.50.1
```

SW-CORE transporte les trames du VLAN 50 jusqu'au firewall.

### Chemin du trafic retour

Les routes statiques configurées sur pfSense vers les réseaux du laboratoire Cisco utilisent l'adresse virtuelle HSRP `192.168.50.254` comme next hop.

En cas de changement du rôle HSRP Active sur le VLAN 50, le prochain saut configuré sur pfSense reste identique.

Cette conception permet de conserver une passerelle de retour commune aux deux Catalyst 3850.

### Limites de la redondance

> [!NOTE]
> La redondance HSRP permet de maintenir la disponibilité des passerelles virtuelles en cas de défaillance de l'un des équipements de distribution, sous réserve de la disponibilité des chemins réseau nécessaires.
>
> SW-CORE reste toutefois un point unique de défaillance (Single Point of Failure) entre le laboratoire Cisco et pfSense.
>
> L'agrégation LACP peut apporter une redondance physique des liens vers pfSense, mais elle ne protège pas contre une défaillance complète du Grandstream.

---

## Management

L'administration du Grandstream repose sur une SVI dédiée au VLAN 99.

```text
interface vlan99
 management-vlan
 ip address 192.168.99.2/24
```

Le réseau de management est partagé entre les différents équipements de l'infrastructure.

| Équipement | Adresse de management |
|---|---|
| pfSense | 192.168.99.1 |
| SW-CORE | 192.168.99.2 |
| SW-DC1 | 192.168.99.10 |
| SW-DC2 | 192.168.99.11 |
| SW-A1 | 192.168.99.20 |
| SW-A2 | 192.168.99.21 |
| Poste de management | 192.168.99.50 |
| Proxmox | 192.168.99.100 |

Cette organisation centralise l'administration des équipements réseau et de l'environnement de virtualisation au sein d'un même sous-réseau dédié.

---

## Sécurité & Durcissement

### Contrôle des accès de management

L'accès aux services d'administration du Grandstream est restreint au poste de management au moyen d'une ACL dédiée.

| Paramètre | Configuration |
|---|---|
| ACL active | MGMT_ONLY |
| Adresse source autorisée | 192.168.99.50/32 |
| SSH | TCP/22 |
| HTTPS | TCP/443 |
| Timeout console | 30 minutes |

Une seconde ACL nommée `LAPTOP_MGMT` est présente dans la configuration. La liste appliquée aux services de management reste `MGMT_ONLY`.

### DHCP Snooping & Dynamic ARP Inspection

DHCP Snooping et Dynamic ARP Inspection sont activés sur les VLANs 10 et 100.

```text
ip dhcp snooping database flash
ip dhcp snooping
ip dhcp snooping vlan 10,100
!
ip arp inspection
ip arp inspection vlan 10,100
```

L'interface logique LAG1 vers pfSense est configurée comme interface de confiance pour les deux mécanismes.

Les trunks vers le switch Zyxel et Proxmox sont également configurés comme interfaces de confiance pour Dynamic ARP Inspection.

### Port Security & Spanning Tree

Port Security est configuré sur plusieurs interfaces avec apprentissage Sticky et mode de violation Restrict.

Les interfaces destinées aux équipements terminaux bénéficient également de protections Spanning Tree adaptées à leur rôle.

**Exemple de configuration — Port de management**

```text
interface eth1/0/3
 switchport mode access
 switchport access vlan 99
 authentication mac method radius
 spanning-tree edge true
 spanning-tree bpdu-guard
 port-security violation restrict
 port-security mac-address sticky
```

### Synthèse des mécanismes de sécurité

| Mécanisme | Implémentation |
|---|---|
| Management ACL | Restriction des accès SSH et HTTPS |
| SSH | Administration distante chiffrée |
| HTTPS | Administration Web chiffrée |
| DHCP Snooping | VLANs 10 et 100 |
| Dynamic ARP Inspection | VLANs 10 et 100 |
| Port Security | Contrôle des adresses MAC |
| Sticky MAC Learning | Apprentissage des adresses MAC sécurisées |
| Restrict Mode | Filtrage des trames en violation |
| Spanning Tree | Prévention des boucles de niveau 2 |
| BPDU Guard | Protection des interfaces Edge concernées |
| VLAN 999 | Isolation des ports inutilisés |
| VLAN natif | VLAN 999 |
| Ports inutilisés | Administrativement désactivés |

Les interfaces eth1/0/5 à eth1/0/7, eth1/0/9 à eth1/0/20 et eth1/0/25 à eth1/0/28 sont affectées au VLAN 999 et administrativement désactivées.

### Synchronisation horaire

SW-CORE utilise pfSense comme serveur de référence pour la synchronisation horaire via SNTP.

```text
sntp host 192.168.99.1 port 123
```

La synchronisation horaire facilite la corrélation des événements entre les différents équipements lors des investigations réseau et de l'analyse des journaux système.

---

## Évolution de l'architecture

Cette première architecture constitue la configuration de référence utilisée avant l'introduction du routage dynamique OSPF dans le Homelab.

L'architecture suivante fait évoluer le rôle du Grandstream en lui attribuant des responsabilités supplémentaires de niveau 3.

| Fonction | Architecture Baseline | Architecture OSPF |
|---|---|---|
| Rôle principal | Commutation L2 | Routage L3 et commutation L2 |
| Management | SVI VLAN 99 | Loopback1 |
| Adresse de management | 192.168.99.2/24 | 10.255.0.99/32 |
| Transit pfSense | 192.168.50.0/24 | 192.168.50.0/30 |
| Interconnexion Cisco | Trunks 802.1Q | Interconnexions OSPF dédiées |
| Routage dynamique | Aucun | OSPFv2 |
| Redondance des passerelles Cisco | HSRPv2 | Non déployée |
| Annonce de route par défaut | Aucune | OSPF External Type 2 |
| Sélection dynamique des chemins | Aucune | OSPF et ECMP |
| Route Summarization | Absente | 10.255.0.0/19 |
| Route de rejet | Absente | Null0 |

Cette évolution permet d'expérimenter deux approches complémentaires de conception réseau, la redondance des passerelles et des chemins de niveau 2 dans la première architecture, puis le routage dynamique multiconstructeur et la convergence de niveau 3 dans la seconde.

**Architecture suivante**

[Architecture 02 — Multi-Vendor OSPF Dynamic Routing](/Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/README.md)

---

## Fichiers de configuration

Cette documentation repose sur la configuration de référence sauvegardée avant la migration vers l'architecture OSPF.

Les paramètres présentés correspondent à la configuration enregistrée. Les états opérationnels des interfaces et des protocoles au moment de la sauvegarde ne sont pas tous disponibles.

La configuration publiée a été nettoyée afin de retirer les informations d'authentification et de masquer les identifiants matériels sensibles.

Elle est destinée à la documentation technique du laboratoire et ne constitue pas une sauvegarde complète permettant une restauration intégrale de l'équipement.

[Consulter la configuration de SW-CORE](Configs/show_running-config_GS.txt)