# Applications de test : Nanostack sur Zephyr

Applications de démonstration et de validation du module [zephyr-nanostack](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack), développées dans le cadre du Travail de Bachelor *« Portage de la pile de communication Nanostack (Wi-SUN) sur Zephyr RTOS »* (HEIG-VD, 2025-26, Benoît Delay).

| Application | Carte | Pont | Rôle |
|---|---|---|---|
| `app_ethernet` | `stm32f769i_disco` | Ethernet | Validation filaire : SLAAC, ping6, serveur TCP |
| `app_border_router` | `cc1352p7_lp` | Radio sub-GHz | Routeur de bordure Wi-SUN (6LBR), authentificateur EAP-TLS |
| `app_device_node` | `cc1352p7_lp` | Radio sub-GHz | Nœud Wi-SUN (6LN), supplicant EAP-TLS, client UDP |

## Prérequis

- Un workspace west Zephyr (le Zephyr SDK 1.0.0 a été utilisé).
- Le module `zephyr-nanostack` cloné localement.
- Pour les applis Wi-SUN : deux cartes TI **LP-CC1352P7**.

Chaque `CMakeLists.txt` référence le module par un chemin absolu. Adapte-le à ta machine :

```cmake
list(APPEND ZEPHYR_EXTRA_MODULES /chemin/vers/zephyr-nanostack)
```

## Compilation et flash

```sh
export ZEPHYR_BASE=/chemin/vers/zephyr

west build -p always -b stm32f769i_disco app_ethernet  -d app_ethernet/build
west build -p always -b cc1352p7_lp app_border_router  -d app_border_router/build
west build -p always -b cc1352p7_lp app_device_node    -d app_device_node/build

west flash -d app_border_router/build
```

Console série : 115200 bauds.

## app_ethernet

Valide la Nanostack au-dessus du pont Ethernet (`bridge_l2.c`) :

- autoconfiguration IPv6 (SLAAC) et affichage des adresses obtenues ;
- réponse aux `ping6` ;
- serveur TCP sur le port **12345**, qui envoie `Compteur: N` toutes les secondes au client connecté.

Pour tester, relie la carte au PC en Ethernet, puis :

```sh
ping -6 <adresse_ipv6_carte>%<interface>
nc -6 <adresse_ipv6_carte> 12345
```

Latence mesurée : 0.68 ms en moyenne en link-local, et environ 60 ms avec les traces de débogage activées.

## app_border_router

Routeur de bordure Wi-SUN :

- bootstrap `NET_6LOWPAN_BORDER_ROUTER` / `NET_6LOWPAN_WS`, avec un backbone Ethernet factice (`eth0`) ;
- domaine réglementaire EU, mode 1a, **canal 0 fixe** (868.3 MHz) ;
- nom de réseau `Wi-SUN-Network`, PAN ID `0x1234` ;
- certificats de test (`wisun_certificates.h`) : racine + certificat serveur ;
- socket UDP sur le port **12345** : répond `ACK BR: Recu '<message>'` à chaque datagramme reçu.

## app_device_node

Nœud Wi-SUN :

- bootstrap `NET_6LOWPAN_ROUTER` / `NET_6LOWPAN_WS`, avec les mêmes paramètres radio que le routeur de bordure ;
- certificats de test : racine + certificat client ;
- affiche l'état du join Wi-SUN (1/5 à 5/5) toutes les 3 s ;
- une fois connecté, envoie `Ping Unicast #N de Node` en UDP à son parent (le routeur de bordure) toutes les 3 s.

### Scénario de test Wi-SUN

1. Flashe `app_border_router` sur la première carte et démarre-la.
2. Flashe `app_device_node` sur la seconde carte.
3. Sur le nœud, l'état du join doit progresser :
   - 1 : découverte ;
   - 2 : authentification EAP-TLS, qui prend quelques secondes à cause des calculs ECC logiciels ;
   - 3 : configuration PAN ;
   - 4 : routage RPL ;
   - 5 : opérationnel.
4. Une fois l'état 5 atteint, le routeur de bordure affiche les paquets UDP reçus et le nœud reçoit les réponses `ACK BR`.

## Empreinte mémoire

Mesures du rapport. Avec mbedTLS 3.6 intégré, les applis Wi-SUN occupent maintenant environ 578 Ko de Flash et 107 Ko de RAM.

| Application | Flash | RAM |
|---|---|---|
| `app_ethernet` | 355 Ko | 74 Ko |
| `app_border_router` | 517 Ko | 120 Ko |
| `app_device_node` | 513 Ko | 120 Ko |

## Limitations

- Restriction au canal 0, parce que le pilote Zephyr des CC13xx ne gère pas les autres canaux européens.
- Le join Wi-SUN complet, avec les corrections faites après la défense, reste à valider sur le matériel.

Voir le README du module `zephyr-nanostack` pour le détail.
