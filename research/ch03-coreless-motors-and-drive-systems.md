# Chapter 3: Coreless Motors & Drive Systems

## 3.1 Differential Drive: The Simplest Viable Locomotion

Differential drive is the most cost-effective locomotion system for a small robot. Two
independently controlled wheels, one on each side, plus a passive support point (caster
or skid). Steering is achieved by varying the speed of each wheel:

- **Forward:** Both wheels same speed, same direction
- **Reverse:** Both wheels same speed, opposite direction
- **Turn left:** Right wheel faster than left (or left wheel stopped/reversed)
- **Turn right:** Left wheel faster than right
- **Spin in place:** Wheels equal speed, opposite directions (zero-radius turn)

Zero-radius turning is a superpower for small robots — especially in swarm applications
where robots must reorient quickly in tight formations. Ackermann steering (car-like) and
omnidirectional drives (mecanum/holonomic) are alternatives, but both add cost and
complexity. Mecanum wheels alone cost $5-15 per set, consuming half our budget.

The kinematics of differential drive are well-understood:

```
Linear velocity:  v = (v_right + v_left) / 2
Angular velocity: ω = (v_right - v_left) / L

where L = distance between wheel centers (track width)
```

For a small robot with track width L ≈ 80-100mm, even modest speed differences produce
aggressive turns. This is desirable for reactive obstacle avoidance but requires careful
PID tuning for smooth line following.

## 3.2 Motor Selection: The Four Candidates

### 3.2.1 TT Motors (The "Yellow Motors")

The ubiquitous yellow TT (Tamiya-Type) gearmotor is the default choice for cheap robot
kits worldwide. Available for $0.40-1.00 each on AliExpress.

**Specifications (typical):**
- Voltage: 3-6V (rated 6V)
- No-load speed: ~200 RPM at 6V (with built-in gearbox, ~48:1 ratio)
- Stall torque: ~0.8 kg·cm at 6V
- Stall current: ~800 mA at 6V
- Weight: ~30g
- Shaft: Dual-flat output, fits TT motor wheels directly
- Size: 70mm × 22mm × 18mm

**Strengths:**
- Extremely cheap ($0.40-1.00 each)
- Universal wheel compatibility (TT motor wheels: $0.30-0.50/pair)
- Built-in plastic gearbox provides reasonable speed/torque ratio
- Millions of tutorials and designs use them

**Weaknesses:**
- **Large.** At 70mm long, two TT motors plus chassis width exceeds 100mm. This pushes
  the robot into "large" territory for a swarm unit.
- **Inefficient.** Plastic gear train has significant friction losses. Current draw is
  high for the delivered torque.
- **Imprecise.** Gear backlash is substantial. Speed matching between two "identical"
  motors is poor — the robot will veer without closed-loop control.
- **No encoder mounting point.** Adding quadrature encoders requires aftermarket encoder
  discs and sensors, adding $1-2 per motor.
- **Noisy.** The plastic gears produce audible whine.

**Verdict:** Acceptable for the absolute cheapest build. The large size is the main
objection for a compact swarm unit.

### 3.2.2 N20 Micro Gear Motors

The N20 is a micro metal gearmotor family named for its 12mm diameter, 10mm length motor
body (before gearbox). Available in dozens of gear ratios from 10:1 to 1000:1, with
speeds from 30 to 2000+ RPM.

**Specifications (typical, 100:1 ratio, 6V):**
- Voltage: 3-6V
- No-load speed: ~100-200 RPM at 6V (depending on exact ratio)
- Stall torque: ~1.0-1.5 kg·cm at 6V
- Stall current: ~600-800 mA at 6V
- Weight: ~10g
- Shaft: 3mm D-shaft
- Size: 12mm × 10mm + gearbox (total ~24-30mm length)

**Strengths:**
- **Compact.** At 12mm diameter and ~25mm length, N20 motors are 1/3 the volume of TT
  motors. Two N20s fit in a robot body under 80mm wide.
- **Metal gearbox.** Higher efficiency, less backlash, more durable than TT motor's
  plastic gears.
- **Wide ratio selection.** Choose exactly the speed/torque balance you need. For a
  small swarm robot, 100:1 or 150:1 is ideal (100-150 RPM → ~0.3-0.5 m/s with 30mm
  wheels).
- **Encoder variants available.** N20 motors with magnetic quadrature encoders are
  available for ~$2-3 each. The encoder adds ~5mm to the back of the motor.
- **3mm D-shaft** accepts press-fit wheels, gears, and 3D-printed hubs.

**Weaknesses:**
- **More expensive.** $1.00-2.00 each without encoder, $2.00-3.50 with encoder.
  A pair without encoders: $2-4. A pair with encoders: $4-7.
- **Wheels not included.** N20 wheels (rubber tire on plastic hub, 30-43mm diameter)
  cost $0.50-1.50 per pair.
- **3mm shaft** requires adapters for some wheel systems.

**Verdict:** The best choice for a compact swarm robot. The metal gearbox, small size,
and encoder option justify the $1-3 premium over TT motors. Our recommended configuration:
N20 with 100:1 ratio, without encoders (save $2-4), with 34mm rubber wheels.

### 3.2.3 Coreless DC Motors (Hollow Cup Motors)

Coreless motors eliminate the iron core of the rotor, replacing it with a self-supporting
copper coil shaped like a hollow cylinder. This design is used in drones, vibration motors,
and precision instruments.

**Specifications (typical 716 or 720 size):**
- Voltage: 3-3.7V
- No-load speed: 25,000-45,000 RPM (yes, tens of thousands)
- Stall torque: very low (~0.5 g·cm)
- Stall current: ~1.5-2.5 A
- Weight: 3-5g
- Size: 7mm × 16mm (716) or 7mm × 20mm (720)

**Strengths:**
- Extremely small and light
- Very fast response (low inertia)
- Cheap ($0.10-0.30 each in quantity)
- Used in ESP32 drone projects (so well-documented with ESP32)

**Weaknesses:**
- **Requires gearbox.** At 30,000+ RPM and nearly zero torque, a coreless motor cannot
  directly drive a wheel. You need a planetary gearbox (100:1 to 300:1), which adds
  $1-2 per motor and significant complexity.
- **Geared coreless = N20.** An N20 motor IS essentially a coreless motor with a metal
  planetary gearbox. Buying them separately doesn't save money.
- **Fragile.** The self-supporting coil is delicate. Gear coupling must be precise.
- **EMI.** Coreless motors produce significant electromagnetic interference that can
  affect WiFi/BLE performance if not properly decoupled.

**Verdict:** Not recommended as standalone components. If you want coreless motor benefits,
buy N20 gear motors — they integrate the coreless motor with a proper gearbox.

### 3.2.4 Micro Servo Motors (Continuous Rotation)

A continuous-rotation servo is a standard hobby servo modified for continuous rotation
instead of position control. The PWM signal controls speed and direction rather than angle.

**Specifications (SG90 continuous rotation variant):**
- Voltage: 4.8-6V
- Speed: ~60-100 RPM (unloaded)
- Torque: ~1.2-1.5 kg·cm
- Weight: ~9g
- Price: $0.80-1.50 each

**Strengths:**
- Integrated gearbox, motor, and driver — just connect power and signal
- Only one PWM pin per motor (instead of two for H-bridge)
- Direct wheel mounting possible (servo horn as wheel hub)

**Weaknesses:**
- **No true speed control.** Continuous rotation servos have poor speed linearity.
  "Neutral" (stopped) point varies between units and with temperature.
- **Cannot brake.** When the signal is "stop," the motor free-wheels. No active braking.
- **More expensive per pair** than N20 + DRV8833.
- **Larger** than N20 motors.
- **PWM frequency locked** to servo protocol (50 Hz). Cannot use higher frequencies.

**Verdict:** A viable shortcut that eliminates the motor driver, but the lack of precise
speed control makes them poor for line following and formation-keeping in swarms. Not
recommended for our design.

## 3.3 Motor Driver ICs

The motor driver converts low-current GPIO signals into high-current motor drive signals.
For differential drive with two DC motors, we need a dual H-bridge.

### 3.3.1 DRV8833 (Texas Instruments)

**The recommended choice.**

- Channels: 2 (dual H-bridge)
- Voltage: 2.7-10.8V
- Continuous current: 1.5A per channel (peak 2A)
- On-resistance: 360 mΩ (high-side + low-side)
- Control: 4 PWM inputs (IN1, IN2 per channel)
- Features: Internal current limiting, undervoltage lockout, thermal shutdown
- Package: DIP-available breakout boards, or bare MSOP-10
- **Price: $0.35-0.80** (breakout board, AliExpress). Bare IC: $0.15-0.30 (LCSC).

**Why DRV8833:**
- At $0.50 for a breakout board, it's the cheapest competent motor driver.
- 2.7V minimum input voltage means it works with a single Li-ion cell (3.0-4.2V).
- 1.5A continuous is more than enough for N20 motors (600-800 mA stall).
- Tiny breakout board (18.5 × 16mm) fits in the smallest chassis.
- Internal current limiting protects both the driver and motors from stall damage.
- No standby pin required (can be left floating or tied to VCC).

**Control truth table:**
```
IN1   IN2   Function
PWM   LOW   Forward, speed = PWM duty cycle
LOW   PWM   Reverse, speed = PWM duty cycle
LOW   LOW   Coast (motor free-wheels)
HIGH  HIGH  Brake (motor terminals shorted)
```

### 3.3.2 TB6612FNG (Toshiba)

- Channels: 2 (dual H-bridge) + standby
- Voltage: 2.5-13.5V motor, 2.7-5.5V logic
- Continuous current: 1.2A per channel (peak 3.2A)
- On-resistance: 500 mΩ
- Control: 6 inputs (PWM + IN1 + IN2 per channel) + STBY
- **Price: $0.50-1.20** (breakout board, AliExpress)

**Comparison with DRV8833:**
The TB6612 requires 6 GPIO pins (PWM, IN1, IN2 per motor) while the DRV8833 requires only
4 (IN1, IN2 per motor, with PWM applied directly to INx). On a GPIO-limited ESP32-CAM,
those 2 extra pins matter. On ESP32-S3, it's less critical. The TB6612 has slightly lower
continuous current and higher on-resistance. The DRV8833 wins on pin count, price, and
specifications.

### 3.3.3 L298N (STMicroelectronics)

- Channels: 2 (dual H-bridge)
- Voltage: 5-35V
- Continuous current: 2A per channel
- **Voltage drop: 1.4-3.2V** (bipolar transistors, not MOSFETs!)
- **Price: $1.00-2.00** (module with heatsink)
- **Size: 43 × 43mm** — enormous

**Verdict: Do not use.** The L298N is a relic of a bygone era. Its bipolar transistor
H-bridge drops 1.4-3.2V, which means from a 3.7V Li-ion cell, only 0.5-2.3V reaches the
motors. This is unacceptable. The L298N requires a 7-12V supply to function properly,
necessitating a 2S or 3S battery that adds weight, cost, and complexity. The module is
physically larger than our entire robot should be. The L298N appears in many tutorials
because of its historical ubiquity, not because it's appropriate for modern designs.

### 3.3.4 L9110S (LG Semicon)

- Channels: 2 (dual H-bridge)
- Voltage: 2.5-12V
- Continuous current: 0.8A per channel
- **Price: $0.30-0.60** (breakout board)

**Verdict:** Viable budget alternative to DRV8833. Lower current limit (0.8A) is marginal
for N20 motors under load — stall current can exceed this, potentially triggering thermal
shutdown. The DRV8833's 1.5A provides better margin. Use L9110S only if DRV8833 is
unavailable.

### 3.3.5 Driver Comparison

| Driver  | Voltage | Current | V_drop | Pins | Price  | Size     |
|---------|---------|---------|--------|------|--------|----------|
| DRV8833 | 2.7-10.8V | 1.5A  | 0.36V  | 4    | $0.50  | 18×16mm  |
| TB6612  | 2.5-13.5V | 1.2A  | 0.5V   | 6    | $0.80  | 20×20mm  |
| L9110S  | 2.5-12V   | 0.8A  | 0.7V   | 4    | $0.40  | 26×21mm  |
| L298N   | 5-35V     | 2A    | 2.0V   | 6    | $1.50  | 43×43mm  |

The DRV8833 is the clear winner: lowest voltage drop (maximizing motor voltage from a
single Li-ion cell), adequate current, fewest pins, small form factor, and cheap.

## 3.4 Wheels and Traction

### 3.4.1 N20 Motor Wheels

N20 motors use a 3mm D-shaft. Compatible wheels:

- **Rubber tire on plastic hub, 34mm diameter:** The sweet spot. $0.50-1.00/pair on
  AliExpress. Good traction, reasonable speed (with 100:1 motor at 150 RPM: ~0.27 m/s).
  Search "N20 motor wheel 34mm" or "3mm D-shaft wheel."

- **Rubber tire, 43mm diameter:** Faster (0.34 m/s) but raises the center of gravity.
  Same price.

- **Rubber tire, 26mm diameter:** Slower but more compact. Good for tight swarm formations.

- **3D printed wheels:** Print a hub that press-fits on 3mm D-shaft, add a rubber O-ring
  or silicone tubing for traction. Cost: ~$0.10 in filament.

**Recommendation:** 34mm rubber wheels, $0.50-1.00/pair from AliExpress.

### 3.4.2 TT Motor Wheels

TT motors have a unique cross-shaped shaft. TT-compatible wheels:

- **Yellow/Orange rubber wheels, 65mm diameter:** The "standard" TT wheel. $0.30-0.50/pair.
  65mm diameter is large for a swarm robot.

- **Smaller TT wheels (42mm):** Less common but available. $0.40-0.60/pair.

### 3.4.3 Traction Considerations

For a swarm robot operating on a flat surface (table, floor, arena):

- **Rubber tires** provide good traction on smooth surfaces. Silicone tires are even better
  but more expensive.
- **Foam tires** deform and grip well but wear quickly.
- **3D printed wheels without rubber** have very poor traction on smooth surfaces. Always
  add an O-ring or rubber band.
- **Traction matters for swarm formation control.** If wheels slip, the robot's actual
  heading diverges from commanded heading, making formation-keeping inaccurate.

## 3.5 The Third Wheel: Caster and Skid Options

Differential drive needs a third support point. Options:

### 3.5.1 Ball Caster

A steel or plastic ball in a socket, allowing omnidirectional rolling. The standard choice.

- **Metal ball caster (Pololu-style):** $1.00-2.00 each. 3/8" or 1/2" ball. Smooth
  rolling, low friction.
- **Plastic ball caster:** $0.30-0.80. Adequate for light robots.
- **DIY ball caster:** A marble or steel ball bearing in a 3D-printed or cardboard
  socket. Cost: ~$0.05.
- **AliExpress generic:** Search "robot ball caster wheel" — $0.30-0.80.

### 3.5.2 Swivel Caster Wheel

A small wheel on a vertical pivot. Common in furniture.

- **20-25mm swivel caster:** $0.30-0.50 on AliExpress
- More predictable than ball casters on carpeted surfaces
- Can catch on obstacles due to the pivot offset

### 3.5.3 Skid (Teflon Pad)

A low-friction pad that slides on the surface. The simplest and cheapest option.

- **Furniture felt pad:** $0.01 (from a pack of 100)
- **PTFE (Teflon) pad:** $0.05-0.10
- **Smooth plastic button or bottle cap:** Free

**Drawbacks:** Skids add turning resistance because they generate friction proportional to
robot weight. For a 100-200g robot on a smooth surface, this is negligible. On carpet, it's
problematic.

**Recommendation for swarm robot:** Plastic ball caster ($0.30-0.50) or DIY marble caster.
The ball caster provides the lowest turning resistance, which is important for accurate
zero-radius turns during formation maneuvers.

## 3.6 Motor Wiring and Protection

### 3.6.1 Basic Wiring

```
ESP32-S3 GPIO 38 (PWM) ──→ DRV8833 AIN1
ESP32-S3 GPIO 39 (PWM) ──→ DRV8833 AIN2
ESP32-S3 GPIO 40 (PWM) ──→ DRV8833 BIN1
ESP32-S3 GPIO 41 (PWM) ──→ DRV8833 BIN2

Battery + ──→ DRV8833 VCC (VM)
Battery - ──→ DRV8833 GND

DRV8833 AOUT1 ──→ Motor A terminal 1
DRV8833 AOUT2 ──→ Motor A terminal 2
DRV8833 BOUT1 ──→ Motor B terminal 1
DRV8833 BOUT2 ──→ Motor B terminal 2
```

### 3.6.2 Decoupling Capacitors (Critical!)

DC motors are electrically noisy. The commutator brushes create sparks that generate
broadband EMI. This noise can:

- Reset the ESP32
- Corrupt WiFi/BLE communication (critical for swarm operation!)
- Cause ADC readings to fluctuate wildly
- Interfere with camera image capture

**Required capacitors:**
1. **100nF ceramic capacitor across each motor terminal.** Solder directly to the motor
   leads, as close to the motor body as possible. This suppresses high-frequency brush
   noise. ($0.01 each, $0.04 total for 4 caps on 2 motors.)

2. **10-100µF electrolytic capacitor on DRV8833 VCC.** Prevents motor current spikes
   from drooping the supply voltage. ($0.02-0.05.)

3. **100nF ceramic capacitor on ESP32 3.3V rail.** Standard MCU decoupling. Usually
   already present on the dev board.

**Total cost of proper decoupling: ~$0.10.** Skipping this is a false economy that will
cause hours of debugging mysterious WiFi dropouts and sensor glitches.

### 3.6.3 Flyback Diodes

The DRV8833 has internal flyback diodes (body diodes of the MOSFETs), so external flyback
diodes are not required. If using a bare H-bridge (e.g., discrete MOSFETs), add 1N4148
diodes across each motor terminal.

## 3.7 Speed and Torque Calculations

Let's verify our motor choice is appropriate.

**Target robot specifications:**
- Mass: ~150-200g (including battery)
- Wheel diameter: 34mm (radius = 17mm = 0.017m)
- Desired speed: 0.2-0.5 m/s
- Surface: smooth floor or tabletop

**Required wheel RPM for 0.3 m/s:**
```
v = ω × r
ω = v / r = 0.3 / 0.017 = 17.6 rad/s = 168 RPM
```

**N20 100:1 at 3.7V (single Li-ion cell):**
- No-load speed: ~100 RPM (3.7V is below rated 6V)
- Loaded speed (light robot): ~70-90 RPM
- Resulting speed: ~0.13-0.16 m/s

This is on the slow side. Options:
1. **Use 50:1 ratio:** ~200 RPM no-load, ~150 RPM loaded → 0.27 m/s. Less torque but
   sufficient for a light robot.
2. **Use 30:1 ratio:** ~300 RPM → 0.45 m/s. Good speed but may lack torque on inclines.
3. **Boost voltage to 5V:** 100:1 gives ~130 RPM → 0.23 m/s. Requires boost converter.
4. **Use larger wheels (43mm):** Increases speed by 26% for same RPM.

**Recommendation:** N20 with 50:1 ratio + 34mm wheels, or 100:1 ratio + 43mm wheels.
Both achieve ~0.25-0.30 m/s, which is appropriate for a swarm robot. Formation maneuvers
don't require high speed; precise low-speed control is more important.

**Torque check:**
- N20 100:1 stall torque at 3.7V: ~0.8 kg·cm
- Force at wheel: 0.8 / 1.7 = 0.47 kg = 4.6N
- Robot weight force: 0.2 × 9.81 = 1.96N
- Climbing angle: arcsin(4.6/1.96) — the motor can accelerate the robot at >1g

Torque is not a concern for a 200g robot on a flat surface. Even at 50:1, the torque is
more than adequate.

## 3.8 Closed-Loop vs. Open-Loop Control

### 3.8.1 The Case for Open-Loop (No Encoders)

Open-loop control means: set PWM duty cycle, hope for the best. The motor speed depends on
supply voltage, load, temperature, and manufacturing tolerances.

**Why open-loop is acceptable for our swarm robot:**

1. **Cost.** Encoders add $2-4 per robot (encoder motors or aftermarket encoder kits).
   For a swarm of 10, that's $20-40 — nearly the cost of an additional robot.

2. **Vision-based correction.** The camera provides a feedback loop that encoders cannot:
   visual servoing. A robot following a line doesn't need to know its wheel RPM; it needs
   to keep the line centered in the camera frame. The camera IS the feedback sensor.

3. **Swarm-based correction.** In a swarm, relative positioning between robots (via
   ESP-NOW ranging or visual detection) provides external feedback that compensates for
   individual motor inaccuracies.

4. **Simplified software.** No encoder ISR, no PID loop for speed, no calibration table
   for motor-to-motor matching.

### 3.8.2 The Case for Closed-Loop (With Encoders)

Open-loop differential drive has a fundamental problem: **the robot cannot drive straight.**
If the left motor is 5% faster than the right (common), the robot will curve. Without
encoders, correcting this requires an external reference (camera, line, wall).

**When encoders are worth the cost:**

1. **Dead reckoning navigation.** If the robot needs to drive to (x, y) without visual
   landmarks, encoders are essential.
2. **Precise formation control.** Swarm formations require accurate relative positioning.
   Encoders improve straight-line accuracy, reducing the load on the swarm's positioning
   system.
3. **Speed matching.** For leader-follower behaviors, the follower must match the leader's
   speed. Encoders enable speed-based control rather than PWM-based control.

**Compromise: add encoders later.** N20 motors with and without encoders have the same
mounting pattern and shaft. Start without encoders ($1.50/motor). If open-loop control
proves insufficient for your swarm algorithms, upgrade to encoder motors ($2.50/motor) —
a $2 per-robot upgrade that doesn't require chassis redesign.

### 3.8.3 Encoder Options for N20 Motors

If you choose encoders:

- **Magnetic quadrature encoder (built-in):** Integrated into the motor housing. Hall
  effect sensor reads a magnetic disc on the motor shaft (before the gearbox). Resolution:
  7 pulses per revolution × 2 channels × 4 edges = 28 counts per motor revolution.
  With 100:1 gearbox: 2,800 counts per output revolution. Price premium: ~$1-2/motor.

- **Aftermarket encoder disc + IR sensor:** A slotted disc attached to the output shaft
  with an IR break-beam sensor. Resolution: 20 slots = 20 counts per revolution.
  Price: ~$0.50/motor. Lower resolution but simpler.

## 3.9 Motor Driver Software Interface

### 3.9.1 Arduino Framework

```cpp
#include <Arduino.h>

// Motor pins (DRV8833)
#define MOTOR_A_IN1 38
#define MOTOR_A_IN2 39
#define MOTOR_B_IN1 40
#define MOTOR_B_IN2 41

// PWM configuration
#define PWM_FREQ 20000    // 20 kHz (inaudible)
#define PWM_RESOLUTION 8  // 0-255

void setupMotors() {
    // ESP32 Arduino core: use ledcAttach (v3.x)
    ledcAttach(MOTOR_A_IN1, PWM_FREQ, PWM_RESOLUTION);
    ledcAttach(MOTOR_A_IN2, PWM_FREQ, PWM_RESOLUTION);
    ledcAttach(MOTOR_B_IN1, PWM_FREQ, PWM_RESOLUTION);
    ledcAttach(MOTOR_B_IN2, PWM_FREQ, PWM_RESOLUTION);
}

void setMotor(int in1, int in2, int speed) {
    // speed: -255 to 255
    if (speed >= 0) {
        ledcWrite(in1, speed);
        ledcWrite(in2, 0);
    } else {
        ledcWrite(in1, 0);
        ledcWrite(in2, -speed);
    }
}

void drive(int leftSpeed, int rightSpeed) {
    setMotor(MOTOR_A_IN1, MOTOR_A_IN2, leftSpeed);
    setMotor(MOTOR_B_IN1, MOTOR_B_IN2, rightSpeed);
}

// Differential drive helpers
void forward(int speed)  { drive(speed, speed); }
void reverse(int speed)  { drive(-speed, -speed); }
void turnLeft(int speed)  { drive(-speed, speed); }
void turnRight(int speed) { drive(speed, -speed); }
void stop()               { drive(0, 0); }
```

### 3.9.2 ESP-IDF MCPWM

For production firmware, ESP-IDF's MCPWM provides hardware-level motor control:

```c
#include "driver/mcpwm_prelude.h"

mcpwm_timer_handle_t timer;
mcpwm_oper_handle_t operators[2];
mcpwm_cmpr_handle_t comparators[4];
mcpwm_gen_handle_t generators[4];

void setup_mcpwm_motors(void) {
    // Timer: 1 MHz resolution, 1 kHz PWM
    mcpwm_timer_config_t timer_cfg = {
        .group_id = 0,
        .clk_src = MCPWM_TIMER_CLK_SRC_DEFAULT,
        .resolution_hz = 1000000,
        .count_mode = MCPWM_TIMER_COUNT_MODE_UP,
        .period_ticks = 1000,
    };
    mcpwm_new_timer(&timer_cfg, &timer);
    
    // Create operators and comparators for 2 motors × 2 directions
    for (int i = 0; i < 2; i++) {
        mcpwm_operator_config_t oper_cfg = { .group_id = 0 };
        mcpwm_new_operator(&oper_cfg, &operators[i]);
        mcpwm_operator_connect_timer(operators[i], timer);
        
        for (int j = 0; j < 2; j++) {
            mcpwm_comparator_config_t cmp_cfg = {};
            mcpwm_new_comparator(operators[i], &cmp_cfg, 
                                 &comparators[i*2+j]);
            
            mcpwm_generator_config_t gen_cfg = {
                .gen_gpio_num = 38 + i*2 + j, // GPIO 38,39,40,41
            };
            mcpwm_new_generator(operators[i], &gen_cfg, 
                               &generators[i*2+j]);
        }
    }
    
    mcpwm_timer_enable(timer);
    mcpwm_timer_start_stop(timer, MCPWM_TIMER_START_NO_STOP);
}
```

The MCPWM approach provides:
- Hardware dead-time insertion (prevents H-bridge shoot-through)
- Synchronized PWM updates (both motors change simultaneously)
- Hardware fault input (emergency stop on overcurrent)
- Timer capture for encoder reading (no interrupts needed)

## 3.10 Swarm Implications of Drive System Design

### 3.10.1 Uniformity Matters

In a swarm, every robot should respond identically to the same motor command. In reality:
- Motor manufacturing tolerances cause ±10-20% speed variation at the same voltage
- Gear train friction varies between units
- Wheel diameter variations (±0.5mm) affect ground speed
- Battery voltage affects motor speed (3.0V dead cell vs 4.2V full)

**Mitigations:**
1. **Per-robot calibration table.** During setup, each robot drives a measured distance
   and records its own PWM-to-speed mapping. Store in ESP32 flash (NVS).
2. **Battery voltage compensation.** Read battery voltage via ADC. Scale PWM inversely
   with voltage to maintain constant motor voltage as battery discharges.
3. **Vision-based calibration.** In a swarm, one robot can observe another's motion and
   wirelessly send correction factors.

### 3.10.2 Formation-Keeping Requirements

Swarm formations (line, circle, triangle, V-shape) require robots to maintain relative
positions. The drive system's precision directly affects formation accuracy:

- **Open-loop:** ±15-25% speed accuracy → formation error accumulates at ~5-10cm per
  meter of travel. Requires frequent visual correction.
- **Closed-loop with encoders:** ±2-5% speed accuracy → formation error ~1-2cm per meter.
  Acceptable for most demonstrations.
- **Vision-corrected open-loop:** Error depends on camera frame rate and processing speed.
  At 10 FPS with color blob detection, correction latency is ~100-200ms → ±3-5cm accuracy
  at 0.3 m/s.

For our budget constraint, open-loop with vision correction is the recommended approach.

### 3.10.3 Power-Normalized Speed Commands

When one robot broadcasts a speed command to the swarm (e.g., "all robots: speed = 0.2 m/s"),
each robot must translate this to its own PWM value. A shared velocity abstraction layer:

```cpp
class SwarmMotor {
    float pwm_to_mps;  // calibration: PWM units per m/s
    float voltage_comp; // battery voltage compensation factor
    
public:
    void setVelocity(float left_mps, float right_mps) {
        int left_pwm  = (int)(left_mps * pwm_to_mps * voltage_comp);
        int right_pwm = (int)(right_mps * pwm_to_mps * voltage_comp);
        drive(constrain(left_pwm, -255, 255), 
              constrain(right_pwm, -255, 255));
    }
};
```

This abstraction ensures that swarm-level velocity commands produce consistent real-world
speeds across all units, despite motor and battery variations.

## 3.11 Bill of Materials: Drive System

| Component | Qty | AliExpress | Amazon | Notes |
|-----------|-----|-----------|--------|-------|
| N20 gear motor, 6V, 100:1 | 2 | $1.00-1.50 ea | $3.00 ea | Search "N20 motor 100RPM 6V" |
| DRV8833 breakout board | 1 | $0.35-0.80 | $1.50 (2-pack) | Search "DRV8833 motor driver" |
| Rubber wheels, 34mm, 3mm D-shaft | 1 pair | $0.50-1.00 | $2.00 | Search "N20 wheel 34mm" |
| Ball caster, 3/8" or 1/2" | 1 | $0.30-0.50 | $1.00 | Search "robot ball caster" |
| 100nF capacitors | 4 | $0.04 | $0.20 | Ceramic, for motor EMI |
| 100µF electrolytic | 1 | $0.03 | $0.15 | For motor supply rail |

**Drive system subtotal:**
- AliExpress: $3.72 - $5.37
- Amazon: $10.85+

**For a swarm of 10 (AliExpress bulk):** ~$35-45 for all drive components. Some sellers
offer 10-packs of N20 motors for $8-12 (effectively $0.80-1.20/motor).

## 3.12 Summary

The drive system is one of the most cost-sensitive subsystems. Our recommended configuration:

- **Motors:** 2× N20 micro gear motors, 100:1 ratio, 6V rated (~$2.00-3.00/pair)
- **Driver:** DRV8833 dual H-bridge breakout (~$0.50)
- **Wheels:** 34mm rubber on plastic hub, 3mm D-shaft (~$0.75/pair)
- **Support:** Plastic ball caster (~$0.40)
- **Control:** Open-loop PWM with vision-based correction (no encoders needed initially)
- **Total drive cost: ~$3.65-4.65**

This gives us a compact, efficient differential drive system that fits in a robot body under
80mm wide, operates from a single Li-ion cell, and provides adequate speed (0.15-0.30 m/s)
and torque for a 200g swarm robot.
