# Grandstream GWN7822P — SW-CORE

## Présentation

**SW-CORE** est le switch central de mon infrastructure Homelab. Il assure l'interconnexion entre le firewall pfSense, les équipements Cisco, l'environnement de virtualisation Proxmox et les différents réseaux locaux.

Dans cette architecture, le Grandstream participe au domaine OSPF aux côtés de deux Cisco Catalyst 3850 et assure la transition entre le routage dynamique du laboratoire et le routage statique de pfSense.

| Paramètre | Valeur |
|---|---|
| Constructeur | Grandstream |
| Modèle | GWN7822P |
| Hostname | SW-CORE |
| Firmware | 1.0.15.137 |
| Rôle | Core Switch / Routage L3 |
| Protocole de routage | OSPFv2 |
| Router ID | 10.255.255.255 |
| Adresse de management | 10.255.0.99/32 |

---

## Architecture VLAN & Adressage IP

### Allocation des VLANs

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | FAMILLE | Réseau domestique |
| 50 | CISCO | Transit entre pfSense et SW-CORE |
| 99 | MGMT | Réseau de management |
| 100 | PROXMOX | Environnement de virtualisation |
| 250 | OSPF_DC1 | Interconnexion OSPF vers SW-DC1 |
| 251 | OSPF_DC2 | Interconnexion OSPF vers SW-DC2 |
| 300 | AI | Environnement dédié aux projets IA |
| 999 | BLACKHOLE | Isolation des ports inutilisés et VLAN natif |

### Interfaces de niveau 3

| Interface | Adresse IP | Fonction |
|---|---|---|
| Loopback1 | 10.255.0.99/32 | Management SW-CORE |
| VLAN 50 | 192.168.50.2/30 | Transit vers pfSense |
| VLAN 250 | 10.255.10.1/30 | Interconnexion SW-DC1 |
| VLAN 251 | 10.255.20.1/30 | Interconnexion SW-DC2 |

![Interfaces IPv4 du Grandstream](Pictures/SHOW_IP_INTERFACE.png)

Les quatre interfaces IPv4 utilisées dans cette architecture sont opérationnelles (`UP/UP`).

Le management repose sur une interface Loopback dédiée. La SVI du VLAN 99 a été supprimée à la suite d'une investigation concernant un problème de routage asymétrique.

---

## Interconnexions physiques & Trunking

| Interface | Mode | Fonction |
|---|---|---|
| eth1/0/1 | Access VLAN 250 | Interconnexion OSPF SW-DC1 |
| eth1/0/2 | Access VLAN 251 | Interconnexion OSPF SW-DC2 |
| eth1/0/3 | Access VLAN 99 | Management |
| eth1/0/4 | Trunk 802.1Q | Uplink Zyxel |
| eth1/0/8 | Access VLAN 10 | Réseau domestique |
| eth1/0/21 | Access VLAN 99 | Management Proxmox |
| eth1/0/22 | Trunk 802.1Q | Réseaux virtuels Proxmox |
| eth1/0/23–24 | LACP — LAG1 | Interconnexion pfSense |

### Agrégation de liens vers pfSense

La configuration prévoit une agrégation de deux interfaces physiques au sein de l'interface logique LAG1.

| Paramètre | Configuration |
|---|---|
| Protocole | LACP |
| Mode | Active |
| Interfaces membres | eth1/0/23 et eth1/0/24 |
| Vitesse configurée | 2,5 Gbit/s |
| VLAN natif | 999 |
| VLANs autorisés | 10, 50, 99, 100, 300, 999 |
| DHCP Snooping | Trusted |
| Dynamic ARP Inspection | Trusted |

---

## Configuration OSPFv2

SW-CORE participe au domaine OSPF au sein de l'Area 0 avec les deux switches de distribution Cisco Catalyst 3850.

```text
router ospf
 router-id 10.255.255.255
 spf-schedule-interval 0 50 5000
 timers lsa all 5000
 timers lsa arrival 1000
 default-route-advertise always metric 1 metric-type 2
```

Le Router ID OSPF est configuré manuellement et reste distinct de l'adresse IP de management portée par Loopback1.

### Interfaces OSPF

Les interconnexions Grandstream–Cisco reposent sur deux VLANs dédiés disposant chacun de leur propre sous-réseau /30.

| Paramètre | SW-DC1 | SW-DC2 |
|---|---|---|
| Interface Grandstream | eth1/0/1 | eth1/0/2 |
| Interface logique | VLAN 250 | VLAN 251 |
| Interface Cisco | Gi1/0/1 | Gi1/0/2 |
| Adresse Grandstream | 10.255.10.1/30 | 10.255.20.1/30 |
| Adresse Cisco | 10.255.10.2/30 | 10.255.20.2/30 |
| Area | 0 | 0 |
| Network Type | Broadcast | Broadcast |
| Coût OSPF Grandstream | 1 | 1 |
| MTU | 1500 | 1500 |
| Hello / Dead Interval | 10s / 40s | 10s / 40s |

Les interfaces physiques du Grandstream fonctionnent en mode access, tandis que le routage et OSPF sont configurés sur les interfaces VLAN correspondantes.

Du côté Cisco, les interconnexions utilisent des interfaces physiques routées configurées avec `no switchport`.


**VLAN 250 — SW-DC1**

![Interface OSPF VLAN 250](Pictures/SHOW_IP_OSPF_VLAN_250.png)

**VLAN 251 — SW-DC2**

![Interface OSPF VLAN 251](Pictures/SHOW_IP_OSPF_VLAN_251.png)


### Voisinages OSPF

| Voisin | Router ID | Adresse voisine | Interface | État |
|---|---|---|---|---|
| SW-DC1 | 10.255.10.99 | 10.255.10.2 | VLAN 250 | FULL/Backup |
| SW-DC2 | 10.255.20.99 | 10.255.20.2 | VLAN 251 | FULL/Backup |

![Voisinages OSPF du Grandstream](Pictures/SHOW_IP_OSPF_NEIGHBOR.png)

SW-CORE occupe le rôle de Designated Router (DR) sur les deux segments, tandis que les Catalyst 3850 occupent le rôle de Backup Designated Router (BDR) sur leurs segments respectifs.

Au moment de la capture, les deux adjacences sont établies depuis plus de 46 heures.

### Interopérabilité Grandstream — Cisco

Lors du déploiement initial, les adjacences OSPF configurées en mode Point-to-Point restaient bloquées pendant les phases EXSTART et EXCHANGE.

L'investigation a nécessité plusieurs tests comparatifs, des captures Wireshark, une analyse des paquets DBD et des échanges avec le support technique Grandstream.

Le passage en mode Broadcast sur les deux extrémités a permis d'établir les adjacences en état FULL.

| Interconnexion | Network Type | Résultat |
|---|---|---|
| Grandstream ↔ Cisco | Point-to-Point | EXSTART / EXCHANGE |
| Grandstream ↔ Cisco | Broadcast | FULL |
| Cisco ↔ Cisco | Point-to-Point | FULL |

Le support Grandstream a confirmé qu'un ajustement de compatibilité serait intégré dans une future version du firmware.

**Rapport de troubleshooting**

[OSPF Adjacency Stuck in EXSTART/EXCHANGE — Cisco Catalyst 3850 & Grandstream GWN7822P](../../../../../Troubleshooting/2026-11-18-ospf-exstart/README.md)

---

## Routage dynamique & Sélection des chemins

### Annonce de la route par défaut

SW-CORE assure l'injection d'une route par défaut dans le domaine OSPF.

```text
default-route-advertise always metric 1 metric-type 2
```

Les deux Catalyst 3850 apprennent cette route sous la forme `O*E2` dans leur table de routage.

> [!NOTE]
> Le paramètre `always` entraîne une annonce inconditionnelle de la route par défaut. Une perte de connectivité vers pfSense pourrait donc provoquer un blackholing du trafic externe si les adjacences OSPF restent opérationnelles.
> Dans l'architecture actuelle, l'impact supplémentaire de ce comportement reste limité puisque pfSense constitue l'unique point de sortie vers Internet. Le retrait de l'annonce OSPF ne permettrait pas de rétablir la connectivité en l'absence d'un chemin alternatif.

### Table de routage IPv4

SW-CORE combine des réseaux directement connectés, des routes statiques et des routes apprises dynamiquement via OSPF.

![Table de routage IPv4 du Grandstream](Pictures/SHOW_IP_ROUTE.png)

Les six réseaux utilisateurs et les deux loopbacks de management des Catalyst 3850 sont appris dynamiquement.

### Calcul des coûts OSPF

Les interfaces OSPF du Grandstream disposent d'un coût manuel de 1.

Les Catalyst 3850 utilisent une bande passante de référence de 100 Gbit/s, tandis que leur interconnexion directe dispose d'un coût manuel de 90.

| Destination | Calcul | Coût total |
|---|---|---:|
| Loopbacks des Catalyst 3850 | 1 + 1 | 2 |
| Réseaux utilisateurs | 1 + 100 | 101 |
| Interconnexion SW-DC1 ↔ SW-DC2 | 1 + 90 | 91 |

Ces résultats illustrent le fonctionnement cumulatif et directionnel des coûts OSPF.

### Equal-Cost Multi-Path (ECMP)

Deux chemins de coût identique sont installés vers le réseau d'interconnexion entre les Catalyst 3850.

| Destination | Next hop | Interface | Coût |
|---|---|---|---:|
| 10.255.30.0/30 | 10.255.10.2 | VLAN 250 | 91 |
| 10.255.30.0/30 | 10.255.20.2 | VLAN 251 | 91 |

La présence simultanée de ces deux chemins dans la table de routage illustre le fonctionnement d'ECMP.

---

## Routage statique & Route Summarization

### Interconnexion avec pfSense

pfSense ne participe pas au processus OSPF.

L'interconnexion entre le domaine de routage dynamique et le firewall repose sur un réseau de transit dédié et des routes statiques.

| Équipement | Adresse IP |
|---|---|
| pfSense | 192.168.50.1/30 |
| SW-CORE | 192.168.50.2/30 |

### Configuration du Grandstream

```text
ip unicast-routing
ip default-gateway 192.168.50.1
ip route 192.168.99.0/24 192.168.50.1
ip route 10.255.0.0/19 null0
```

| Destination | Next hop | Fonction |
|---|---|---|
| 0.0.0.0/0 | 192.168.50.1 | Route par défaut |
| 192.168.99.0/24 | 192.168.50.1 | Retour vers le réseau de management |
| 10.255.0.0/19 | Null0 | Route de rejet |

### Routes statiques sur pfSense

Les routes statiques configurées sur pfSense utilisent l'adresse de transit de SW-CORE comme next hop.

![Routes statiques configurées sur pfSense](Pictures/SHOW_STATIC_ROUTE.png)

| Destination | Next hop | Fonction |
|---|---|---|
| 10.255.0.99/32 | 192.168.50.2 | Management SW-CORE |
| 10.255.10.99/32 | 192.168.50.2 | Management SW-DC1 |
| 10.255.20.99/32 | 192.168.50.2 | Management SW-DC2 |
| 10.255.0.0/19 | 192.168.50.2 | Résumé des réseaux d'infrastructure OSPF |
| 172.16.120.99/32 | 192.168.50.2 | Management SW-A1 |
| 172.16.220.99/32 | 192.168.50.2 | Management SW-A2 |

Le préfixe `10.255.0.0/19` couvre la plage d'adresses comprise entre `10.255.0.0` et `10.255.31.255`.

Les routes spécifiques /32 vers les loopbacks sont conservées dans la configuration de pfSense, bien qu'elles soient également couvertes par le résumé.

### Prévention des boucles de routage avec Null0

Le résumé /19 englobe également des destinations qui ne correspondent à aucun réseau actuellement déployé.

Sans route de rejet, une destination inconnue comprise dans ce résumé pourrait entraîner une boucle de routage entre pfSense et SW-CORE en raison de leurs routes respectives.

Une route statique vers Null0 est donc configurée sur le Grandstream.

```text
ip route 10.255.0.0/19 null0
```

Cette route apparaît dans la table de routage avec le flag `B` (Blackhole).

### Application du Longest Prefix Match

| Destination | Préfixe sélectionné | Action |
|---|---|---|
| 10.255.0.99 | 10.255.0.99/32 | Loopback locale |
| 10.255.10.99 | 10.255.10.99/32 | OSPF via SW-DC1 |
| 10.255.20.99 | 10.255.20.99/32 | OSPF via SW-DC2 |
| 10.255.30.1 | 10.255.30.0/30 | OSPF — ECMP |
| 10.255.15.50 | 10.255.0.0/19 | Rejet via Null0 |
| 8.8.8.8 | 0.0.0.0/0 | pfSense |

Les routes plus spécifiques restent prioritaires sur la route de rejet grâce au Longest Prefix Match.

---

## Management & Routage asymétrique

Le management de SW-CORE repose sur une interface Loopback dédiée.

```text
interface loopback1
 ip address 10.255.0.99/32
```

Contrairement aux loopbacks des Catalyst 3850, cette interface n'est pas explicitement intégrée au processus OSPF.

### Problématique initiale

Dans une configuration précédente, SW-CORE disposait d'une SVI directement connectée au VLAN 99, partagé avec pfSense et le poste de management.

Cette configuration permettait au trafic retour de contourner pfSense, provoquant des déconnexions SSH intermittentes et l'apparition de messages ICMP Redirect.

### Solution mise en place

- Suppression de la SVI VLAN 99 sur SW-CORE.
- Utilisation de loopbacks de management sur les équipements de niveau 3.
- Utilisation du réseau de transit `192.168.50.0/30`.
- Configuration des routes statiques nécessaires sur pfSense.
- Configuration d'une route de retour vers le réseau de management sur SW-CORE.

Cette modification a permis de rétablir un chemin symétrique à travers le firewall et de stabiliser les sessions SSH.

**Rapport de troubleshooting**

[Asymmetric Routing — SSH Disconnections, ICMP Redirects & pfSense Stateful Firewall](../../../../../Troubleshooting/2026-12-10-asymmetric-routing/README.md)

---

## Sécurité & Durcissement

L'accès aux services d'administration du Grandstream est restreint au poste de management au moyen de l'ACL `MGMT_ONLY`.

| Mécanisme | Implémentation |
|---|---|
| Management ACL | Adresse source autorisée 192.168.99.50/32 |
| SSH | TCP/22 |
| HTTPS | TCP/443 |
| DHCP Snooping | VLANs 10 et 100 |
| Dynamic ARP Inspection | VLANs 10 et 100 |
| Port Security | Interfaces d'accès concernées |
| Sticky MAC Learning | Apprentissage des adresses MAC sécurisées |
| Restrict Mode | Filtrage des trames en violation |
| Spanning Tree | Prévention des boucles de niveau 2 |
| BPDU Guard | Protection des interfaces Edge concernées |
| VLAN 999 | Isolation des ports inutilisés |
| LLDP | Désactivé |
| Timeout SSH et console | 60 minutes |

### Synchronisation horaire

SW-CORE utilise pfSense comme serveur de référence pour la synchronisation horaire via SNTP.

```text
sntp host 192.168.99.1 port 123
```

La synchronisation horaire facilite la corrélation des événements entre les différents équipements lors des investigations réseau.

---

## Fichiers de configuration

La configuration publiée a été nettoyée afin de retirer les informations d'authentification et de masquer les identifiants matériels sensibles.

Elle est destinée à la documentation technique du laboratoire et ne constitue pas une sauvegarde complète permettant une restauration intégrale de l'équipement.

[Consulter la configuration de SW-CORE](Configs/show_running-config_SW-CORE.txt)