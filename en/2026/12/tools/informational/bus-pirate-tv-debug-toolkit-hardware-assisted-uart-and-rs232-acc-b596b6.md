# Bus Pirate TV Debug Toolkit: Hardware-Assisted UART and RS232 Access on Samsung Tizen Sets

![Bus Pirate TV Debug Toolkit: Hardware-Assisted UART and RS232 Access on Samsung Tizen Sets](bus-pirate-tv-debug-toolkit-hardware-assisted-uart-and-rs232-acc-b596b6.png)

# Bus Pirate TV Debug Toolkit: Hardware-Assisted UART and RS232 Access on Samsung Tizen Sets

Published through the Sploitus exploit aggregator, this repository is described by its author as a "clean, standalone copy of the final working TV exploit" for a 2017 Samsung Tizen television. Read closely, it is less a weaponised exploit than a **hardware-assisted debug-access toolkit**: a set of small Python helpers plus a Bus Pirate 6 script that automate the sequence needed to obtain a serial console on a set whose main application no longer boots. The reference unit fails because partition 21 (`/opt`) does not mount, logged as `fsm build error (mmcblk0p21,ret:-22)`, so the TV never reaches its main application.

There is no memory-corruption primitive in the material, no network vector, and no CVE. The access path is physical, and every stage is gated behind hands-on contact with the board.

## What the toolkit contains

| File | Purpose |
| --- | --- |
| `tv_debug_on.py` | Sends the Bus Pirate IR script (`MUTE 3 6 9 EXIT`) to enable TV debug mode. |
| `irdebug.scr` | Bus Pirate IR script for `MUTE 3 6 9 EXIT`; copied to the Bus Pirate drive. |
| `tv_rs232_debug.py` | Sets the TV "RS232 jack" setting to Debug (0) once over BPIO2. |
| `tv_payload.py` | Generates the TV payload on stdout (UART-ready by default). |
| `buspirate_wrapper.py` | Resets the TV through Bus Pirate 6 BPIO2, navigates the menu, sends the generated payload and prints the UART stream. |
| `emu.py` | Runs the TV-style payload against a root filesystem under qemu-arm + bwrap. |

## Reference target profile

The reproduction is tied to one concrete configuration, and the source makes no claim that it generalises further:

| Item | Value |
| --- | --- |
| TV | Samsung UE55MU6655U, 55", 2017 platform |
| SoC / CPU | Samsung Kant-M SDP1601; 4x Cortex-A57, 32-bit system |
| RAM | About 2 GB (boots the `sdp1601-2G` configuration) |
| eMMC | 8 GB; p19 active rootfs, p21 is `/opt` (VDFS, 4.44 GB, damaged) |
| Software | Tizen 3.0.0, Linux 4.1.10, glibc 2.20-2014.11, libdbus 3.14.6; UEP signatures, Smack, partial ASLR |
| Serial | `/dev/ttyS0`, 115200 8N1, 3.3 V; use MICOM or DEBUG connector, never both |
| Codes | kernel/input unlock `20175686`; debug menu code `20089999` |

## Stage 1 — enabling debug mode over IR

Debug mode provides full logs and lasts a single boot, so the step is repeated before each test. The Bus Pirate drives the TV's IR receiver directly with a stored script.

- Wiring: `IO0 -> 1 kOhm -> TV IR pin`, `GND -> GND`.
- Disconnect `IO4`, `IO5` and `VOUT`.
- Copy `irdebug.scr` to the root of the Bus Pirate `BUS_PIRATE6` drive.
- Let the TV run for roughly 30 seconds before sending.

```bash
./tv_debug_on.py -y
```

`tv_debug_on.py` talks to the Bus Pirate terminal port (the `...-if00` interface), explicitly not BPIO2.

## Stage 2 — UART wiring

- `IO4 -> 1 kOhm -> TV RX`
- `IO5 <- TV TX`
- `GND -> GND`; `VOUT` not connected.
- Use MICOM or DEBUG, never both at the same time.

## Stage 3 — the RS232 jack setting (one-shot)

The "RS232 jack" setting is written to EEPROM byte `0x3E5F` as Debug (0) by sending the frame `1F 08 83 00 8B` at 9600 baud. The included script reproduces it:

```bash
./tv_rs232_debug.py -y
```

It uses the serial wiring and BPIO2, resets the TV through IO7, and repeats the frame every 0.6 s from 4.0 s to 9.0 s after the first TV byte. It expects the reply `OpCode[0X83] Result[1]` (raw `1F 0C 83 01 8E`); on the next boot the port reports `RS232 is 0` and stays at 115200, with `TIFADaemon` no longer switching it back to 9600.

The author flags this as effectively one-shot: the first frame also resets picture, sound and four factory items, so it should not be re-run unless needed.

## Stage 4 — unlocking serial input on every boot

About 10 seconds after power-on, the console accepts two codes, each terminated with a carriage return (`0x0D`):

```text
20175686<CR>   unlock code (SELP_ENABLE on the kernel command line)
20089999<CR>   opens the VDTizen Debug Menu
```

After the unlock, the kernel passes only `0-9`, `A-F`, space, backspace and Enter. Any other character must be prefixed with Ctrl-V (`0x16`) to survive the filter. `~~bye` re-locks the input.

## Payload generation and delivery

`tv_payload.py` emits a payload encoded for the TV serial port at 115200 8N1 with CR line endings. The default command is `id;ls;id`:

```bash
./tv_payload.py "id;ls;id" > payload.bin
```

`buspirate_wrapper.py` then performs the reset via BPIO2, navigates the menu, submits both unlock codes with the Ctrl-V quoting handled automatically, sends the payload and prints the resulting UART stream.

## Offline testing with emu.py

One of the more practical components is `emu.py`, which runs the TV-style payload against a root filesystem under qemu-arm plus bwrap. That allows the payload path to be exercised without touching hardware — useful for research, regression checking and for defenders who want to observe behaviour in a contained environment.

## Prerequisites and environment

The source does not document a package, install target or dependency list. What it does establish is the operational environment: a Bus Pirate 6 with its `BUS_PIRATE6` mass-storage drive and terminal interface, series resistors of 1 kOhm on the IR and RX lines, a 3.3 V UART, and Python scripts run from the repository directory. `emu.py` additionally expects qemu-arm and bwrap to be present on the host. Anything beyond that would be inference.

## Constraints worth knowing

- Debug mode is single-boot; a power cycle clears it.
- The kernel input filter rejects most characters unless Ctrl-V quoting is applied.
- Timing matters: unlock codes around 10 seconds after power-on, RS232 frames between 4.0 s and 9.0 s after the first TV byte.
- The EEPROM change is persistent and carries documented side effects on picture, sound and factory calibration.
- The source does not state the privilege level of the resulting shell, nor whether access survives a reboot beyond the documented EEPROM flag. Given UEP signature enforcement and Smack, the practical ceiling is not established in the material.

## How it compares to alternatives

The source does not benchmark this toolkit against other hardware debug approaches, and it does not describe generic Bus Pirate tooling for other targets, so no comparative claim can be made from the available context. What can be said is structural: the automation lives in Python helpers on the host, while the Bus Pirate 6 acts as the physical bridge — the terminal interface is used for the IR step, and BPIO2 for the RS232 frame and TV reset. The `emu.py` harness is the one component that decouples testing from the hardware entirely.

## Source

The material analysed here is the aggregator listing at https://sploitus.com/exploit?id=73525A9A-3D4C-52A6-84F3-1F989E798FAA&utm_source=rss&utm_medium=rss, which carries the full README. The listing shows no CVE identifier, no vendor advisory, no patch or fixed version, and no independent reproduction; the aggregator's own scoring notes the absence of linked vulnerability records. The publication timestamp shown on the listing should be treated as unreliable metadata until confirmed.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=bus-pirate-tv-debug-toolkit-hardware-assisted-uart-and-rs232-acc-b596b6)

#BusPirate #hardware_hacking #UART #Tizen #embedded_security #security_tools