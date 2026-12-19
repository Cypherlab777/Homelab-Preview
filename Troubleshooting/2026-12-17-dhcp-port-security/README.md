# 🔧 Troubleshooting — Échec d'attribution DHCP causé par des violations Port Security

**Date :** 17 décembre 2026  
**Environnement :** Homelab personnel  
**Catégorie :** Réseau / DHCP / Port Security / Troubleshooting  
**Statut :** Résolu — Attribution d'un bail DHCP validée sur Gi1/0/13 de SW-A1  
**Cause racine :** Confirmée — L'adresse MAC de l'adaptateur était toujours sécurisée sur Gi1/0/1 dans le VLAN 110  
**Dernière mise à jour :** 19 décembre 2026

## TL;DR

- **Symptôme** — L'attribution DHCP fonctionnait sur Gi1/0/1 mais échouait sur Gi1/0/2 et Gi1/0/13.
- **Preuve** — Gi1/0/13 comptabilisait 107 violations malgré l'absence d'adresse MAC sécurisée sur cette interface.
- **Cause racine** — L'adresse MAC de l'adaptateur USB-Ethernet était toujours associée à Gi1/0/1 lorsque j'ai déplacé celui-ci vers une autre interface.
- **Action corrective** — Suppression des entrées de la table d'adresses MAC et de Port Security sur SW-A1.
- **Statut** — Gi1/0/13 a correctement appris l'adresse MAC et le client a obtenu l'adresse IPv4 `172.16.110.16`. Le compteur de violations est resté stable lors des tests suivants.

## Chronologie rapide

| Phase | Événement |
|---|---|
| Détection | Observation de messages DHCP Discover répétés après le déplacement de l'adaptateur entre plusieurs ports d'accès. |
| Investigation | Analyse des captures Wireshark et des compteurs de violations Port Security. |
| Identification | Identification de l'association Sticky toujours présente sur Gi1/0/1. |
| Résolution | Suppression des entrées de la table d'adresses MAC et de Port Security. |
| Validation | Attribution DHCP réussie sur Gi1/0/13 et stabilisation du compteur de violations. |


## 1. Network Environment

The incident occurred during connectivity tests on a Cisco Catalyst 2960-X access switch (SW-A1), following the implementation of Port Security within a multi-vendor OSPF architecture.

The client workstation was connected through a USB-to-Ethernet adapter and moved between several access ports assigned to VLAN 110 (USERS).

Port Security was configured with sticky MAC address learning, a maximum of one secure MAC address per interface and the `restrict` violation mode.

DHCP services for VLAN 110 were provided by SW-DC1, a Cisco Catalyst 3850 acting as the default gateway for the subnet.

### DHCP Failure and Port Security Violations

![DHCP Failure and Port Security Troubleshooting](./Images/DHCP-Port-Security-EN.png)

*Comparison of DHCP behavior before and after clearing the MAC address table and Port Security entries on SW-A1.*


| Composant | Configuration / Rôle |
|---|---|
| SW-A1 | Cisco Catalyst 2960-X — Switch d'accès |
| Gi1/0/1, Gi1/0/2, Gi1/0/13 | VLAN 110 — Apprentissage Sticky — Maximum d'une adresse MAC sécurisée par port — Mode de violation `restrict` |
| SW-DC1 | Cisco Catalyst 3850 — Serveur DHCP du VLAN 110 — `172.16.110.1` |
| Client | Adaptateur USB-Ethernet — `00e0.4c3c.7730` — Capture Wireshark sur `Ethernet 4` |

**Comportement attendu** — Un client autorisé connecté à un port d'accès appartenant au VLAN 110 doit pouvoir obtenir un bail DHCP dans le sous-réseau `172.16.110.0/24`.

## 2. Symptômes

- Sur [Gi1/0/1](Screenshots/DHCP_G1_SUCCESS.png), le client obtient correctement l'adresse IPv4 `172.16.110.16`.
- Sur [Gi1/0/2](Screenshots/DHCP_G2_FAIL.png) et Gi1/0/13, ce même client ne parvient pas à obtenir de bail DHCP.
- L'interface Gi1/0/13 reste opérationnelle et affiche un statut `Secure-up` malgré l'échec de l'attribution DHCP.

## 3. Investigation

### Étape 1 — Comparaison des captures Wireshark

**Action** — J'ai utilisé le même adaptateur USB-Ethernet sur les trois interfaces et appliqué le filtre d'affichage `dhcp` dans Wireshark afin de comparer les échanges DHCP.

![Échec DHCP sur Gi1/0/13 avant la correction](Screenshots/DHCP_G13_FAIL.png)

**Résultat** — Sur une période d'environ 130 secondes, le client envoie plusieurs messages DHCP Request, suivis de messages DHCP Discover répétés.

Aucun message DHCP Offer ou DHCP ACK n'est visible dans la capture.

Cette première observation confirme l'échec de l'échange DHCP. La capture réalisée côté client ne permet toutefois pas de déterminer à quel niveau les paquets sont supprimés.

### Étape 2 — Vérification des adresses MAC sécurisées

**Action** — La consultation des [compteurs de violations Port Security](Screenshots/SHOW_PORT_SECURITY_VIOLATION_COUNT.png) révèle 267 violations sur Gi1/0/2, contre aucune sur Gi1/0/1.

Plusieurs autres interfaces présentent également un nombre important de violations.

J'ai ensuite vérifié la table des adresses MAC sécurisées afin d'identifier l'interface sur laquelle l'adresse MAC de l'adaptateur avait été apprise.

**Commande utilisée**

`show port-security address`

![Table des adresses MAC sécurisées de SW-A1](Screenshots/SHOW_PORT_SECURITY_ADDRESS.png)

**Résultat** — L'adresse MAC `00e0.4c3c.7730` est toujours enregistrée sur Gi1/0/1 dans le VLAN 110 avec le type `SecureSticky`.

L'association entre cette adresse MAC et son interface d'origine est donc toujours présente après le déplacement physique de l'adaptateur.

### Étape 3 — Corrélation entre les violations et l'adresse MAC de l'adaptateur

**Action** — J'ai vérifié en détail l'état de Port Security sur Gi1/0/13 afin d'identifier la dernière adresse MAC source ayant provoqué une violation ainsi que le VLAN associé.

**Commande utilisée**

`show port-security interface gigabitEthernet 1/0/13`

![État détaillé de Port Security sur Gi1/0/13](Screenshots/SHOW_PORT_SECURITY_G13.png)

**Résultat** — Le champ `Last Source Address:Vlan` indique `00e0.4c3c.7730:110`, ce qui correspond exactement à l'adresse MAC précédemment identifiée sur Gi1/0/1.

Plusieurs éléments sont particulièrement significatifs.

| Paramètre | Valeur |
|---|---|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Restrict |
| Maximum MAC Addresses | 1 |
| Total MAC Addresses | 0 |
| Sticky MAC Addresses | 0 |
| Last Source Address:Vlan | 00e0.4c3c.7730:110 |
| Security Violation Count | 107 |

**Gi1/0/13 comptabilise 107 violations alors qu'aucune adresse MAC sécurisée n'est enregistrée sur cette interface.**

La limite maximale d'adresses MAC autorisées sur Gi1/0/13 n'est donc pas atteinte.

La corrélation entre les deux sorties de commandes permet d'identifier l'association Sticky toujours présente sur Gi1/0/1 comme étant à l'origine des violations.

## 4. Actions correctives

- Suppression des entrées de la table d'adresses MAC sur SW-A1.
- Suppression des entrées Port Security sur SW-A1.
- Nouvelle tentative d'attribution DHCP sur Gi1/0/13 avec le même adaptateur USB-Ethernet.
- Vérification de l'apprentissage de l'adresse MAC et de l'évolution du compteur de violations à l'aide de la commande `show port-security`.

## 5. Analyse de la cause racine

### Cause confirmée

Lors des premiers tests, l'adresse MAC de l'adaptateur USB-Ethernet a été apprise dynamiquement grâce au mécanisme Sticky de Port Security sur Gi1/0/1.

Lorsque j'ai déplacé cet adaptateur vers une autre interface sécurisée appartenant au même VLAN, son adresse MAC était toujours associée à son interface d'origine.

SW-A1 a alors détecté la présence d'une adresse MAC déjà sécurisée sur une autre interface du même VLAN et a déclenché des violations Port Security.

### Comportement observé

Les interfaces étant configurées en mode de violation `restrict`, les trames provenant de l'adresse MAC en violation étaient supprimées tandis que les interfaces restaient opérationnelles.

Ce comportement explique les différents symptômes observés.

- Les messages DHCP Discover et DHCP Request étaient visibles dans Wireshark côté client.
- Aucun message DHCP Offer ou DHCP ACK n'était reçu par le client.
- Le compteur de violations Port Security augmentait.
- L'interface conservait son statut `Secure-up`.

Le client continuait donc à émettre ses requêtes DHCP alors que le switch d'accès supprimait les trames concernées.

### Corrélation avec les violations observées sur les autres interfaces

Lors des tests de connectivité, le même adaptateur USB-Ethernet a été successivement connecté à plusieurs interfaces sécurisées du switch.

Les échecs d'attribution DHCP rencontrés sur plusieurs de ces interfaces, les compteurs de violations élevés et le maintien de l'association Sticky sur Gi1/0/1 présentent une forte corrélation avec les déplacements successifs de l'adaptateur.

Le comportement observé sur Gi1/0/13, pour lequel l'adresse MAC responsable des violations a été formellement identifiée, renforce l'hypothèse qu'une part importante des violations enregistrées sur les autres interfaces testées résulte du même mécanisme.

L'origine de chaque violation individuelle n'a toutefois pas été vérifiée sur l'ensemble des interfaces.

## 6. Validation et statut

Après la suppression des entrées concernées, j'ai renouvelé le test DHCP sur Gi1/0/13 avec le même adaptateur USB-Ethernet.

![Attribution DHCP réussie sur Gi1/0/13 après la correction](Screenshots/DHCP_G13_SUCCESS_AFTER_CLEAR_PORT_SECURITY.png)

La capture Wireshark montre désormais un échange DHCP DORA complet après une retransmission du message Discover.

| Trame | Message DHCP | Source | Destination |
|---|---|---|---|
| 81 | Discover | 0.0.0.0 | 255.255.255.255 |
| 82 | Offer | 172.16.110.1 | 172.16.110.16 |
| 83 | Request | 0.0.0.0 | 255.255.255.255 |
| 84 | ACK | 172.16.110.1 | 172.16.110.16 |

Les quatre messages partagent le même Transaction ID `0x4a26af41`.

Le serveur DHCP hébergé sur SW-DC1 a correctement attribué l'adresse IPv4 `172.16.110.16` au client.

| Vérification | Résultat observé | Statut |
|---|---|---|
| Attribution DHCP sur Gi1/0/13 | Échange DORA complet et attribution de l'adresse `172.16.110.16`. | Résolu |
| Apprentissage de l'adresse MAC | Une adresse MAC sécurisée apprise sur Gi1/0/13. | Confirmé |
| Tests supplémentaires | Le compteur de violations reste stable à 110. | Confirmé |

## 7. Tableau récapitulatif

Évolution des compteurs Port Security sur Gi1/0/13 au cours de l'investigation.

| Étape | Adresses MAC sécurisées | Violations | Observation |
|---|---:|---:|---|
| [Avant les tests DHCP](./Screenshots/SHOW_PORT_SECURITY_G13_BEFORE_DHCP.png) | 0 | 0 | État initial de l'interface. |
| [Après les tentatives DHCP infructueuses](Screenshots/SHOW_PORT_SECURITY_G13_AFTER_DHCP.png) | 0 | 95 | Augmentation du compteur de violations sans apprentissage de l'adresse MAC. |
| Pendant l'investigation | 0 | 107 | Identification de l'adresse MAC déjà sécurisée sur Gi1/0/1. |
| [Après correction et attribution DHCP](Screenshots/SHOW_PORT_SECURITY_AFTER_DHCP_SUCCESS_COUNT.webp) | 1 | 110 | Apprentissage de l'adresse MAC et attribution réussie d'un bail DHCP. |

Le compteur de violations est resté stable à 110 lors des tests suivants.

La présence de violations historiques dans le compteur est compatible avec le rétablissement du service. L'élément déterminant est l'absence de nouvelles violations lors des tentatives suivantes.

## 8. Enseignements tirés

- Une interface disposant encore de sa capacité maximale d'apprentissage peut déclencher une violation si l'adresse MAC source est déjà sécurisée sur une autre interface du même VLAN.

- Le mode `restrict` de Port Security peut provoquer une perte de connectivité tout en maintenant l'interface dans un état opérationnel.

- Une capture Wireshark réalisée côté client permet d'observer les messages émis localement, mais ne garantit pas que ces derniers sont effectivement transmis par le switch.

- La comparaison des compteurs avant et après chaque test permet de distinguer les violations historiques des violations toujours actives.

- Le compteur Port Security comptabilise les violations indépendamment du protocole concerné. Les 110 violations observées ne correspondent donc pas nécessairement à 110 tentatives DHCP infructueuses.

- Lors du déplacement d'un équipement entre plusieurs interfaces sécurisées, il est important de vérifier les associations MAC existantes dans la table Port Security du switch.

- Un échec d'attribution DHCP peut avoir pour origine un mécanisme de sécurité de couche 2. La vérification des mécanismes de sécurité du switch d'accès fait donc partie intégrante du diagnostic.

## Références

- [SW-A1 — Configuration du switch d'accès et Port Security](../../Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/Configs/Cisco/SW-A1/README.md)
- [SW-DC1 — Interfaces VLAN et services DHCP](../../Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/Configs/Cisco/SW-DC1/README.md)