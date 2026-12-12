# STM32 CAN Switch Board

> STM32-based CAN switch board of the BME Solar Boat Team (KiCad hardware project).

## About the project

Steering-wheel switch node for the solar boat's CAN network. It reads four maintained switches (System ON, Motor ON, Bilge pump, Water cooling) and sends their state over CAN to the other boards. It is the counterpart of the throttle board and uses the same galvanically isolated CAN interface.

### Key features

- **Microcontroller (STM32):** STM32G431CBT6, 8 MHz crystal, SWD programming header.
- **Power supply:** 12 V input through a polyfuse, reverse-protection diode and SMAJ18A TVS; TSR 1-2450 buck to 5 V; AP2112K-3.3 LDO to 3.3 V. USB-C VBUS can also feed the 5 V rail.
- **Switch inputs / outputs:** 4 active-low switch inputs, each with a 4.7 kΩ pull-up, series resistor, 100 nF filter and BAT54S clamp; TPD4E05U06 ESD array; 4 function LEDs and 1 status LED.
- **CAN interface:** ISO1042DWVR isolated CAN transceiver powered from an R05CTE05S-R isolated DC/DC, 120 Ω termination with jumper, NUP2105L ESD protection.
- **Connectors / interfaces:** USB-C (USB 2.0), SWD, switch connector `J_SWITCH1`, CAN and 12 V power connector `J_CAN_PWR1`.

## Repository structure

```
STM32_CAN_SwitchBoard/
├── README.md
├── .gitignore
├── sbt_switch_can_board.kicad_pro
├── sbt_switch_can_board.kicad_sch
├── sym-lib-table / fp-lib-table      # project library tables
└── ...                               # symbol / footprint libraries, KiCad PCB (.kicad_pcb) when added
```

## Usage

- KiCad version: _10.0_
- Open the project: `sbt_switch_can_board.kicad_pro`
- Manufacturing files: see the [Releases](../../releases) page

## Contributors

| Name | GitHub |
|------|--------|
| Elsiyar Islyamova | [@elsiyar](https://github.com/elsiyar) |
| Gergely Kelecsényi | [@kelcsenyiger](https://github.com/kelcsenyiger) |

## Supervisor

| Name | GitHub |
|------|--------|
| Balázs Finaczy | [@Blaseus](https://github.com/Blaseus) |

---

**BME Solar Boat Team** · [github.com/BME-SBT](https://github.com/BME-SBT)
