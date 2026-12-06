# Applications de test : Nanostack sur Zephyr

Applications de démonstration et de validation du module [zephyr-nanostack](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack), développées dans le cadre du Travail de Bachelor *« Portage de la pile de communication Nanostack (Wi-SUN) sur Zephyr RTOS »* (HEIG-VD, 2025-26, Benoît Delay).

| Application | Carte | Pont | Rôle |
|---|---|---|---|
| `app_ethernet` | `stm32f769i_disco` | Ethernet | Validation filaire : SLAAC, ping6, serveur TCP |
| `app_border_router` | `cc1352p7_lp` | Radio sub-GHz | Routeur de bordure Wi-SUN, authentificateur EAP-TLS, serveur UDP |
| `app_device_node` | `cc1352p7_lp` | Radio sub-GHz | Nœud Wi-SUN, supplicant EAP-TLS, client UDP |

## État

Validé sur le matériel (06.12.2026) :

- **Ethernet** : SLAAC, ping6 < 1 ms, serveur TCP.
- **Wi-SUN**, entre deux LP-CC1352P7-4 :
  - join complet, de l'état 1/5 à 5/5 (EAP-TLS, 4-way handshake, RPL, enregistrement de l'adresse) ;
  - UDP dans les deux sens : 32 messages sur 32, aller-retour moyen de 41 ms ;
  - aucune assertion ni erreur.

## Mise en place

Ce dépôt est un **manifeste west** : il fixe la version de Zephyr validée, les modules nécessaires et le module `zephyr-nanostack`.

```sh
west init -m https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-first-step --mr master nanostack-ws
cd nanostack-ws
west update
git -C zephyr apply ../zephyr-first-step/patches/zephyr/*.patch
```

Le workspace obtenu :

```
nanostack-ws/
├── zephyr-first-step/            # ce dépôt (applis + manifeste + patchs)
├── zephyr/                       # Zephyr ccfd5efa09f, avec les patchs appliqués
└── modules/
    ├── lib/zephyr-nanostack/     # le module Nanostack
    ├── hal/ti/, hal/stm32/, ...
    └── crypto/mbedtls-3.6/, ...
```

Prérequis : le [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html) (testé avec la 1.0.0), et `west` avec les dépendances Python de Zephyr (`pip install -r zephyr/scripts/requirements.txt`).

### Patchs Zephyr

La radio Wi-SUN sur TI CC13xx nécessite des corrections de Zephyr, qui ne sont pas encore intégrées dans Zephyr lui-même :

| Patch | Correction | Sans elle |
|---|---|---|
| `0001-boards-ti-common-…` | Le commutateur d'antenne SKY13317 reste piloté par le cœur radio | Aucun chemin vers l'antenne : rien n'est reçu |
| `0002-drivers-ieee802154-cc13xx_cc26xx_subg-…` | Trames SUN FSK jusqu'à 2047 octets ; entrées de réception rendues au cœur radio quand l'allocation échoue ; canal 0 à 433,92 MHz (voir ci-dessous) | Le join bloque à l'authentification, ou la radio finit par ne plus rien recevoir |
| `0003-net-l2-ieee802154-…` | Les paquets fragmentés sont rejetés au lieu de déclencher une assertion | Arrêt sur assertion avec `CONFIG_ASSERT=y` |

**Fréquence** : le port sub-GHz de la **LP-CC1352P7-4** est adapté pour 433 MHz, pas pour 868 MHz. Le patch 0002 place donc le canal 0 à 433,92 MHz (`CC13XX_SUBG_TEST_433MHZ`), ce qui n'est pas une configuration Wi-SUN. Pour une **LP-CC1352P7-1** (868 MHz), supprimer la ligne `#define CC13XX_SUBG_TEST_433MHZ 1` dans le pilote.

## Compilation et flash

Depuis `nanostack-ws/` :

```sh
west build -p always -b stm32f769i_disco  zephyr-first-step/app_ethernet      -d build/ethernet
west build -p always -b cc1352p7_lp       zephyr-first-step/app_border_router -d build/br
west build -p always -b cc1352p7_lp       zephyr-first-step/app_device_node   -d build/node

west flash -d build/br   --serial <numéro de série de la sonde du routeur de bordure>
west flash -d build/node --serial <numéro de série de la sonde du nœud>
```

Le numéro de série de chaque sonde XDS110 est visible dans `ls /dev/serial/by-id/`. Console série : 115200 bauds.

Pour utiliser une autre copie de `zephyr-nanostack` (développement du module), ajouter à la commande `west build` : `-- -DEXTRA_ZEPHYR_MODULES=/chemin/vers/zephyr-nanostack`.

## app_ethernet

Valide la Nanostack au-dessus du pont Ethernet :

- autoconfiguration IPv6 (SLAAC) et affichage des adresses obtenues ;
- réponse aux `ping6` ;
- serveur TCP sur le port **12345**, qui envoie `Compteur: N` toutes les secondes au client connecté.

```sh
ping -6 <adresse_ipv6_carte>%<interface>
nc -6 <adresse_ipv6_carte> 12345
```

## app_border_router

Routeur de bordure Wi-SUN :

- domaine réglementaire EU, mode 1a, **canal 0 fixe**, réseau `Wi-SUN-Network`, PAN ID `0x1234` ;
- certificats de **test** (`wisun_certificates.h` du module) : racine et certificat serveur ;
- socket UDP sur le port **12345** : répond `ACK BR: Recu '<message>'` à chaque datagramme.

## app_device_node

Nœud Wi-SUN :

- mêmes paramètres radio que le routeur de bordure ; certificats de test : racine et certificat client ;
- affiche l'état du join (1/5 à 5/5) toutes les 3 s ;
- une fois connecté, envoie `Ping Unicast #N de Node` en UDP au routeur de bordure toutes les 3 s.

### Scénario de test Wi-SUN

1. Flasher les deux cartes, puis les débrancher et les rebrancher pour démarrer sur une alimentation propre.
2. Sur le nœud, l'état du join progresse :
   - 1 : découverte ;
   - 2 : authentification EAP-TLS, qui prend quelques secondes à cause des calculs ECC logiciels ;
   - 3 : configuration PAN ;
   - 4 : routage RPL ;
   - 5 : opérationnel.

   Comptez 2 à 4 minutes, à cause des délais aléatoires du protocole.
3. À l'état 5, le routeur de bordure affiche les datagrammes reçus, et le nœud affiche les réponses `ACK BR`.

Les traces de la Nanostack passent par le système de logs de Zephyr (module `nanostack`). Pour plus de détails, ajouter `CONFIG_NANOSTACK_LOG_LEVEL_DBG=y` au `prj.conf`.

## Empreinte mémoire

Zephyr `ccfd5efa09f` avec les patchs, Zephyr SDK 1.0.0 :

| Application | Flash | RAM |
|---|---|---|
| `app_ethernet` | 357 Ko | 63 Ko |
| `app_border_router` | 606 Ko (86 %) | 132 Ko (92 %) |
| `app_device_node` | 604 Ko (86 %) | 132 Ko (92 %) |

## Limitations

- **Canal unique, pas de saut de fréquence** : le réseau n'est pas conforme à Wi-SUN FAN.
- **Certificats de test publics** : ils ne doivent jamais être utilisés en production.
- Voir le README de [zephyr-nanostack](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack) pour les autres limitations du port.
