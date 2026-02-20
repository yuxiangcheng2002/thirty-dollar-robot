# The $30 Swarm Robot

Deep research notes on building an autonomous, vision-equipped, wirelessly-networked two-wheeled robot for ~$30 — designed from the ground up for swarm deployment.

## What Is This?

Textbook-style research notes covering every subsystem of an ultra-cheap swarm robot: microcontroller selection, motor systems, camera vision, sensors, power, chassis, software architecture, and swarm communication protocols. Each chapter is 200-400 lines of detailed analysis with cost breakdowns, code examples, and design tradeoffs.

## Key Specs

| Spec | Value |
|------|-------|
| **Target cost** | $28-30/unit (single), $14-16/unit (at 200 qty) |
| **MCU** | ESP32-S3 + OV2640 camera |
| **Drive** | 2× N20 gear motors, DRV8833 H-bridge, differential steering |
| **Vision** | Color blob detection, line following, face detection (ESP-WHO) |
| **Swarm comm** | ESP-NOW (<1ms P2P), PainlessMesh/ESP-WiFi-Mesh for 50+ units |
| **Autonomy** | Obstacle avoidance, line following, formation control, flocking |
| **Battery** | Single 18650 Li-Ion, 3.5-5.8 hours runtime |

## Table of Contents

### Research Notes (`research/`)

1. [The $30 Robot Challenge](research/ch01-the-30-dollar-robot-challenge.md) — Survey of ultra-cheap robots, swarm platforms, cost analysis
2. [Microcontroller Selection](research/ch02-microcontroller-selection.md) — ESP32-S3 vs ESP32-CAM vs RP2040 vs STM32, pin assignments, memory architecture
3. [Coreless Motors & Drive Systems](research/ch03-coreless-motors-and-drive-systems.md) — N20 vs TT motors, DRV8833 vs TB6612, wheels, open-loop vs closed-loop
4. [Vision on a Budget](research/ch04-vision-on-a-budget.md) — OV2640 camera, color tracking, line following, WiFi streaming, visual swarm ID
5. [Sensors for Autonomy](research/ch05-sensors-for-autonomy.md) — IR proximity, MPU6050 IMU, line sensors, sensor fusion, swarm interference
6. [Power Systems](research/ch06-power-systems.md) — 18650 cells, TP4056 charging, LDO selection, runtime calculations
7. [Chassis & Structure](research/ch07-chassis-and-structure.md) — 3D printed vs PCB-as-chassis, motor mounting, swarm identification markers
8. [Software Architecture](research/ch08-software-architecture.md) — FreeRTOS tasks, ESP-NOW protocol, mesh networking, flocking/formation algorithms, scaling 2→200 robots
9. [Reference Designs](research/ch09-reference-designs.md) — Kilobot, e-puck, ESP32-CAM projects, Hackaday $25 robot, comparison matrix
10. [Complete BOM & Build Guide](research/ch10-complete-bom-and-build-guide.md) — Two BOM tiers, swarm cost scaling (20/50/100/200 units), assembly guide, sourcing

### Other Files

- [OUTLINE.md](OUTLINE.md) — Chapter outline and structure

## Swarm Scaling Summary

| Fleet Size | Cost/Unit | Total | Key Change |
|-----------|----------|-------|------------|
| 1 | $28-30 | $30 | Hand-wired, 3D printed chassis |
| 20 | $21-25 | $420-500 | Bulk AliExpress, shared chargers |
| 50 | $18-21 | $900-1,050 | PCB-as-chassis, JLCPCB fabrication |
| 100 | $17-19 | $1,700-1,900 | PCBA assembly, LCSC components |
| 200 | $14-16 | $2,800-3,200 | Alibaba wholesale, freight shipping |

## Communication Architecture

| Swarm Size | Protocol | Latency | Topology |
|-----------|----------|---------|----------|
| 2-20 | ESP-NOW broadcast | <1ms | Flat (all-to-all) |
| 20-50 | ESP-NOW + coordinator relay | 1-5ms | Star with elected coordinators |
| 50-200 | ESP-WiFi-Mesh + local ESP-NOW | 5-20ms | Tree with local P2P |

## License

These research notes are provided as-is for educational purposes. Referenced projects retain their original licenses.
