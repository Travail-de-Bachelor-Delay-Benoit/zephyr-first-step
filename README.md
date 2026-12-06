# Test applications: Nanostack on Zephyr

> **Archived.** This repository is the snapshot of the applications used in the bachelor thesis. Its `west.yml` still fetches the archived [thesis version of the module](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack). Active development continues at [Karilla/zephyr-nanostack](https://github.com/Karilla/zephyr-nanostack), and [Karilla/zephyr-nanostack-sample](https://github.com/Karilla/zephyr-nanostack-sample) is the starting point for new applications.

Demonstration and validation applications of the [zephyr-nanostack](https://github.com/Karilla/zephyr-nanostack) module, developed for the bachelor thesis *"Porting the Nanostack (Wi-SUN) communication stack to Zephyr RTOS"* (HEIG-VD, 2025-26, Benoît Delay).

| Application | Board | Bridge | Role |
|---|---|---|---|
| `app_ethernet` | `stm32f769i_disco` | Ethernet | Wired validation: SLAAC, ping6, TCP server |
| `app_border_router` | `cc1352p7_lp` | Sub-GHz radio | Wi-SUN border router, EAP-TLS authenticator, UDP server |
| `app_device_node` | `cc1352p7_lp` | Sub-GHz radio | Wi-SUN node, EAP-TLS supplicant, UDP client |

## Status

Validated on hardware (2026-12-06):

- **Ethernet**: SLAAC, ping6 < 1 ms, TCP server.
- **Wi-SUN**, between two LP-CC1352P7-4:
  - full join, from state 1/5 to 5/5 (EAP-TLS, 4-way handshake, RPL, address registration);
  - UDP both ways: 32/32 datagrams, 41 ms average round trip;
  - no assertion, no error.

## Setup

This repository is a **west manifest**: it pins the validated Zephyr revision, the required modules and the `zephyr-nanostack` module.

```sh
west init -m https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-first-step --mr master nanostack-ws
cd nanostack-ws
west update
git -C zephyr apply ../zephyr-first-step/patches/zephyr/*.patch
```

Resulting workspace:

```
nanostack-ws/
├── zephyr-first-step/            # this repository (apps + manifest + patches)
├── zephyr/                       # Zephyr ccfd5efa09f, with the patches applied
└── modules/
    ├── lib/zephyr-nanostack/     # the Nanostack module
    ├── hal/ti/, hal/stm32/, ...
    └── crypto/mbedtls-3.6/, ...
```

Requirements: the [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html) (tested with 1.0.0), and `west` with the Zephyr Python dependencies (`pip install -r zephyr/scripts/requirements.txt`).

### Zephyr patches

The Wi-SUN radio on TI CC13xx needs Zephyr fixes that are not upstream yet:

| Patch | Fix | Without it |
|---|---|---|
| `0001-boards-ti-common-…` | The SKY13317 antenna switch stays under RF core control | No path to the antenna: nothing is received |
| `0002-drivers-ieee802154-cc13xx_cc26xx_subg-…` | SUN FSK frames up to 2047 bytes; RX entries given back to the RF core when the allocation fails; channel 0 at 433.92 MHz (see below) | The join stops at the authentication, or the radio eventually stops receiving |
| `0003-net-l2-ieee802154-…` | Fragmented packets are dropped instead of triggering an assertion | Assertion failure with `CONFIG_ASSERT=y` |

**Frequency**: the sub-GHz port of the **LP-CC1352P7-4** is matched for 433 MHz, not 868 MHz. Patch 0002 therefore puts channel 0 at 433.92 MHz (`CC13XX_SUBG_TEST_433MHZ`), which is not a Wi-SUN configuration. For an **LP-CC1352P7-1** (868 MHz), remove the `#define CC13XX_SUBG_TEST_433MHZ 1` line in the driver.

## Build and flash

From `nanostack-ws/`:

```sh
west build -p always -b stm32f769i_disco  zephyr-first-step/app_ethernet      -d build/ethernet
west build -p always -b cc1352p7_lp       zephyr-first-step/app_border_router -d build/br
west build -p always -b cc1352p7_lp       zephyr-first-step/app_device_node   -d build/node

west flash -d build/br   --serial <serial number of the border router probe>
west flash -d build/node --serial <serial number of the node probe>
```

The serial number of each XDS110 probe is shown by `ls /dev/serial/by-id/`. Serial console: 115200 baud.

**OpenOCD**: the OpenOCD shipped with the Zephyr SDK does not recognize the CC1352P7. It expects a CC13x2, and `west flash` fails with `JTAG tap: cc13x2.jrc expected … 0x0bb4102f`. Use a recent OpenOCD built from source, which has the `cc26x2x7` target:

```sh
west flash -d build/br --serial <probe> \
    --openocd /path/to/openocd/src/openocd --openocd-search /path/to/openocd/tcl
```

To use another copy of `zephyr-nanostack` (module development), add `-- -DEXTRA_ZEPHYR_MODULES=/path/to/zephyr-nanostack` to the `west build` command.

## app_ethernet

Validates the Nanostack over the Ethernet bridge:

- IPv6 autoconfiguration (SLAAC), with the obtained addresses printed;
- answers to `ping6`;
- TCP server on port **12345**, which sends `Compteur: N` every second to the connected client.

```sh
ping -6 <board_ipv6_address>%<interface>
nc -6 <board_ipv6_address> 12345
```

## app_border_router

Wi-SUN border router:

- EU regulatory domain, mode 1a, **fixed channel 0**, network `Wi-SUN-Network`, PAN ID `0x1234`;
- **test** certificates (`wisun_certificates.h` from the module): root and server certificates;
- UDP socket on port **12345**: answers `ACK BR: Recu '<message>'` to every datagram.

## app_device_node

Wi-SUN node:

- same radio settings as the border router; test certificates: root and client certificates;
- prints the join state (1/5 to 5/5) every 3 s;
- once connected, sends `Ping Unicast #N de Node` over UDP to the border router every 3 s.

### Wi-SUN test scenario

1. Flash both boards, then unplug and replug them to start on a clean power-up.
2. On the node, the join state progresses:
   - 1: discovery;
   - 2: EAP-TLS authentication, which takes a few seconds because of the software ECC computations;
   - 3: PAN configuration;
   - 4: RPL routing;
   - 5: operational.

   Allow 2 to 4 minutes, because of the random delays of the protocol.
3. In state 5, the border router prints the received datagrams and the node prints the `ACK BR` replies.

The Nanostack traces go through the Zephyr logging subsystem (`nanostack` module). For more detail, add `CONFIG_NANOSTACK_LOG_LEVEL_DBG=y` to `prj.conf`.

## Memory footprint

Zephyr `ccfd5efa09f` with the patches, Zephyr SDK 1.0.0:

| Application | Flash | RAM |
|---|---|---|
| `app_ethernet` | 357 KiB | 63 KiB |
| `app_border_router` | 606 KiB (86 %) | 132 KiB (92 %) |
| `app_device_node` | 604 KiB (86 %) | 132 KiB (92 %) |

## Limitations

- **Single channel, no frequency hopping**: the network is not Wi-SUN FAN compliant.
- **Public test certificates**: never use them in production.
- See the [zephyr-nanostack](https://github.com/Karilla/zephyr-nanostack) README for the other limitations of the port.
