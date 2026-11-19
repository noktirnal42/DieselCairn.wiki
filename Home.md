# DieselCairn Field Guide

<img align="right" width="128" alt="DieselCairn cairn and datalink mark" src="https://raw.githubusercontent.com/noktirnal42/DieselCairn/codex/axlesignal-re300-rebuild/docs/wiki/assets/dieselcairn-mark.svg">

A workshop reference for diagnostics, protocol simulation, and bench hardware development for one 2009 International RE300 / PB305 school bus.

> **Target record:** 2009 International RE300 school bus, factory model PB305, MaxxForce DT, and an owner-reported Allison 3000 Series 3000PTS. Verify the transmission nameplate before target-specific service work. TCM identity, calibration, gear hardware, and VIN are not yet recorded here.

## Start here

| Goal | Guide |
|---|---|
| Understand the vehicle identity and remaining evidence | [Vehicle Identity](Vehicle-Identity) |
| Follow diagnostics and service workflows | [Workflows](Workflows) · [Diagnostics](Diagnostics) |
| Learn the J1939, J1708, and J1587 boundaries | [Protocols](Protocols) · [J1939](J1939) · [J1708-J1587](J1708-J1587) |
| Run the virtual bench and plan the physical simulator | [Simulator](Simulator) · [Simulator Options](Simulator-Options) |
| Build and test the adapter prototypes | [Hardware](Hardware) · [Build and Test](Build-and-Test) · [Firmware](Firmware) |
| Prepare a flash-project record and understand its limits | [Flash Studio](Flash-Studio) |
| Review sources and current implementation status | [References](References) · [Project Status](Project-Status) |

## Evidence and readiness

- **Owner-reported:** supplied by the vehicle owner; confirm against labels or records before using it for service decisions.
- **Verified source:** supported by a linked OEM document, standard reference, or vendor datasheet.
- **Simulator fixture:** synthetic test data; never a vehicle capture.
- **Bench validated:** requires saved hardware-in-loop evidence.
- **Vehicle validated:** requires evidence from this exact bus and an authorized service procedure. No feature currently has this status.

## System boundaries

```mermaid
flowchart LR
  APP[DieselCairn app] --> CAN[J1939 / CAN]
  APP --> J1587[J1587 message]
  J1587 --> J1708[J1708 physical link]
  CAN --> SIM[Separate bench nodes]
  J1708 --> SIM
  SIM -. isolated from vehicle .-> BUS[PB305 vehicle]
```

The desktop/mobile app currently supports labeled software fixtures. The physical J1708/J1587 simulator node and hardware-in-loop validation still need to be built. The current adapter prototype is not vehicle-ready and has no validated ECM/TCM write path.

## Useful links

- [Graphical field guide and instructions](https://noktirnal42.github.io/DieselCairn/)
- [Source repository](https://github.com/noktirnal42/DieselCairn)
- [Project README](https://github.com/noktirnal42/DieselCairn/blob/codex/axlesignal-re300-rebuild/README.md)
