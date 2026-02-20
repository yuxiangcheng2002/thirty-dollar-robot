# Chapter 6: Power Systems

## 6.1 Power Budget Analysis

Before choosing a battery, we must know how much power the robot consumes. Let's build
a detailed power budget:

### 6.1.1 Component Power Consumption

| Component | Idle (mA) | Active (mA) | Peak (mA) | Voltage |
|-----------|-----------|------------|-----------|---------|
| ESP32-S3 (CPU active, no WiFi) | 30 | 50 | 70 | 3.3V |
| ESP32-S3 WiFi TX | — | 180 | 310 | 3.3V |
| ESP32-S3 BLE | — | 90 | 130 | 3.3V |
| ESP-NOW TX (burst) | — | 180 | 310 | 3.3V |
| OV2640 camera (streaming) | — | 40 | 60 | 3.3V |
| DRV8833 quiescent | 1 | 1 | 2 | V_motor |
| N20 motor × 2 (no load) | — | 100 | 150 | V_motor |
| N20 motor × 2 (moderate load) | — | 250 | 400 | V_motor |
| N20 motor × 2 (stall) | — | — | 1200 | V_motor |
| IR sensors × 2 | — | 50 | 60 | 3.3V |
| MPU6050 IMU | — | 4 | 5 | 3.3V |
| WS2812B LED × 1 | — | 20 | 60 | 5V* |
| Voltage regulator quiescent | 5 | 5 | 5 | — |

*WS2812B can run at 3.7V (dim) or needs boost to 5V.

### 6.1.2 Operating Scenarios

**Scenario 1: Idle (WiFi connected, motors off, camera off)**
- ESP32-S3: 50 mA
- Regulator: 5 mA
- IR sensors: 50 mA
- IMU: 4 mA
- **Total: ~110 mA at 3.3V → ~100 mA from 3.7V battery (via regulator)**

**Scenario 2: Active driving (motors + camera + ESP-NOW periodic)**
- ESP32-S3 CPU + camera: 100 mA
- ESP-NOW TX (10 packets/sec, each 1ms): ~2 mA average
- Motors (moderate): 250 mA (drawn directly from battery, not through 3.3V regulator)
- Sensors: 54 mA
- Regulator loss: ~15%
- **Total from battery: ~450 mA average**

**Scenario 3: Full load (motors + camera + WiFi streaming + ESP-NOW)**
- ESP32-S3 CPU + camera + WiFi: 280 mA
- Motors (heavy load): 400 mA
- Sensors: 54 mA
- Regulator loss: ~15%
- **Total from battery: ~750 mA average**

**Scenario 4: Worst case (both motors stalled + WiFi TX)**
- ESP32-S3 + WiFi: 310 mA
- Motors stalled: 1200 mA
- Sensors: 54 mA
- **Total from battery: ~1560 mA peak**

The motor driver and battery must handle Scenario 4 without damage (DRV8833 current
limiting and Li-ion cell discharge capability protect against this).

### 6.1.3 Runtime Estimates

| Battery | Capacity | Scenario 2 (active) | Scenario 3 (full load) |
|---------|----------|-------------------|----------------------|
| Single 18650 (2600 mAh) | 2600 mAh | 5.8 hours | 3.5 hours |
| Single 18650 (3400 mAh) | 3400 mAh | 7.6 hours | 4.5 hours |
| 2× AA Alkaline | 2500 mAh | 5.6 hours | 3.3 hours* |
| 2× AA NiMH (1900 mAh) | 1900 mAh | 4.2 hours | 2.5 hours* |
| 1S LiPo 500 mAh | 500 mAh | 1.1 hours | 0.7 hours |
| 1S LiPo 1000 mAh | 1000 mAh | 2.2 hours | 1.3 hours |

*AA batteries have higher internal resistance; actual runtime is lower due to voltage sag
under motor load.

For a swarm experiment lasting 30-60 minutes, even a small 500 mAh LiPo is adequate.
For extended operation (classroom day, multi-hour demos), a single 18650 is ideal.

## 6.2 Battery Options

### 6.2.1 Single 18650 Li-Ion Cell

**The recommended power source.**

**Specifications:**
- Voltage: 4.2V (full) to 2.5V (empty), nominal 3.7V
- Capacity: 2000-3500 mAh (depending on cell quality)
- Discharge rate: 5-10A continuous for quality cells (far exceeds our ~1.5A peak)
- Size: 18mm diameter × 65mm length
- Weight: 45-50g
- **Price: $1.00-2.50** (AliExpress). $3-5 for name-brand (Samsung, LG, Sony).

**WARNING: 18650 cell quality on AliExpress is notoriously variable.** Cells advertised as
"9900 mAh" or "12000 mAh" are fraudulent — no 18650 cell exceeds ~3600 mAh with current
technology. Buy cells rated 2000-3500 mAh from sellers with good reviews. Genuine
Samsung 25R, LG HG2, or Sony VTC6 cells are available for $2-4 on AliExpress and are
reliable. Avoid "UltraFire" and similar unbranded cells.

**18650 holder:**
- Spring-contact holder (PCB mount): $0.15-0.30
- Holder with wire leads: $0.15-0.30
- Solder tabs (spot-welded to cell): $0.05 for nickel strips — **not recommended unless
  you have a spot welder**

**Strengths:**
- Excellent energy density (highest of all options at this price)
- Rechargeable (500+ cycles)
- High discharge current (handles motor stall without voltage collapse)
- Ubiquitous — available at every electronics store, salvageable from laptop batteries
- 3.7V nominal is perfect: directly drives motors and feeds a 3.3V LDO regulator

**Weaknesses:**
- 18mm diameter × 65mm length is large relative to a compact swarm robot
- Requires a charging circuit (TP4056: $0.20)
- Requires under-voltage protection to prevent cell damage (TP4056 module includes this)
- Risk of fire/explosion if shorted (same as any Li-ion cell)

### 6.2.2 1S LiPo Pouch Cell

**The compact alternative.**

Available in form factors from tiny (100 mAh, 20×15×3mm) to substantial (2000 mAh, 
60×35×8mm).

**For our robot, 500-1000 mAh is the sweet spot:**
- 500 mAh (30×20×5mm): $0.80-1.50 — ultra-compact, 30-60 min runtime
- 800 mAh (40×25×6mm): $1.00-2.00 — good balance
- 1000 mAh (48×30×6mm): $1.20-2.50 — comfortable runtime, still compact

**Strengths:**
- **Flat and thin.** Fits under the PCB or in a shallow chassis pocket.
- **Lighter** than 18650 for same capacity (no metal cylinder).
- Same chemistry (3.7V Li-ion) — compatible with all the same charging and regulation.
- Available with JST-PH 2.0mm connector (standard for small electronics).

**Weaknesses:**
- **No structural rigidity.** Pouch cells are delicate — puncture = fire. Need a
  protective mounting pocket in the chassis.
- **Lower peak discharge** than quality 18650 cells (though 500 mAh cells still handle
  2-3A, adequate for our robot).
- **Harder to swap** between robots (need to unplug connector vs pop out of holder).

**For swarm builds:** LiPo pouch cells are preferred for compact robots. Buy a batch of
identical cells for the swarm. The JST connector enables easy battery swapping for
quick recharging.

### 6.2.3 2× AA Batteries

**The safest, least technical option.**

- 2× AA in series: 3.0V (alkaline fresh) to 1.8V (dead). Nominal ~2.4V.
- 2× AA NiMH in series: 2.4V nominal, 2.8V fresh.

**Battery holder:** $0.15-0.30 for a 2×AA holder with leads.

**Strengths:**
- No charging circuit needed (replace or use external NiMH charger)
- No fire risk
- Available everywhere
- Easy for classroom use (no Li-ion safety concerns)

**Weaknesses:**
- **Insufficient voltage.** 2× AA = 2.4-3.0V. The ESP32-S3 needs 3.3V. A boost converter
  is required ($0.30-0.80), adding cost and complexity. Or use 3× AA (4.5V) and regulate
  down, but 3× AA is physically large and heavy.
- **High internal resistance.** Under motor load (500 mA+), voltage sags significantly.
  This causes brownouts, ESP32 resets, and erratic motor behavior.
- **Non-rechargeable** (alkaline) or requires external charger (NiMH).
- **Heavy.** 2× AA = 46g (vs 45g for 18650 with 3× the energy).

**Verdict:** Use only if Li-ion is prohibited (e.g., strict school policies).

### 6.2.4 USB Power Bank

An unorthodox but viable option for stationary testing:

- Small USB power bank (2000-5000 mAh): $2-5
- Provides regulated 5V via USB
- Feed 5V to ESP32-S3 USB input (which has an onboard 3.3V regulator)
- Feed 5V to DRV8833 VCC (motors run at 5V — faster than 3.7V)

**Strengths:** No charging circuit needed, no voltage regulation needed, safe.
**Weaknesses:** Heavy (50-100g+), bulky, expensive per unit for a swarm, minimum load
circuits in power banks shut off when current draw is too low (ESP32 idle may trigger
this).

**Verdict:** Good for bench testing, not for deployment.

## 6.3 Voltage Regulation

The ESP32-S3 requires 3.3V. The camera requires 3.3V and 1.8V (OV2640 core voltage, 
usually regulated on the camera module). Motors run at battery voltage (3.0-4.2V for Li-ion).

### 6.3.1 Architecture

```
Battery (3.0-4.2V)
    │
    ├──→ DRV8833 VCC (motor power) ──→ Motors
    │    (direct from battery, no regulation)
    │
    └──→ 3.3V LDO Regulator ──→ ESP32-S3 + Camera + Sensors
```

Motors are powered directly from the battery through the DRV8833. This is important:
feeding motors through a voltage regulator would require the regulator to handle 1.5A
peaks, which typical LDO regulators cannot do.

The ESP32-S3 and all logic circuits are powered through a 3.3V LDO regulator.

### 6.3.2 LDO Regulator Options

**AMS1117-3.3:**
- Input: 4.5-12V (dropout: ~1.1V → minimum input ~4.4V for 3.3V output)
- Output: 3.3V, 1A
- Price: $0.05-0.10 (SOT-223 or TO-252 package)
- **Problem:** 1.1V dropout means a 3.7V Li-ion cell (which drops to 3.0V near empty)
  **cannot drive the AMS1117-3.3.** The regulator drops out below ~4.4V input, which
  means it only works when the battery is nearly full (>4.4V = freshly charged).

**THIS IS THE #1 MISTAKE IN CHEAP ESP32 PROJECTS.** Many ESP32-CAM tutorials use
AMS1117-3.3 with a single Li-ion cell. It works briefly after charging and fails as the
battery discharges. The ESP32 resets randomly, baffling the builder.

**HT7833 / ME6211 / RT9080 (Low-Dropout):**
- Input: 3.5-12V (dropout: ~200-350mV → minimum input ~3.5-3.65V for 3.3V output)
- Output: 3.3V, 500mA
- Price: $0.05-0.15
- **This works with a Li-ion cell down to ~3.5V** (cell still has ~15-20% capacity at 3.5V).

**AP2112K-3.3 (Recommended):**
- Input: 2.5-6.0V (dropout: ~250mV at 600mA)
- Output: 3.3V, 600mA
- Price: $0.05-0.10
- Works with Li-ion cell down to ~3.55V
- 600mA output is sufficient for ESP32-S3 + sensors (peak ~350mA)
- Available in SOT-23-5 package (tiny)

**Note:** Most ESP32-S3 development boards already include a 3.3V LDO regulator. If
powering via the board's VIN pin or USB connector, the onboard regulator handles
conversion. Check your specific board's regulator — if it's AMS1117-3.3, you'll need
to bypass it with a better regulator or use a boost converter.

### 6.3.3 Boost Converter (for AA Batteries)

If using 2× AA batteries (2.4-3.0V), a boost converter steps up to 3.3V or 5V:

- **MT3608 boost module:** Input 2-24V, output 5-28V (adjustable), 2A. $0.25-0.50.
  Tiny board (36×17mm). Set output to 5V, feed ESP32 VIN and DRV8833.
- **ME2108 3.3V boost:** Fixed 3.3V output from 0.8V+ input. $0.15-0.30. More efficient
  for 3.3V-only loads.

**Recommendation:** Avoid if possible. Boost converters add cost, board space, and
switching noise that can affect WiFi. Use a single Li-ion cell with a low-dropout LDO.

## 6.4 Charging

### 6.4.1 TP4056 Li-Ion Charger Module

The standard solution for charging single-cell Li-ion batteries.

**Specifications:**
- Input: 4.5-5.5V (Micro USB or Type-C)
- Charge current: 1A (adjustable via resistor; 400-500mA safer for small cells)
- Charge termination: 4.2V ±1%
- Includes: DW01A battery protection IC (over-discharge, over-charge, short-circuit)
- Size: 26 × 17mm
- **Price: $0.15-0.30** (AliExpress, search "TP4056 Type-C")

**Get the version WITH battery protection** (labeled "TP4056 with protection" — has 3
ICs on the board instead of 1). The protection IC prevents:
- Over-discharge below 2.5V (kills Li-ion cells)
- Over-charge above 4.3V (fire risk)
- Short circuit (fire risk)

**Mounting options:**
1. **On-robot charging:** Solder TP4056 module to the robot's PCB/wiring. Charge by
   plugging a USB cable into the robot. Simple but requires accessing each robot with a
   cable.
2. **Off-robot charging:** Remove battery from robot, place in external charger. Faster
   swarm turnaround (swap charged batteries in, discharge batteries out).
3. **Charging dock (swarm):** A custom dock with spring contacts that aligns with exposed
   pads on the robot's underside. Robot drives onto dock, charging begins automatically.
   Cool but requires mechanical and electrical design work — a project for later.

**For swarm operations:** Include TP4056 on each robot for convenience. Also buy a
multi-bay 18650 charger ($3-5 for a 4-bay) for off-robot charging during extended sessions.

### 6.4.2 Charge Time

| Cell | Capacity | Charge Current | Charge Time |
|------|----------|---------------|-------------|
| 18650 (2600 mAh) | 2600 mAh | 1A | ~3.5 hours |
| 18650 (3400 mAh) | 3400 mAh | 1A | ~4.5 hours |
| LiPo 500 mAh | 500 mAh | 500 mA* | ~1.2 hours |
| LiPo 1000 mAh | 1000 mAh | 1A | ~1.5 hours |

*Small LiPo cells should be charged at 0.5-1C rate. 500 mAh cell → 500 mA max charge
current. Adjust TP4056's program resistor: replace 1.2kΩ with 2.4kΩ for 500mA.

### 6.4.3 Swarm Charging Logistics

For a swarm of N robots, charging becomes a logistics problem:

**20 robots:** 
- 5× 4-bay 18650 chargers ($15-25 total, shared infrastructure)
- Or 20× TP4056 on-robot + 20× USB cables + a 5-port USB hub ($5)
- Charge time: 3-4 hours for full cycle
- With 2 battery sets per robot (40 batteries total), hot-swap enables continuous operation

**50+ robots:**
- On-robot TP4056 + a 20-port USB charging station ($15-30)
- Rotate robots through charging station in batches
- Or invest in a custom charging dock

## 6.5 Power Distribution Wiring

### 6.5.1 Recommended Power Architecture

```
                    ┌──────────────┐
                    │   TP4056     │
  USB-C ──→────────│   Charger    │
                    │  + Protection│
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │   18650 Cell  │
                    │   3.0-4.2V    │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              │     ┌──────┴──────┐     │
              │     │   Switch    │     │
              │     │  (SPST)     │     │
              │     └──────┬──────┘     │
              │            │            │
    ┌─────────┴─┐   ┌──────┴──────┐    │
    │ DRV8833   │   │  LDO 3.3V   │    │
    │ VCC (Vm)  │   │ (AP2112K)   │    │
    │           │   └──────┬──────┘    │
    │ Motors    │          │           │
    └───────────┘   ┌──────┴──────┐    │
                    │  ESP32-S3   │    │
                    │  Camera     │    │
                    │  Sensors    │    │
                    └─────────────┘    │
                                       │
                           ┌───────────┘
                           │
                    Battery voltage sense
                    (via divider to ADC)
```

### 6.5.2 Power Switch

A small slide switch (SPST) between the battery and the rest of the circuit. Without a
switch, the robot is always on when the battery is inserted.

- **Slide switch (SS12D00):** $0.03-0.10. Common, easy to solder, but can be accidentally
  toggled.
- **Tactile latching switch:** $0.10-0.20. More deliberate on/off action.

**Swarm consideration:** A physical power switch on each robot is essential when managing
20+ units. Turning off individual robots for maintenance, charging, or storage without
removing the battery saves time and wear.

### 6.5.3 Capacitor Buffering

Large capacitors on the main power rail absorb voltage sags during motor startup:

- **470µF electrolytic** on battery rail (before split to motors and regulator): $0.05
- **100µF electrolytic** on 3.3V rail (after regulator): $0.03
- **100nF ceramic** on ESP32 VCC pin (usually on dev board already)

These prevent brownout resets when motors draw sudden current.

## 6.6 Safety Considerations

### 6.6.1 Li-Ion Battery Safety

Li-ion batteries are energy-dense and can be dangerous if mistreated:

**Required protections (all provided by TP4056 + DW01A module):**
- Over-charge protection (>4.3V)
- Over-discharge protection (<2.5V)
- Short-circuit protection

**Additional precautions for classroom/swarm use:**
- Use 18650 holders, not direct soldering (unless spot-welded with proper equipment)
- Never leave charging batteries unattended
- Store batteries at 3.7-3.8V (partial charge) for longest life
- Dispose of damaged (dented, swollen, hot) batteries immediately
- Keep a small fire-retardant bag or metal container for charging

### 6.6.2 Polarity Protection

If someone inserts the 18650 backwards, without protection the ESP32 and DRV8833 see
reverse voltage and are destroyed.

**Cheap polarity protection:**
- **Schottky diode (SS14/1N5819)** in series with battery: $0.02. Drops 0.3-0.5V
  (acceptable). Prevents reverse current.
- **P-channel MOSFET** for near-zero voltage drop reverse protection: $0.10. More complex
  but wastes less voltage.

**Recommendation:** Include a Schottky diode ($0.02). The 0.3V drop reduces motor voltage
slightly but is a small price for protecting $25 of electronics from a simple mistake.

## 6.7 Runtime Optimization for Swarm Operation

### 6.7.1 Sleep Modes

When a swarm robot isn't actively driving, it can enter power-saving modes:

- **Light sleep (ESP32-S3):** CPU paused, WiFi maintains connection, GPIO monitored.
  Wakes on timer, GPIO interrupt, or WiFi packet. ~0.24 mA. Resume time: ~1ms.
- **Deep sleep:** Everything off except RTC memory and ULP co-processor. ~7 µA.
  Wakes on timer or external interrupt. Resume time: ~200ms (full boot).

**Swarm sleep strategy:**
- Robots not currently needed (reserve units) enter light sleep
- Wake on ESP-NOW broadcast (wake-up message from coordinator)
- Active robots never sleep (real-time motor control required)
- Between tasks (robot stationary, waiting for commands): light sleep

### 6.7.2 Duty-Cycling the Camera

The camera consumes ~40 mA. If the robot is following a wall (using IR sensors only),
the camera can be powered down, saving 40 mA (~10% of active power budget).

```cpp
// Disable camera
esp_camera_deinit();
gpio_set_level(PWDN_GPIO, 1);  // Power down OV2640

// Re-enable when needed
gpio_set_level(PWDN_GPIO, 0);
esp_camera_init(&camera_config);  // ~200ms to reinitialize
```

### 6.7.3 ESP-NOW Power Efficiency

ESP-NOW is inherently efficient because it doesn't maintain a WiFi connection:

- TX: ~180 mA for ~1ms per packet = ~0.18 mA average at 1 packet/second
- RX: The radio must be on to receive, which costs ~95 mA (WiFi modem active)

**Optimization:** Use WiFi modem sleep between ESP-NOW receive windows. Requires careful
timing coordination across the swarm (synchronized TDMA-like slots).

For most swarm applications, the motor power (250-400 mA) so dominates the budget that
optimizing ESP-NOW power is secondary.

## 6.8 Bill of Materials: Power System

### Recommended Configuration

| Component | Qty | AliExpress | Notes |
|-----------|-----|-----------|-------|
| 18650 Li-Ion cell (2600 mAh) | 1 | $1.50-2.50 | Samsung/LG genuine preferred |
| 18650 battery holder | 1 | $0.15-0.25 | Spring contact, PCB mount |
| TP4056 charger + protection (Type-C) | 1 | $0.20-0.35 | With DW01A protection IC |
| Slide switch (SS12D00) | 1 | $0.05-0.10 | SPST power switch |
| Schottky diode (SS14) | 1 | $0.02-0.05 | Reverse polarity protection |
| 470µF electrolytic capacitor | 1 | $0.05-0.08 | Power rail buffer |
| 100µF electrolytic capacitor | 1 | $0.03-0.05 | 3.3V rail buffer |

**Power system subtotal: $2.00-3.38**

Note: The ESP32-S3 development board includes a 3.3V LDO regulator, so no separate
regulator is needed if powering via the board's VIN or USB pin. Verify your specific board.

### Budget Configuration

| Component | Qty | AliExpress | Notes |
|-----------|-----|-----------|-------|
| 18650 Li-Ion cell (salvaged) | 1 | $0.00-1.00 | From old laptop battery |
| 18650 holder with leads | 1 | $0.15 | |
| TP4056 (Micro USB) | 1 | $0.15 | Slightly cheaper than Type-C |
| Slide switch | 1 | $0.05 | |

**Budget power subtotal: $0.35-1.35** (assuming salvaged 18650)

### Swarm Charging Infrastructure (Shared, Not Per-Unit)

| Component | Qty | Cost | Notes |
|-----------|-----|------|-------|
| 4-bay 18650 charger | 1 per 4 robots | $3-5 each | For off-robot charging |
| 5-port USB hub | 1 per 5 robots | $3-5 each | For on-robot TP4056 charging |
| USB cables (30cm) | 1 per robot | $0.20-0.30 | Type-C for charging |
| Spare 18650 cells | 1 per robot | $1.50-2.50 | Hot-swap for continuous operation |

## 6.9 Summary

The power system for our $30 swarm robot is built around a single 18650 Li-Ion cell:

- **Battery:** 18650, 2600 mAh, $1.50-2.50
- **Charger:** TP4056 with protection, $0.20-0.35
- **Regulation:** Onboard LDO (part of ESP32-S3 dev board)
- **Protection:** Schottky diode reverse polarity, $0.02
- **Runtime:** ~3.5-5.8 hours (active driving with ESP-NOW)
- **Total power system cost: $2.00-3.38**

For LiPo pouch cell alternative (500-1000 mAh), reduce cost by $0.50-1.00 but also reduce
runtime to 1-2 hours. For classroom sessions (30-60 minute experiments), a 500 mAh LiPo
is perfectly adequate and more compact.

The power system is the second-largest cost item after the MCU module. For swarm builds at
scale, salvaging 18650 cells from old laptop batteries can reduce per-unit cost by $1-2 —
a meaningful saving across 50-100 units.
