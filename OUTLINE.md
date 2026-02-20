# The $30 Swarm Robot: Research Notes Outline

## Part I: Foundations
1. **The $30 Robot Challenge** — Survey of ultra-cheap robots, the swarm vision, cost patterns
2. **Microcontroller Selection** — ESP32-S3 vs ESP32-CAM vs RP2040 vs STM32 vs Arduino Nano
3. **Coreless Motors & Drive Systems** — N20 motors, DRV8833 driver, differential steering, wheels

## Part II: Sensing & Vision
4. **Vision on a Budget** — OV2640 camera, color blob detection, line following, neighbor ID
5. **Sensors for Autonomy** — IR proximity, IMU, line following, battery monitoring, sensor fusion

## Part III: Infrastructure
6. **Power Systems** — 18650 Li-Ion, TP4056 charging, voltage regulation, runtime analysis
7. **Chassis & Structure** — 3D printed vs laser-cut vs PCB-as-chassis, scaling to 50+ units

## Part IV: Software & Swarm Intelligence
8. **Software Architecture** — FreeRTOS tasks, ESP-NOW protocols, mesh networking, swarm algorithms (flocking, formation, leader election, consensus), scaling from 2 to 200 robots

## Part V: Reference & Build
9. **Reference Designs & Open Source Projects** — Kilobot, e-puck, ESP32-CAM cars, Hackaday $25 robot
10. **Complete BOM & Build Guide** — Two tiers ($20 bare minimum, $28-30 full featured), swarm scaling analysis at 20/50/100/200 units, assembly guide, sourcing strategy
