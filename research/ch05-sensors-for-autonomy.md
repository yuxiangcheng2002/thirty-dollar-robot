# Chapter 5: Sensors for Autonomy

## 5.1 The Sensor Budget

On a $30 robot where the MCU+camera consumes $5-7 and the drive system takes $4-5, the
sensor budget is tight: **$2-4 for all non-camera sensors.** Every dollar spent on sensors
is a dollar not spent on power, structure, or contingency.

The key insight from Chapter 4 is that the camera already provides rich sensing — line
detection, color tracking, obstacle awareness. Dedicated sensors supplement the camera in
domains where it's weak: close-range obstacle detection (camera has a blind spot below its
FOV), precise distance measurement, inertial estimation, and ground-truth line following
in poor lighting.

For a swarm robot, there's an additional consideration: **every sensor added multiplies
across the fleet.** A $1 sensor on 100 robots is $100. Sensor choices must survive the
swarm scaling test.

## 5.2 IR Proximity/Obstacle Sensors

### 5.2.1 Digital IR Obstacle Avoidance Module

The cheapest distance sensor available. A matched IR LED and phototransistor pair with a
comparator IC, outputting a digital HIGH/LOW based on whether an obstacle is within a
threshold distance (adjustable via potentiometer, typically 2-30cm).

**Specifications:**
- Detection range: 2-30cm (adjustable)
- Output: Digital (HIGH = clear, LOW = obstacle), or analog voltage
- Voltage: 3.3-5V
- Current: 20-40 mA (IR LED is always on)
- Size: ~30 × 14mm (small PCB module)
- **Price: $0.20-0.50 each** (AliExpress, search "IR obstacle avoidance module")

**Strengths:**
- Absurdly cheap. Two modules for left/right obstacle detection: $0.40-1.00.
- Single GPIO pin per sensor (digital input). No ADC needed.
- Fast response (~1ms). Much faster than ultrasonic.
- Works in complete darkness (active IR illumination).
- Tiny and light.

**Weaknesses:**
- Binary output only: obstacle or no obstacle. No distance information.
- Sensitive to ambient IR (sunlight saturates the sensor — outdoor use is unreliable).
- Black surfaces absorb IR and are poorly detected.
- Detection angle is narrow (~15-20°). Need multiple sensors for coverage.

**Swarm application:** Mount one on each side (left/right) of the robot. Provides binary
obstacle information for reactive avoidance. In a swarm, combine with ESP-NOW broadcasts:
when one robot detects an obstacle, it warns nearby robots of the obstacle's approximate
location.

**Recommendation:** Include 2× IR obstacle modules in the base design. Total: $0.40-1.00.

### 5.2.2 Sharp GP2Y0A21 Analog IR Distance Sensor

A more sophisticated IR sensor that outputs an analog voltage proportional to distance.

**Specifications:**
- Detection range: 10-80cm
- Output: Analog voltage (inverse relationship to distance)
- Voltage: 4.5-5.5V (needs 5V — doesn't work at 3.3V!)
- Current: ~30 mA
- **Price: $1.50-3.00 each** (AliExpress)

**Verdict:** Too expensive and requires 5V. Not suitable for our budget or single-cell
Li-ion power system. The digital IR modules at $0.30 are a better fit.

### 5.2.3 VL53L0X / VL53L1X Time-of-Flight Sensor

Laser-based distance sensor using time-of-flight measurement.

**Specifications:**
- VL53L0X: Range 30-1200mm, ±3% accuracy, I2C, $1.00-1.80 (AliExpress)
- VL53L1X: Range 40-4000mm, ±3% accuracy, I2C, $1.50-2.50 (AliExpress)
- Voltage: 2.6-3.5V (perfect for 3.3V systems)
- Update rate: Up to 50 Hz

**Strengths:**
- True distance measurement (not just obstacle/no-obstacle).
- Insensitive to target color (works on black surfaces, unlike IR reflective).
- I2C interface uses only 2 GPIO pins (shared bus — add multiple sensors on same bus with
  address changes or XSHUT pin multiplexing).
- Low power.
- Tiny (4.4 × 2.4 × 1.0 mm for bare sensor; ~13 × 10mm for breakout board).

**Weaknesses:**
- $1.00-2.50 each is expensive relative to $0.30 IR modules.
- Narrow field of view (~25° cone). Misses obstacles outside the beam.
- Maximum range of 1.2m (VL53L0X) is adequate but not generous.

**Swarm application:** A single forward-facing VL53L0X provides precise distance to the
robot ahead in a formation. This enables accurate following distance in leader-follower
chains. Alternatively, one VL53L0X can replace two digital IR modules while providing
richer data.

**Recommendation:** Optional upgrade. Include if budget allows ($1.00-1.80). Not in the
base "bare minimum" BOM but included in the "full featured" BOM.

## 5.3 Ultrasonic Distance Sensors

### 5.3.1 HC-SR04

The classic ultrasonic rangefinder.

**Specifications:**
- Range: 2-400cm
- Accuracy: ±3mm
- Trigger: 10µs pulse on Trigger pin, measure echo pulse width on Echo pin
- Voltage: 5V (Echo pin outputs 5V — needs level shifter for 3.3V ESP32!)
- Current: 15 mA
- Size: 45 × 20 × 15mm
- **Price: $0.50-1.00** (AliExpress)

**Strengths:**
- Cheap and accurate.
- Wide detection angle (~30°) covers more area than IR or ToF.
- Long range (4m) — useful for room-scale navigation.

**Weaknesses:**
- **Requires 5V logic levels.** The Echo pin outputs 5V. Connecting directly to ESP32
  GPIO (3.3V tolerant) risks damage. A voltage divider (2 resistors, $0.02) fixes this,
  but it's an extra wiring step that's easy to forget.
- **Large.** At 45×20mm, the HC-SR04 is physically large relative to our compact robot.
- **Slow.** Each measurement takes 2-30ms depending on distance (speed of sound round-trip).
  At 30cm, measurement takes ~1.8ms. At 4m, ~24ms. This limits update rate to ~30-50 Hz
  at close range, less at long range.
- **Ultrasonic cross-talk.** In a swarm, multiple robots pinging ultrasonics simultaneously
  interfere with each other. Robot A's echo is received by Robot B, producing false distance
  readings. This is a **critical flaw for swarm deployment.**

**Swarm interference mitigation:**
- Time-division: coordinate via ESP-NOW so only one robot pings at a time. Reduces update
  rate proportionally to swarm size (N robots → 1/N update rate per robot).
- Frequency coding: not possible with HC-SR04 (fixed 40 kHz transducer).
- Just don't use ultrasonics in swarms.

**Recommendation:** Avoid for swarm robots due to cross-talk. Use IR modules or VL53L0X
instead.

### 5.3.2 HC-SR04P (3.3V Variant)

A 3.3V-compatible version of HC-SR04. Operates at 3.3-5V, Echo pin output matches input
voltage. Price: $0.60-1.20.

Solves the voltage level problem but not the swarm cross-talk problem. Still not
recommended for swarm use.

## 5.4 Line Following Sensors

### 5.4.1 IR Reflective Sensor Array (3-5 Channel)

A PCB with 3-5 IR LED/phototransistor pairs pointing downward, detecting the reflectance
of the surface below. Dark surfaces (line) reflect less IR than light surfaces (background).

**Common modules:**
- **3-channel array:** $0.40-0.80 (AliExpress, search "3 channel line following sensor")
- **5-channel array:** $0.60-1.20 (search "5 channel TCRT5000 line tracking")
- **8-channel array:** $1.00-2.00 (search "8 channel line following sensor")

**Specifications (3-channel):**
- Detection distance: 1-15mm from surface (ideal: 3-8mm)
- Output: Digital (per channel) or analog
- Voltage: 3.3-5V
- Size: ~50 × 15mm (3-channel)

**Strengths:**
- Fast response (<1ms). Much faster than camera-based line following.
- Works in any lighting (active IR illumination).
- Simple digital output: center sensor on line, left/right sensors indicate drift direction.
- Extremely reliable. No image processing, no threshold tuning, no motion blur.

**Weaknesses:**
- Fixed installation height and angle (must be 3-8mm above floor).
- Only detects lines directly below the sensor, no look-ahead.
- Additional cost ($0.40-1.20) for functionality the camera can provide.
- Fixed sensor spacing limits detectable line widths.

**When to include:**
- If line following is a primary swarm behavior and must work in variable lighting.
- If the camera is forward-facing (not angled down) and cannot see the floor.
- If you want dead-simple, reliable line detection without vision processing.

**Recommendation:** Include a 3-channel array ($0.50) in the "full featured" BOM. Not in
the "bare minimum" BOM (camera handles line following).

### 5.4.2 Camera-Based Line Following (Recap)

As detailed in Chapter 4, Section 4.4.3, the downward-angled camera can detect lines
via grayscale thresholding. Advantages: more flexible, no extra hardware. Disadvantages:
more CPU usage, sensitive to lighting changes, slower update rate (10-15 FPS vs sensor's
1000+ Hz).

**For swarm line following:** Camera-based is preferred because it uses no extra GPIO and
requires no extra mounting. The 10-15 FPS update rate is sufficient for robots traveling
at 0.2-0.3 m/s.

## 5.5 Inertial Measurement Unit (IMU)

### 5.5.1 MPU6050 (InvenSense / TDK)

6-axis IMU: 3-axis gyroscope + 3-axis accelerometer.

**Specifications:**
- Gyroscope: ±250/500/1000/2000 °/s, 16-bit resolution
- Accelerometer: ±2/4/8/16 g, 16-bit resolution
- Interface: I2C (up to 400 kHz)
- On-chip DMP (Digital Motion Processor) for sensor fusion
- Voltage: 2.375-3.46V (perfect for 3.3V)
- **Price: $0.50-1.00** (breakout module, AliExpress)

**Strengths:**
- Provides heading (yaw) information via gyroscope integration. Critical for dead reckoning
  when no visual reference is available.
- Detects collisions and tilt via accelerometer.
- I2C interface: only 2 GPIO pins (shared with other I2C devices).
- On-chip DMP offloads sensor fusion from the ESP32.
- Cheap enough to include on every swarm unit.

**Weaknesses:**
- **Gyroscope drift.** The MPU6050 gyroscope drifts ~1-5°/minute. After 10 minutes,
  heading estimate is off by 10-50°. Periodic calibration against a visual reference or
  magnetometer is needed.
- **No magnetometer.** Heading cannot be referenced to magnetic north. For indoor swarm
  robots on a table, magnetic north is irrelevant (local frame of reference), but the
  drift problem remains.
- **Vibration sensitivity.** Motor vibration corrupts accelerometer readings. Low-pass
  filtering is essential.

**Swarm application:**
- **Turn accuracy.** Without an IMU, open-loop turns are ±15-20° inaccurate. With IMU
  gyroscope: ±1-3° accuracy for quick turns (drift hasn't accumulated yet). This
  dramatically improves formation maneuvers.
- **Collision detection.** Sudden accelerometer spike = collision. Broadcast collision
  events to the swarm.
- **Heading consensus.** In a swarm, robots can share their IMU-derived headings and
  use consensus algorithms to correct individual drift. If 5 robots agree they've all
  turned 90°, outlier measurements can be rejected.

**Recommendation:** Include in the "full featured" BOM ($0.60). Optional for "bare minimum."
The heading improvement for formation control is significant.

### 5.5.2 ICM-20948 / BMI270 / LSM6DS3

More recent IMUs with better drift, lower noise, and sometimes integrated magnetometer.
Prices: $1.50-4.00 for breakout modules. Not cost-justified for our build. The MPU6050
at $0.60 is adequate.

### 5.5.3 Magnetometer (HMC5883L / QMC5883L)

3-axis magnetometer for compass heading. $0.50-1.00 (breakout module).

**For indoor swarm robots:** Generally not useful. Indoor magnetic fields are distorted by
building structure, electronics, and motors. The motors on the robot itself generate
magnetic fields that corrupt magnetometer readings unless the sensor is mounted far from
the motors (impractical on a tiny robot).

**Recommendation:** Do not include. The IMU gyroscope + visual references provide better
heading information than a magnetometer in an indoor environment.

## 5.6 Encoder Options for Closed-Loop Motor Control

### 5.6.1 Magnetic Quadrature Encoders (Built-in to N20)

As discussed in Chapter 3, Section 3.8.3:

- N20 motors with integrated Hall effect quadrature encoders
- Resolution: 7 pulses/rev × 4 edges × 100:1 gearbox = 2800 counts/revolution
- 2 GPIO pins per motor (4 total for both motors)
- Price premium: ~$1-2 per motor ($2-4 total for pair)

**When to include:** If dead reckoning accuracy matters more than the $2-4 cost. For swarm
formations that require precise relative positioning without visual feedback, encoders are
valuable.

### 5.6.2 Optical Encoders (Aftermarket)

A slotted disc on the motor shaft with IR break-beam sensor:
- Resolution: 20 slots = 20 counts/revolution (vs 2800 for Hall encoders)
- 1-2 GPIO pins per motor
- Price: ~$0.30-0.80 per motor (disc + sensor)

**Lower resolution but cheaper.** For basic speed matching (left motor ≈ right motor speed),
20 counts/revolution is sufficient. For precise odometry, it's too coarse.

### 5.6.3 Back-EMF Speed Sensing (Free!)

An advanced technique: measure the back-EMF voltage of the motor during the PWM "off"
phase to estimate motor speed. Requires no additional hardware — just an ADC reading of
the motor terminal voltage when the H-bridge is in coast mode.

**Implementation:**
1. During a brief PWM "off" window (coast mode), the motor generates a voltage proportional
   to its speed.
2. Read this voltage via ADC through the DRV8833's output pins.
3. Compute speed from back-EMF voltage.

**Challenges:** Noise, timing (must read during the exact off-phase), DRV8833 output
impedance affects reading. Experimentally tricky but possible. Saves the encoder cost
entirely.

**Recommendation for swarm builds:** Back-EMF sensing is a research project in itself.
For reliable builds, use either open-loop (cheapest) or Hall encoders (most reliable).
Optical encoders are a middle ground.

## 5.7 Battery Voltage Monitoring

A critical sensor for autonomous operation: knowing how much battery remains.

**Implementation:** Voltage divider (2 resistors) from battery terminal to ADC input.

```
Battery + ──┬── R1 (100kΩ) ──┬── R2 (100kΩ) ──┬── GND
             │                 │                 │
             │                 └── To ESP32 ADC   │
             │                     (GPIO 4)       │
             └─────────────────────────────────────┘
```

Divider ratio: 1:2 → 4.2V battery reads as 2.1V at ADC (within ESP32's 0-3.3V range).

**Cost:** 2× 100kΩ resistors = $0.02 total.

**Swarm application:** Robots broadcast their battery voltage via ESP-NOW. The swarm
coordinator can:
- Route high-battery robots to far tasks, low-battery to nearby tasks
- Signal low-battery robots to return to charging station
- Estimate remaining swarm operational time

## 5.8 Bumper/Contact Switches

The simplest possible sensor: a mechanical switch that closes when the robot touches an
obstacle.

**Micro switch (limit switch):**
- Price: $0.05-0.15 each (AliExpress, buy in packs of 10-20)
- 1 GPIO pin each (digital input with internal pull-up)

**Mounting:** Attach to the front of the chassis with a small lever or bumper plate that
activates the switch on contact.

**Swarm application:** Binary collision detection. Faster than any other sensor (mechanical
switch activates in <1ms). Useful as a last-resort obstacle detector when all other
sensors fail.

**Recommendation:** Include 1-2 micro switches in the "full featured" BOM ($0.10-0.30).
They're essentially free and provide a safety net.

## 5.9 Sensor Fusion Architecture

With camera, IR proximity, optional IMU, and optional line following array, the robot has
multiple overlapping sensor modalities. A sensor fusion architecture combines them:

```
┌─────────────────────────────────────────────────┐
│                  SENSOR LAYER                    │
│                                                  │
│  Camera ──→ [Color Blob] ──→ Neighbor bearings   │
│         ──→ [Line Detect] ──→ Line position      │
│         ──→ [Floor Seg]  ──→ Obstacle map        │
│                                                  │
│  IR L/R ──→ [Threshold]  ──→ Side obstacles      │
│                                                  │
│  IMU    ──→ [Gyro Integ] ──→ Heading             │
│         ──→ [Accel Filt] ──→ Collision detect    │
│                                                  │
│  Battery──→ [ADC Read]   ──→ Charge level        │
│                                                  │
│  ESP-NOW──→ [Msg Parse]  ──→ Neighbor positions  │
│                                                  │
└─────────────┬───────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────┐
│                FUSION LAYER                      │
│                                                  │
│  Local obstacle map (ego-centric):               │
│    Front: camera floor seg + IR proximity        │
│    Sides: IR proximity + camera peripheral       │
│    Rear:  ESP-NOW warnings from behind robots    │
│                                                  │
│  Heading estimate:                               │
│    IMU gyro (short-term) + camera (long-term)    │
│                                                  │
│  Neighbor positions:                             │
│    Camera bearing + ESP-NOW distance + shared    │
│    position broadcasts                           │
│                                                  │
└─────────────┬───────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────┐
│              BEHAVIOR LAYER                      │
│                                                  │
│  Obstacle avoidance (reactive)                   │
│  Line following (PID)                            │
│  Formation keeping (swarm)                       │
│  Exploration (random walk + obstacle avoidance)  │
│                                                  │
└─────────────────────────────────────────────────┘
```

### 5.9.1 Update Rates by Sensor

| Sensor | Update Rate | Latency | Priority |
|--------|-----------|---------|----------|
| IR proximity (digital) | 1000 Hz | <1ms | Highest (safety) |
| Bumper switch | Instant | <1ms | Highest (safety) |
| IMU (gyroscope) | 100-500 Hz | 1-2ms | High |
| Camera (processing) | 10-15 Hz | 30-100ms | Medium |
| ESP-NOW (receive) | Event-driven | 1-5ms | Medium |
| Battery voltage | 1 Hz | 10ms | Low |

The fast sensors (IR, bumper, IMU) run on the real-time core (Core 1). The slow sensors
(camera, ESP-NOW) run on Core 0. This prevents vision processing from delaying safety-
critical obstacle avoidance.

## 5.10 Sensor Placement on the Robot

```
                   ┌─────────────┐
                   │   Camera    │ ← Forward-facing or 45° down
                   │  (OV2640)   │
          ┌────────┼─────────────┼────────┐
          │IR Left │             │IR Right│
          │  ◄──   │  ESP32-S3   │   ──►  │
          │        │             │        │
          │        │    DRV8833  │        │
          │        │             │        │
          │ [Motor]│             │[Motor] │
          │   ○    │             │   ○    │
          │ Wheel  │ [Battery]   │ Wheel  │
          └────────┼─────────────┼────────┘
                   │  IMU (opt)  │
                   │  Ball caster│
                   └─────────────┘
```

**Key placement decisions:**

1. **Camera: front-center, elevated.** Mount above or in front of the motors for an
   unobstructed view. Tilt adjustable via mount.

2. **IR sensors: front corners, 30-45° outward.** Left sensor angles left, right angles
   right. Together they cover a ~120° arc ahead of the robot. Place at bumper height
   (2-5cm above ground) to detect table-height obstacles.

3. **IMU: center of robot, away from motors.** Motor vibration and magnetic fields
   corrupt IMU readings. Mount on the main PCB/ESP32 board, as far from motors as the
   chassis allows. Apply software filtering (complementary filter or Kalman filter).

4. **Line following array (if used): bottom-center, front.** Mount 3-8mm above the floor,
   ahead of the wheel axle. This provides slight look-ahead.

5. **Battery voltage divider:** On the main board, connected to battery terminal.
   No placement sensitivity.

## 5.11 Sensor Cost Summary

### Bare Minimum Configuration ($0.50)

| Sensor | Qty | Cost | GPIO Used |
|--------|-----|------|-----------|
| IR obstacle module | 2 | $0.60 | 2 digital |
| Battery voltage divider | 1 | $0.02 | 1 ADC |
| **Total** | | **$0.62** | **3 pins** |

The camera provides: line following, color tracking, forward obstacle detection.
IR modules cover the camera's side blind spots.

### Full Featured Configuration ($3.00)

| Sensor | Qty | Cost | GPIO Used |
|--------|-----|------|-----------|
| IR obstacle module | 2 | $0.60 | 2 digital |
| 3-channel line following array | 1 | $0.50 | 3 digital |
| MPU6050 IMU | 1 | $0.60 | 2 I2C (shared) |
| Micro bump switches | 2 | $0.20 | 2 digital |
| Battery voltage divider | 1 | $0.02 | 1 ADC |
| VL53L0X ToF sensor | 1 | $1.20 | 2 I2C (shared) |
| **Total** | | **$3.12** | **10 pins** |

All 10 pins are available on the ESP32-S3 after camera and motor allocation.

### Recommended Configuration ($1.20)

| Sensor | Qty | Cost | GPIO Used |
|--------|-----|------|-----------|
| IR obstacle module | 2 | $0.60 | 2 digital |
| MPU6050 IMU | 1 | $0.60 | 2 I2C (shared) |
| Battery voltage divider | 1 | $0.02 | 1 ADC |
| **Total** | | **$1.22** | **5 pins** |

The IMU's heading information significantly improves turn accuracy and formation keeping.
Camera handles line following. IR modules handle side obstacle detection. This is the
best cost-performance balance.

## 5.12 Swarm-Specific Sensing Considerations

### 5.12.1 Sensors as Shared Resources

In a swarm, sensor information is a shared resource. A robot that detects an obstacle
broadcasts this information; nearby robots benefit without needing their own detection.
This means:

- **The swarm's effective sensor coverage exceeds any individual's.** 10 robots with
  forward-facing sensors collectively cover 360° around their group centroid.
- **Sensor failures are tolerable.** If one robot's IR sensor fails, neighboring robots
  compensate.
- **Sensor data fusion across robots** requires shared coordinate frames (or at least
  relative transformations), which is a software challenge addressed in Chapter 8.

### 5.12.2 Avoiding Sensor Interference

As noted in Section 5.3, some sensors interfere between robots:

| Sensor Type | Cross-Talk Risk | Mitigation |
|------------|----------------|------------|
| IR proximity (digital) | Low | Narrow beam; range too short for robot-to-robot |
| Ultrasonic (HC-SR04) | **High** | Avoid in swarms |
| VL53L0X (laser ToF) | Very low | Class 1 laser, narrow beam |
| Camera | None | Passive sensor |
| IMU | None | Inertial, no emission |

IR proximity modules can false-trigger from neighboring robots' IR LEDs if robots are
very close (<5cm) and facing each other. In practice, this is rare and can be mitigated
by pulsing the IR LED and rejecting constant-on ambient IR.

### 5.12.3 Distributed Environmental Mapping

A compelling swarm capability: multiple robots collaboratively build a map of their
environment by sharing sensor observations.

**Simplified distributed mapping:**
1. Each robot maintains a local obstacle list: [(bearing, distance, timestamp), ...]
2. Via ESP-NOW, robots broadcast recent obstacle detections with their estimated position
3. Receiving robots transform the obstacle into their own reference frame and add it to
   their local map
4. Over time, the swarm collectively explores and maps the environment

This isn't full SLAM (no loop closure, no precise localization), but it's "good enough"
for a classroom demonstration: the swarm collectively discovers and avoids obstacles that
no single robot could detect alone.

## 5.13 Summary

The sensor suite for our $30 swarm robot is deliberately minimal:

**Recommended configuration ($1.22 total):**
- 2× IR obstacle avoidance modules ($0.60) — side obstacle detection
- 1× MPU6050 IMU ($0.60) — heading estimation for formation control
- 1× Battery voltage divider ($0.02) — charge level monitoring

The camera (included with MCU module) provides: line following, color blob tracking,
neighbor detection, forward obstacle awareness.

Total GPIO consumption: 5 pins (out of 15-20 available on ESP32-S3).

The sensor suite is designed for swarm compatibility: no ultrasonic cross-talk, minimal
IR interference, shared sensor data via ESP-NOW. Every sensor reading is both a local
input and a potential broadcast message for the collective.
