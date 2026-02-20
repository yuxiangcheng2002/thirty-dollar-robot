# Chapter 10: Complete BOM & Build Guide

## 10.1 Design Tiers

We present two BOM tiers optimized for different use cases:

- **Tier 1: Bare Minimum ($20)** — Camera + two motors + ESP-NOW. The cheapest functional
  swarm unit. No IMU, no line sensors, minimal protection. For budget-constrained builds
  or "maximum swarm size for minimum cost."

- **Tier 2: Full Featured ($28-30)** — All sensors, proper power management, charging
  circuit, and robust construction. The recommended build for research and education.

Both tiers use identical software architecture and ESP-NOW swarm protocols. A mixed fleet
(some Tier 1, some Tier 2) works fine — Tier 1 units simply report fewer sensor readings.

## 10.2 Tier 1: Bare Minimum BOM ($20)

| # | Component | Specification | Qty | Unit Cost | Total | Source |
|---|-----------|--------------|-----|-----------|-------|--------|
| 1 | ESP32-CAM module | AI-Thinker, OV2640, with USB daughter board | 1 | $4.50 | $4.50 | AliExpress |
| 2 | DRV8833 motor driver | Breakout board, 1.5A dual H-bridge | 1 | $0.50 | $0.50 | AliExpress |
| 3 | N20 gear motor | 6V, 100:1 ratio, no encoder | 2 | $1.20 | $2.40 | AliExpress |
| 4 | Rubber wheels | 34mm diameter, 3mm D-shaft | 1 pair | $0.70 | $0.70 | AliExpress |
| 5 | Ball caster | Plastic, ~12mm ball | 1 | $0.40 | $0.40 | AliExpress |
| 6 | 18650 Li-Ion cell | 2600 mAh, flat-top | 1 | $1.80 | $1.80 | AliExpress |
| 7 | 18650 battery holder | Spring contact, PCB mount | 1 | $0.20 | $0.20 | AliExpress |
| 8 | TP4056 charger module | Type-C, with DW01A protection | 1 | $0.25 | $0.25 | AliExpress |
| 9 | Slide switch | SS12D00, SPST | 1 | $0.05 | $0.05 | AliExpress |
| 10 | IR obstacle sensor | Digital output, adjustable range | 2 | $0.30 | $0.60 | AliExpress |
| 11 | Capacitors | 100nF ceramic × 4, 100µF electrolytic × 1 | 1 set | $0.10 | $0.10 | AliExpress |
| 12 | Dupont wires | Male-female, 10cm, assorted | 1 pack | $0.40 | $0.40 | AliExpress |
| 13 | Perf board | 3×7cm, double-sided | 1 | $0.15 | $0.15 | AliExpress |
| 14 | Cardboard/foam board | Chassis material | 1 | $0.05 | $0.05 | Reclaimed |
| 15 | Hot glue sticks | 7mm diameter | 3 | $0.05 | $0.05 | AliExpress |
| 16 | WS2812B LED | Individual NeoPixel | 1 | $0.05 | $0.05 | AliExpress |
| | | | | **TOTAL** | **$12.20** | |

**Wait — that's only $12.20, not $20?**

The prices above are per-unit AliExpress pricing when buying components individually. In
practice, several factors push the real cost up:

**Hidden costs that push toward $18-22:**
| Factor | Added Cost |
|--------|-----------|
| Minimum order quantities (can't buy 1 capacitor) | +$2-4 (amortized surplus) |
| Shipping (multiple sellers, small orders) | +$0-5 (free shipping threshold varies) |
| USB-UART programmer (CH340, if not using USB daughter board) | +$0.80 (one-time, shared) |
| Solder, flux, heat shrink tubing | +$0.50 (consumables) |
| Replacement parts (DOA components, ~5% failure rate) | +$1.00 (statistical average) |

**Realistic Tier 1 cost: $16-22 per robot** depending on how efficiently you source
components. If you already have solder, wires, and tools, the electronics-only cost is
genuinely $12-15.

## 10.3 Tier 2: Full Featured BOM ($28-30)

| # | Component | Specification | Qty | Unit Cost | Total | Source |
|---|-----------|--------------|-----|-----------|-------|--------|
| 1 | ESP32-S3-CAM module | N16R8, OV2640, Type-C USB | 1 | $6.00 | $6.00 | AliExpress |
| 2 | DRV8833 motor driver | Breakout board, 1.5A dual H-bridge | 1 | $0.50 | $0.50 | AliExpress |
| 3 | N20 gear motor | 6V, 100:1 ratio, no encoder | 2 | $1.20 | $2.40 | AliExpress |
| 4 | Rubber wheels | 34mm diameter, 3mm D-shaft | 1 pair | $0.70 | $0.70 | AliExpress |
| 5 | Ball caster | Metal ball, 3/8" | 1 | $0.50 | $0.50 | AliExpress |
| 6 | 18650 Li-Ion cell | Samsung/LG, 2600 mAh | 1 | $2.00 | $2.00 | AliExpress |
| 7 | 18650 battery holder | Spring contact, PCB mount | 1 | $0.20 | $0.20 | AliExpress |
| 8 | TP4056 charger module | Type-C, with DW01A protection | 1 | $0.30 | $0.30 | AliExpress |
| 9 | Slide switch | SS12D00, SPST | 1 | $0.05 | $0.05 | AliExpress |
| 10 | Schottky diode | SS14 (1N5819), reverse polarity | 1 | $0.03 | $0.03 | AliExpress |
| 11 | IR obstacle sensor | Digital output, adjustable range | 2 | $0.30 | $0.60 | AliExpress |
| 12 | MPU6050 IMU module | 6-axis, I2C, GY-521 breakout | 1 | $0.60 | $0.60 | AliExpress |
| 13 | 3-ch line following sensor | TCRT5000 array | 1 | $0.50 | $0.50 | AliExpress |
| 14 | Capacitors | 100nF ceramic × 6, 100µF × 1, 470µF × 1 | 1 set | $0.15 | $0.15 | AliExpress |
| 15 | Resistors | 100kΩ × 2 (voltage divider) | 1 set | $0.02 | $0.02 | AliExpress |
| 16 | Dupont wires | Male-female, 10cm, assorted | 1 pack | $0.40 | $0.40 | AliExpress |
| 17 | Perf board | 5×7cm, double-sided | 1 | $0.20 | $0.20 | AliExpress |
| 18 | M2 hardware | Screws × 8, standoffs × 4, nuts × 8 | 1 set | $0.20 | $0.20 | AliExpress |
| 19 | 3D printed chassis | PLA, ~15g filament | 1 | $0.50 | $0.50 | Self-printed |
| 20 | WS2812B LED | Individual NeoPixel | 1 | $0.05 | $0.05 | AliExpress |
| 21 | Colored tape/stickers | For swarm visual ID | 1 set | $0.10 | $0.10 | Local |
| 22 | Micro bumper switches | Limit switch, lever actuator | 2 | $0.08 | $0.16 | AliExpress |
| 23 | Pin headers | Male + female, 2.54mm | 1 set | $0.10 | $0.10 | AliExpress |
| 24 | Heat shrink tubing | Assorted sizes | 1 set | $0.10 | $0.10 | AliExpress |
| | | | | **TOTAL** | **$16.36** | |

**Realistic Tier 2 cost with overhead: $24-30 per robot.**

The same overhead factors apply:

| Factor | Added Cost |
|--------|-----------|
| Minimum order quantities | +$2-3 |
| Shipping | +$0-5 |
| Solder, consumables | +$0.50 |
| Replacement parts / DOA | +$1.00 |
| Chassis filament (including failed prints) | +$0.50 |
| Spare parts buffer (screws, wires, capacitors) | +$1-2 |

**Tier 2 realistic range: $24-30 per robot.** Hitting $30 requires no exceptional deals;
hitting $25 requires efficient sourcing from a single AliExpress order.

## 10.4 Swarm Scaling: Cost Per Unit at Volume

This section analyzes how per-unit cost changes with fleet size, accounting for bulk
pricing, shared infrastructure, and manufacturing efficiencies.

### 10.4.1 Component Price Scaling

Not all components benefit equally from volume purchasing:

| Component | 1 unit | 10 units | 50 units | 100 units | 200 units | Scaling Type |
|-----------|--------|----------|----------|-----------|-----------|-------------|
| ESP32-S3-CAM | $6.00 | $5.50 | $5.00 | $4.50 | $4.00 | Gradual decline |
| DRV8833 breakout | $0.50 | $0.45 | $0.40 | $0.35 | $0.30 | Gradual decline |
| N20 motor (×2) | $2.40 | $2.00 | $1.80 | $1.60 | $1.40 | Moderate decline |
| Wheels (pair) | $0.70 | $0.60 | $0.50 | $0.45 | $0.40 | Moderate decline |
| 18650 cell | $2.00 | $1.80 | $1.50 | $1.30 | $1.10 | Moderate decline |
| TP4056 module | $0.30 | $0.25 | $0.20 | $0.18 | $0.15 | Moderate decline |
| MPU6050 module | $0.60 | $0.55 | $0.45 | $0.40 | $0.35 | Moderate decline |
| Ball caster | $0.50 | $0.45 | $0.40 | $0.35 | $0.30 | Slight decline |
| IR sensors (×2) | $0.60 | $0.50 | $0.40 | $0.35 | $0.30 | Moderate decline |
| Passive components | $0.30 | $0.25 | $0.20 | $0.15 | $0.10 | Significant decline |
| Wires, headers | $0.50 | $0.40 | $0.30 | $0.25 | $0.20 | Moderate decline |
| Hardware (screws etc) | $0.20 | $0.15 | $0.10 | $0.08 | $0.05 | Significant decline |
| Line following sensor | $0.50 | $0.45 | $0.35 | $0.30 | $0.25 | Moderate decline |
| Misc (switch, LED, etc) | $0.35 | $0.30 | $0.25 | $0.20 | $0.15 | Moderate decline |

**Key observations:**
- **ESP32 modules have the stiffest pricing.** Even at 200 units, savings are only ~33%.
  This is because the ESP32-S3-CAM is already near component cost — the module
  manufacturer's margin is thin.
- **Passive components (capacitors, resistors, diodes) have the most dramatic volume
  discounts.** Buying a reel of 100 ceramic capacitors costs $0.80 ($0.008/each) vs
  $0.10 each in small quantities — a 12× price reduction. But these items are so cheap
  that the absolute savings are small.
- **Motors and wheels are moderate savers.** AliExpress sellers commonly offer 10-packs
  at 15-20% discount. LCSC/Alibaba for 100+ units offers 25-40% savings.
- **18650 cells benefit from batch buying.** A 10-pack of Samsung 25R cells: ~$15 ($1.50
  each) vs $2.00 individually.

### 10.4.2 Chassis Cost at Volume: The PCB Transition

This is where scaling analysis gets interesting. The chassis strategy changes with volume:

| Volume | Chassis Method | Per-Unit Cost | Notes |
|--------|---------------|---------------|-------|
| 1-5 | Cardboard | $0.05 | Prototype phase |
| 5-20 | 3D printed | $0.50 | ~2 hours print time each |
| 20-50 | 3D printed OR PCB | $0.50 or $0.40 | PCB starts to make sense |
| 50-100 | Custom PCB-as-chassis | $0.30 | JLCPCB: ~$15 + $12 shipping for 50 boards |
| 100-200 | Custom PCB-as-chassis | $0.24 | JLCPCB: ~$12 + $12 shipping for 100 boards |

**The PCB crossover point is around 20-30 units.** Below this, 3D printing is cheaper
and faster to iterate. Above this, PCB fabrication wins on consistency, assembly time,
and per-unit cost.

**But the PCB-as-chassis does more than replace the chassis.** At volume, the custom PCB
replaces these breakout modules:

| Replaced Module | Breakout Cost | Bare IC Cost (on PCB) | Savings/Unit |
|----------------|---------------|----------------------|-------------|
| DRV8833 breakout | $0.40 | $0.15 (IC + caps) | $0.25 |
| TP4056 breakout | $0.20 | $0.10 (IC + components) | $0.10 |
| DW01A protection breakout | Included above | $0.05 | $0.05 |
| Perf board | $0.20 | $0.00 (integrated) | $0.20 |
| Dupont wires | $0.30 | $0.00 (PCB traces) | $0.30 |
| Pin headers | $0.10 | $0.00 (direct solder) | $0.10 |

**Total savings from PCB integration: ~$1.00/unit** in component cost plus ~$0.30 in
chassis cost = **$1.30/unit savings at 50+ units.**

### 10.4.3 Cost Per Unit at Each Swarm Tier

**20 Units (~$600 target)**

| Category | Per-Unit Cost | Total (20 units) |
|----------|-------------|-------------------|
| Electronics (component subtotal) | $14.80 | $296.00 |
| Chassis (3D printed) | $0.50 | $10.00 |
| Shipping (2-3 AliExpress orders) | $1.50 | $30.00 |
| Consumables (solder, glue, etc.) | $0.50 | $10.00 |
| Spare parts (10% buffer) | $1.50 | $30.00 |
| Shared infrastructure (amortized) | $2.50 | $50.00 |
| **Per-unit total** | **$21.30** | **$426.00** |
| **With 15% contingency** | **$24.50** | **$490.00** |

Shared infrastructure at 20 units:
- 5× 4-bay 18650 chargers: $20
- USB hub for OTA updates: $5
- WiFi router (for debug/monitoring): $15
- Colored tape, markers: $5
- Spare motors (4×), ESP32 modules (2×): $15
- **Total shared: ~$60, amortized $3/robot**

**50 Units (~$1,500 target)**

| Category | Per-Unit Cost | Total (50 units) |
|----------|-------------|-------------------|
| Electronics (bulk pricing) | $13.20 | $660.00 |
| Chassis (PCB-as-chassis, custom PCB) | $0.30 | $15.00 |
| PCB design (one-time, amortized) | $1.00 | $50.00* |
| Shipping (consolidated orders) | $1.00 | $50.00 |
| Consumables | $0.40 | $20.00 |
| Spare parts (8% buffer) | $1.10 | $55.00 |
| Shared infrastructure (amortized) | $1.60 | $80.00 |
| Assembly labor** | — | — |
| **Per-unit total** | **$18.60** | **$930.00** |
| **With 10% contingency** | **$20.50** | **$1,025.00** |

*PCB design: ~20 hours at volunteer/student labor, or $50-100 for a freelance EasyEDA
design. Amortized over 50 units.

**Shared infrastructure at 50 units: ~$80**
- 10× 4-bay chargers: $40
- 20-port USB charger: $20
- WiFi router: $15
- Spare parts pool: $30
- Test jig (optional): $20

**100 Units (~$3,000 target)**

| Category | Per-Unit Cost | Total (100 units) |
|----------|-------------|-------------------|
| Electronics (volume pricing) | $11.80 | $1,180.00 |
| PCB-as-chassis | $0.24 | $24.00 |
| PCB design (amortized) | $0.50 | $50.00 |
| PCBA partial assembly (JLCPCB SMT)*** | $1.50 | $150.00 |
| Shipping | $0.80 | $80.00 |
| Consumables | $0.30 | $30.00 |
| Spare parts (7%) | $0.85 | $85.00 |
| Shared infrastructure (amortized) | $1.20 | $120.00 |
| **Per-unit total** | **$17.19** | **$1,719.00** |
| **With 10% contingency** | **$18.90** | **$1,890.00** |

***At 100 units, JLCPCB's SMT assembly service becomes cost-effective. They can populate
the DRV8833, TP4056, passives, and connectors on the PCB for $1-2/board (setup fee
amortized). This eliminates hand-soldering of small components — a massive time savings.

**Shared infrastructure at 100 units: ~$120**
- Charging infrastructure: $50
- Networking equipment: $20
- Spare parts pool: $40
- Test and programming jig: $30

**200 Units (~$6,000 target)**

| Category | Per-Unit Cost | Total (200 units) |
|----------|-------------|-------------------|
| Electronics (Alibaba/LCSC bulk) | $10.50 | $2,100.00 |
| PCB-as-chassis | $0.20 | $40.00 |
| PCB design (amortized) | $0.25 | $50.00 |
| PCBA assembly (JLCPCB SMT) | $1.20 | $240.00 |
| Shipping (freight/consolidated) | $0.60 | $120.00 |
| Consumables | $0.25 | $50.00 |
| Spare parts (5%) | $0.55 | $110.00 |
| Shared infrastructure (amortized) | $0.90 | $180.00 |
| **Per-unit total** | **$14.45** | **$2,890.00** |
| **With 10% contingency** | **$15.90** | **$3,180.00** |

At 200 units, several additional optimizations become available:
- **Alibaba direct sourcing** (not AliExpress retail). Contact manufacturers for wholesale
  pricing on ESP32 modules, motors, and batteries. 20-40% cheaper than AliExpress.
- **LCSC reel pricing.** Buy passive components and ICs in reels (1000+) for fraction-of-
  penny pricing.
- **Battery sourcing.** Direct from battery distributors (Nkon, IMRbatteries). 18650 cells
  at $1.00-1.30 each in 200+ quantity.
- **Freight shipping.** One consolidated shipment from Shenzhen instead of dozens of small
  packages. $100-200 for the entire order.

### 10.4.4 Summary: Cost Per Unit at Each Scale

| Swarm Size | Per-Unit (incl. overhead) | Total Fleet Cost | $/Robot vs. Single Build |
|-----------|-------------------------|-----------------|------------------------|
| 1 | $28-30 | $28-30 | Baseline |
| 10 | $24-26 | $240-260 | -15% |
| 20 | $21-25 | $420-500 | -20% |
| 50 | $18-21 | $900-1,050 | -32% |
| 100 | $17-19 | $1,700-1,900 | -38% |
| 200 | $14-16 | $2,800-3,200 | -48% |

**The cost curve flattens around 100 units.** Beyond 100, marginal savings come from
better shipping consolidation and battery sourcing, not component pricing (ESP32 modules
have a floor price).

## 10.5 Assembly Time Estimates

Assembly time is a hidden cost, especially for large swarms.

### 10.5.1 Per-Unit Assembly (Tier 2, 3D Printed Chassis)

| Step | Time (first unit) | Time (10th unit) | Time (50th unit) |
|------|-------------------|-------------------|-------------------|
| Solder motor wires + capacitors | 10 min | 5 min | 3 min |
| Wire DRV8833 to ESP32 | 10 min | 7 min | 5 min |
| Wire TP4056 + battery holder | 8 min | 5 min | 3 min |
| Wire sensors (IR, IMU, line) | 12 min | 8 min | 5 min |
| Connect power distribution | 8 min | 5 min | 3 min |
| Mount components to chassis | 10 min | 7 min | 5 min |
| Attach motors, wheels, caster | 8 min | 5 min | 3 min |
| Final wiring, cable management | 10 min | 7 min | 5 min |
| Flash firmware + test | 10 min | 5 min | 3 min |
| **Total** | **86 min** | **54 min** | **35 min** |

### 10.5.2 Per-Unit Assembly (PCB-as-Chassis, PCBA Pre-Assembled)

| Step | Time |
|------|------|
| Solder ESP32-S3-CAM module to PCB | 5 min |
| Solder N20 motors + capacitors | 5 min |
| Insert 18650 holder + battery | 2 min |
| Attach wheels + caster | 3 min |
| Mount IR sensors | 3 min |
| Flash firmware + test | 3 min |
| **Total** | **21 min** |

When the PCB arrives with SMT components pre-assembled (DRV8833, TP4056, passives, LEDs),
assembly drops to 21 minutes — a 40% reduction vs hand-wired builds.

### 10.5.3 Total Assembly Time by Swarm Size

| Swarm Size | Hand-Wired (experienced) | PCB + PCBA |
|-----------|--------------------------|------------|
| 10 | 9 hours | 3.5 hours |
| 20 | 18 hours | 7 hours |
| 50 | 29 hours | 17.5 hours |
| 100 | 58 hours | 35 hours |
| 200 | 117 hours (~15 work days) | 70 hours (~9 work days) |

At 50+ units, the PCB+PCBA approach saves ~40% of assembly time. For 200 units, that's
47 hours saved — nearly a full work week.

**Workshop assembly:** If building in a classroom/workshop setting (10-30 participants),
each person builds 1-2 robots. Total wall-clock time: 2-3 hours (with assistance).

## 10.6 Sourcing Strategy

### 10.6.1 Recommended Suppliers

**AliExpress (primary for 1-50 units):**
- Best retail pricing for small quantities
- Free shipping on many items (slow: 15-30 days)
- Search tips: sort by "Orders" to find tested sellers
- Buy from stores with >95% positive feedback, >1000 orders
- Combine items from one store to reduce shipping costs

**LCSC (for bare components at 50+ units):**
- Espressif ESP32 modules at distributor pricing
- ICs (DRV8833, TP4056, DW01A) in cut tape or reels
- All passives (capacitors, resistors, diodes) at reel pricing
- Based in Shenzhen — combines well with JLCPCB PCB orders

**JLCPCB (PCB fabrication + PCBA assembly):**
- 5 boards for $2 (standard 2-layer, up to 100×100mm)
- PCBA: $8 setup + component cost + $0.003-0.02/joint
- Combined PCB + PCBA order saves shipping
- EasyEDA integration for seamless design-to-order

**Alibaba (for 100+ units):**
- Contact manufacturers directly for wholesale pricing
- Minimum order quantities (MOQ) typically 100-500 pieces
- Negotiate pricing, especially for motors and ESP32 modules
- Longer lead time (sample + production: 2-4 weeks)

**Amazon (for urgent/single items):**
- 2-3× AliExpress prices, but 1-2 day delivery
- Good for replacing a single dead component quickly
- Not cost-effective for swarm builds

**Temu:**
- Competitive with AliExpress on many components
- Faster shipping to US/EU than AliExpress
- Less component variety than AliExpress

### 10.6.2 Ordering Schedule

For a 20-unit swarm build:

**Week 1:** Place AliExpress orders for all components. Order from 2-3 stores maximum
to consolidate shipping. Total order: ~$300-350.

**Week 2-3:** Design and order PCBs if using PCB-as-chassis. JLCPCB turnaround: 2-5 days
production + 5-15 days shipping (standard).

**Week 3-5:** Components arrive. Inventory check — verify quantities and functionality.
Order replacements for any DOA items.

**Week 5-6:** 3D print chassis (if not using PCB). Begin assembly.

**Week 6-7:** Assembly, firmware flashing, testing. Allow 2-3 days for a team of 2-3
people to build 20 units.

**Total lead time: 6-7 weeks from order to operational swarm.**

For time-critical builds, order critical components (ESP32 modules, motors) from Amazon
($50-80 premium for 20 units) while waiting for AliExpress bulk order.

## 10.7 Firmware Flashing Guide

### 10.7.1 First-Time Setup

1. Install PlatformIO IDE (VS Code extension) or Arduino IDE 2.x
2. Add ESP32 board support: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
3. Select board: "ESP32-S3 Dev Module" (or "AI Thinker ESP32-CAM" for Tier 1)
4. Configure: PSRAM → OPI PSRAM, Flash Mode → QIO, Flash Size → 16MB, Partition Scheme →
   Huge APP (3MB No OTA) for development, or Default (OTA) for production

### 10.7.2 Robot ID Assignment

Each swarm robot needs a unique 8-bit ID (0-254). Options:

- **Compile-time:** `#define ROBOT_ID 7` — requires separate firmware per robot. Simple
  but doesn't scale.
- **NVS (Non-Volatile Storage):** Store ID in ESP32 flash. Set via serial command or WiFi
  configuration page on first boot. Persists across reboots and firmware updates.
- **MAC-based:** Derive ID from the last byte of the ESP32's MAC address. Unique per
  device, requires no configuration. Risk: MAC address collisions in large swarms
  (birthday problem: 50% collision probability at ~20 robots for 8-bit IDs from random
  MACs). Mitigate by using a hash-to-ID lookup table.

**Recommendation:** NVS-based ID with a first-boot configuration web page. On first power-
up, the robot creates a WiFi AP ("SwarmBot-XX"). Connect with phone/laptop, assign ID,
WiFi credentials (for debug), and calibration values. Stored in NVS permanently.

### 10.7.3 Batch Flashing

For 20+ robots, flashing one-by-one via USB is tedious. Options:

- **USB hub + esptool batch script:** Connect 4-5 robots to a USB hub, run `esptool.py`
  in parallel. Flash 5 at a time.
- **OTA after first flash:** Flash one robot via USB. Use that robot's WiFi to push
  firmware to others via OTA cascade (see Chapter 8, Section 8.7).
- **Programming jig:** A pogo-pin jig that contacts test pads on the PCB-as-chassis.
  Press robot onto jig, auto-flash in 10 seconds, remove. For 100+ units.

## 10.8 Testing Checklist

After assembly, each robot should pass these tests:

```
[ ] Power on: ESP32 boots, LED blinks
[ ] WiFi: Connects to configured network (or creates AP)
[ ] Camera: MJPEG stream visible in browser
[ ] Motor A: Forward and reverse at 50% PWM
[ ] Motor B: Forward and reverse at 50% PWM
[ ] Differential: Spin left, spin right, drive straight
[ ] IR sensor left: Detects hand at ~10cm
[ ] IR sensor right: Detects hand at ~10cm
[ ] IMU: Heading changes when rotated
[ ] Battery voltage: ADC reads reasonable value (3.0-4.2V)
[ ] ESP-NOW: Receives broadcast from another robot
[ ] ESP-NOW: Sends heartbeat (visible on monitor)
[ ] Charging: TP4056 LED indicates charging when USB connected
[ ] Switch: On/off switch works
[ ] Line following: Follows a black tape line on white surface (if line sensors present)
```

**Expected pass rate:** 90-95% on first attempt. Common failures:
- Motor wired backwards (reversed direction — swap wires)
- ESP-NOW channel mismatch (all robots must be on same channel)
- Camera ribbon cable not fully seated (blank stream)
- Cold solder joint on motor or power wire (intermittent connection)

## 10.9 Swarm Deployment Checklist

For deploying a swarm of N robots:

```
[ ] All robots on same firmware version
[ ] All robots configured with unique IDs
[ ] All robots on same ESP-NOW channel
[ ] Battery charge >80% on all units
[ ] Arena prepared (clear floor, markers placed, boundary tape)
[ ] Overhead camera positioned (if using centralized localization)
[ ] Monitoring laptop connected to gateway robot
[ ] Dashboard showing all N robots as "online"
[ ] Spare robots charged and ready (recommend 10% spares)
[ ] Fire extinguisher / safety equipment accessible (Li-ion precaution)
[ ] Run formation test: all robots form a simple shape (line or circle)
[ ] Verify ESP-NOW heartbeat from every robot visible on dashboard
```

## 10.10 Bill of Materials Verification

Let's verify the Tier 2 BOM totals $30 or less for a single unit:

**Electronics subtotal (from Section 10.3):** $16.36

**Realistic overhead for single-unit build:**
| Overhead | Cost |
|----------|------|
| Shipping (AliExpress, multiple sellers) | $3-5 |
| Minimum order surplus (amortized) | $2-3 |
| Consumables (solder, glue, shrink tube) | $0.50 |
| Spare parts buffer | $1.00 |
| **Overhead subtotal** | **$6.50-9.50** |

**Grand total per robot: $22.86-25.86**

**✅ Under $30.** With margin to spare.

For the absolute worst case (all items from Amazon at premium pricing):
- Electronics at Amazon prices: ~$32-38
- **Exceeds $30.** AliExpress sourcing is essential for meeting the budget.

## 10.11 What $30 Gets You: Final Specifications

| Specification | Value |
|--------------|-------|
| Microcontroller | ESP32-S3, dual-core 240 MHz, 512KB SRAM + 8MB PSRAM |
| Camera | OV2640, 2MP, QVGA@15fps / VGA JPEG@10fps |
| WiFi | 802.11 b/g/n, ESP-NOW + Station + SoftAP |
| Bluetooth | BLE 5.0 |
| Motors | 2× N20 gear motor, 100:1, differential drive |
| Motor driver | DRV8833, 1.5A per channel |
| Speed | 0.15-0.30 m/s |
| Sensors | 2× IR proximity, MPU6050 IMU, 3-ch line follower, 2× bumper |
| Battery | 18650, 2600 mAh, 3.5-5.8 hours runtime |
| Charging | TP4056, Type-C USB, 1A charge rate |
| Swarm comm | ESP-NOW (broadcast, <1ms latency) + WiFi mesh (50+ robots) |
| Autonomy | Line following, obstacle avoidance, color tracking, formation control |
| Size | ~85 × 100 × 50mm |
| Weight | ~150-200g (with battery) |
| Swarm cost | $14-16/unit at 200 qty; $18-21/unit at 50 qty |

This is a genuinely capable autonomous robot with vision and wireless swarm communication
for under $30. Each unit is designed to be replicated identically for swarm deployment.
At volume, the per-unit cost drops below $16 — approaching the Kilobot's $14 while
offering dramatically more capability.

## 10.12 Next Steps

1. **Build one.** Order the Tier 2 BOM. Assemble. Flash the demo firmware. Verify all
   systems.

2. **Build two.** Test ESP-NOW communication between the pair. Run leader-follower demo.

3. **Build ten.** Run flocking, formation, and collective search demos. Iterate on firmware.

4. **Design the PCB.** Use EasyEDA or KiCad. Integrate DRV8833, TP4056, and connectors
   onto a chassis PCB. Order 50 from JLCPCB.

5. **Scale the swarm.** Build 20, 50, or more. Transition from ESP-NOW broadcast to mesh
   networking. Publish results.

6. **Share.** Open-source the hardware (PCB files), firmware (GitHub), and these research
   notes. Let others build swarms.

The $30 robot challenge is not about building the cheapest robot. It's about building the
cheapest robot that's worth replicating — and then replicating it by the dozen. The swarm
is the product, not the individual.
