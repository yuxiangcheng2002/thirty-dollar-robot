# Chapter 9: Reference Designs & Open Source Projects

## 9.1 Purpose of This Survey

Before building our own, we study what others have built. This chapter examines real
projects — both commercial kits and open-source builds — evaluating their design decisions,
cost structures, and suitability for swarm deployment. Each project teaches something:
a clever mounting technique, an efficient power design, or a cautionary tale about what
doesn't work.

## 9.2 ESP32-CAM Robot Projects

### 9.2.1 Random Nerd Tutorials ESP32-CAM Robot Car

**URL:** https://randomnerdtutorials.com/esp32-cam-car-robot-web-server/
**Published:** 2021, updated through 2024

**Architecture:**
- ESP32-CAM (AI-Thinker) as brain + camera
- L298N motor driver (the old, lossy one)
- 2× TT motors + 65mm wheels
- 2× 18650 cells in series (7.4V, stepped down for ESP32)
- Generic 2WD acrylic chassis kit
- WiFi web server with MJPEG streaming + joystick control

**BOM Cost (estimated from AliExpress pricing):**
| Component | Cost |
|-----------|------|
| ESP32-CAM | $3.50 |
| L298N module | $1.50 |
| 2WD chassis kit (motors, wheels, caster) | $4.00 |
| 2× 18650 cells | $3.00 |
| Battery holder | $0.30 |
| Wires, breadboard | $1.00 |
| **Total** | **~$13.30** |

**What it does well:**
- Simple, well-documented build. One of the most replicated ESP32 robot projects.
- MJPEG streaming web server code is clean and portable.
- Web-based joystick control works from any browser (phone or laptop).

**What it doesn't do:**
- No autonomy. Purely teleoperated.
- No ESP-NOW, no mesh, no swarm capability.
- L298N wastes 1.5-3V of the battery voltage (addressed in our design with DRV8833).
- Two 18650 cells are overkill for power but necessary because L298N needs the voltage.
- No onboard sensors (no obstacle avoidance, no line following).

**Lessons for our design:**
- The web server + MJPEG code is directly reusable for our debug streaming.
- Replace L298N with DRV8833 (saves voltage, size, and allows single-cell operation).
- Add autonomy behaviors on top of the teleoperation framework.

### 9.2.2 DroneBot Workshop ESP32-CAM Robot Car

**URL:** https://dronebotworkshop.com/esp32cam-robot-car/
**Published:** 2023

**Architecture:**
- ESP32-CAM
- TB6612FNG motor driver (better than L298N)
- 2× TT motors
- Single 18650 cell + boost converter to 5V
- 3D-printed chassis

**Improvements over Random Nerd Tutorials:**
- TB6612 is a proper MOSFET H-bridge (low voltage drop)
- Single 18650 with boost converter is more power-efficient
- 3D-printed chassis is more compact and professional

**BOM Cost (estimated):**
| Component | Cost |
|-----------|------|
| ESP32-CAM | $3.50 |
| TB6612FNG module | $0.80 |
| 2WD chassis + TT motors + wheels | $3.50 |
| 18650 cell | $2.00 |
| MT3608 boost converter | $0.40 |
| TP4056 charger | $0.25 |
| Battery holder, wires, etc. | $0.80 |
| **Total** | **~$11.25** |

**Lessons for our design:**
- TB6612 works but DRV8833 is cheaper and requires fewer GPIO pins.
- Boost converter approach validated — though we can avoid it by running motors at
  battery voltage (3.0-4.2V) and using a low-dropout LDO for the ESP32.

### 9.2.3 Instructables Cheap ESP32-CAM Robot

**URL:** https://www.instructables.com/ESP32-CAM-Building-Your-Own-Robot-Car-With-Live-Vi/
**Published:** 2020

**Notable for:** Explicitly designed for minimum cost. The author emphasizes accessible,
cheap components. Uses L293D (IC only, not module) for even lower cost than L298N module.

**BOM Cost (estimated):** ~€15-20 ($16-22)

**Lessons:** L293D IC at $0.20-0.40 is cheaper than any breakout module, but requires
more wiring. For a swarm build with PCB-as-chassis, using the bare DRV8833 IC ($0.15-0.30)
on the PCB is the equivalent approach — even cheaper.

## 9.3 The $25 Dirt Cheap Robot (Hackaday)

**URL:** https://hackaday.io/project/204292-dirt-cheap-robot
**Creator:** Paul McCabe
**Published:** October 2025

**Architecture:**
- ESP32 dev board (not ESP32-CAM — no camera)
- DRV8833 motor driver
- 2× TT motors + wheels
- Cardboard chassis + hot glue
- Bluetooth gamepad control (Bluepad32 library)
- Powered by USB power bank

**BOM:**
| Component | Cost |
|-----------|------|
| ESP32 dev board | $3.00 |
| DRV8833 | $0.50 |
| 2× TT motors + wheels | $2.00 |
| USB power bank (small) | $3.00 |
| Cardboard, hot glue, wires | $0.50 |
| Bluetooth gamepad (owned) | $0.00 |
| **Total** | **~$9.00** (excluding gamepad) |

**What makes this remarkable:**
- Proves that a functional wheeled robot costs under $10 in electronics.
- Cardboard chassis demonstrates that structure can be nearly free.
- Bluetooth control via Bluepad32 is smooth and responsive.

**What it lacks:**
- No camera, no vision.
- No autonomy (purely teleoperated).
- No swarm communication.
- USB power bank is heavy and large for the robot size.
- Cardboard isn't durable or reproducible.

**Lessons for our design:**
- DRV8833 validated as the motor driver of choice (Paul chose it too).
- Our design adds ~$20 worth of capability (camera, sensors, autonomy, swarm comm) to
  Paul's $10 foundation. The question is whether $20 buys enough to be worth it — and
  the answer for a swarm robot is emphatically yes.

## 9.4 Commercial Kits: Capability vs. Cost Analysis

### 9.4.1 Elegoo Smart Robot Car v4.0 (~$80)

**What you get for $80:**
- Arduino Uno R3
- Motor driver shield (L298P)
- 4× TT motors + mecanum or standard wheels
- Ultrasonic sensor (HC-SR04) + servo mount
- IR remote + receiver
- Line following module (3-channel)
- Bluetooth module (HC-06)
- Battery holder (2× 18650, cells not included)
- Acrylic chassis + all hardware
- Detailed manual + example code

**Swarm potential:** None. No WiFi. Single Arduino Uno can't handle vision. Bluetooth
HC-06 is point-to-point only. Would need fundamental redesign for multi-robot operation.

**Cost breakdown insight:** The Elegoo kit is ~$25-30 in components (if sourced from
AliExpress) with $50 markup for packaging, documentation, quality assurance, Amazon
logistics, and profit margin. This validates that a $30 BOM for a more capable robot
is achievable.

### 9.4.2 SunFounder PiCar-X (~$95)

**What you get for $95:**
- Raspberry Pi compatibility (Pi not included — add $35-75)
- Motor driver HAT
- 2× TT motors + wheels
- Camera (USB, for Pi)
- Ultrasonic sensor
- Grayscale sensor module
- Servo for pan/tilt
- Aluminum chassis
- Python-based programming (Ezblock IDE)

**Swarm potential:** With a Raspberry Pi, WiFi-based swarm communication is possible.
ROS2 could provide swarm infrastructure. But at $95 + $35 for Pi = $130/unit, a swarm
of 10 costs $1,300. Our design achieves comparable (or better) swarm capability at
$300 for 10 units.

### 9.4.3 Makeblock mBot2 (~$130)

**What you get:**
- CyberPi (ESP32-based, with TFT screen, gyroscope, microphone)
- mBuild modules (ultrasonic, color sensor, etc.)
- 2× DC motors + wheels
- Magnetic snap-together construction
- mBlock visual programming + Python
- WiFi + Bluetooth

**Swarm potential:** CyberPi supports WiFi and Bluetooth. Makeblock's software has some
multi-robot features. But at $130/unit, swarm economics are poor.

**Lesson:** The mBot2's CyberPi is essentially an ESP32 dev board with premium packaging.
Our $5 ESP32-S3-CAM provides similar (arguably superior) computation + vision for 4% of
the mBot2's price.

## 9.5 Research Swarm Platforms

### 9.5.1 Kilobot (Harvard, 2012)

**URL:** https://www.kilobotics.com/
**Paper:** Rubenstein, Ahler, Nagpal. "Kilobot: A Low Cost Scalable Robot System for
Collective Behaviors in Large Groups." ICRA 2012.

**Architecture:**
- ATmega328P microcontroller (8-bit, 8 MHz)
- 2× vibration motors (stick-slip locomotion on flat surfaces)
- IR transceiver (communication + distance sensing to neighbors)
- RGB LED (visual output)
- CR2032 coin cell battery
- Custom circular PCB (33mm diameter) as chassis

**Cost:** ~$14/unit in quantity (100+)
**Swarm record:** 1,024 robots forming shapes (Harvard, 2014)

**Design philosophy:**
- Minimize per-unit cost to maximize swarm size.
- Sacrifice individual capability for collective capability.
- Infrastructure-based programming: all robots programmed simultaneously via overhead IR.
- No wheels — vibration motors create slow, imprecise movement (~1 cm/s).

**What Kilobot teaches us:**
1. **The PCB IS the chassis.** Kilobot proved that a custom PCB with components on top
   and legs/motors on the bottom is the most space-efficient and reproducible chassis
   for swarm robots.
2. **Communication is more important than locomotion.** Kilobot's IR communication enables
   the swarm algorithms that produce the impressive demos. The motors are terrible by
   robot standards but sufficient for the collective.
3. **$14/unit enables research that $100/unit cannot.** The cost difference between 100
   Kilobots ($1,400) and 100 e-pucks ($90,000) means Kilobot research actually happens
   while e-puck-scale research remains theoretical.

**Our design vs. Kilobot:**
| Feature | Kilobot | Our Robot |
|---------|---------|-----------|
| Cost | $14 | $30 |
| Camera | No | Yes |
| WiFi | No | Yes |
| BLE | No | Yes |
| Locomotion | Vibration (~1 cm/s) | Differential drive (~30 cm/s) |
| Sensing | IR only | Camera + IR + IMU |
| Communication | IR (local, ~10cm) | ESP-NOW (100m+), Mesh |
| CPU | ATmega328 (8 MHz) | ESP32-S3 (240 MHz × 2 cores) |
| RAM | 2 KB | 512 KB + 8 MB PSRAM |

We're building a "Kilobot 2.0" — 2× the cost, 100× the capability.

### 9.5.2 e-puck2 (EPFL, 2018)

**URL:** https://www.e-puck.org/
**Architecture:**
- STM32F407 main processor (168 MHz Cortex-M4F)
- ESP32 for WiFi + camera
- CMOS camera (640×480)
- 8× IR proximity sensors
- 3× microphones
- Speaker
- 3-axis accelerometer
- 2× stepper motors with 1000-step encoders
- 1300 mAh LiPo battery
- 70mm diameter circular body
- Custom multi-layer PCB

**Cost:** ~€850 ($900+) per unit

**Lesson:** The e-puck2 is the "ideal" research platform — rich sensors, precise motors,
WiFi, camera. Our design achieves ~70% of its capability at ~3% of its cost. The missing
30% is precision (stepper motors vs cheap DC motors), sensor richness (8 IR vs 2, 3 mics
vs 0), and build quality. For educational and introductory swarm research, 70% capability
at 3% cost is the right tradeoff.

### 9.5.3 Thymio (Mobsya/EPFL, 2011)

**URL:** https://www.thymio.org/
**Cost:** ~$130-180
**Key feature:** Designed for education. Visual programming (VPL), Scratch, Python.
Plug-and-play — no assembly required.

**Swarm capability:** Thymio has no built-in WiFi. The Wireless Thymio ($200+) adds a
proprietary wireless dongle. Swarm experiments require the Wireless version + a PC as
base station. Not practical for large swarms.

**Lesson:** Thymio proves there's strong demand for affordable robot platforms in education.
Our design targets the same market but adds vision, WiFi, and swarm capability at lower cost.

### 9.5.4 Robotarium (Georgia Tech)

**URL:** https://www.robotarium.gatech.edu/
**Not a robot — a facility.** The Robotarium is a remotely accessible swarm robotics
testbed. Users submit algorithms via a web API; the Robotarium executes them on real
robots (GRITSBot X platforms).

**GRITSBot X:**
- ESP32 MCU
- IMU + encoders
- Custom PCB (circular, 31mm diameter)
- Differential drive (coreless motors with gearboxes)
- Overhead camera tracking (OptiTrack) for localization
- Wireless charging

**Cost:** Not publicly disclosed, estimated $30-50/unit for electronics

**Lesson:** The Robotarium validates that ESP32-based swarm robots are suitable for
research. Their overhead camera tracking is infrastructure we can replicate cheaply with
a USB webcam + ArUco markers.

### 9.5.5 SwarmDrive (Crowd Supply, 2024)

**URL:** https://www.crowdsupply.com/nickstick/swarmdrive
**Architecture:**
- ESP32 (dual-core, 240 MHz)
- DRV8316 brushless motor driver (6 PWM outputs)
- WiFi + BLE + ESP-NOW
- Open-source hardware and firmware
- Designed for brushless motors (drone-oriented)

**Cost:** ~$35/unit (bare board)

**Swarm relevance:** SwarmDrive specifically uses ESP-NOW for peer-to-peer swarm
communication. Their firmware demonstrates:
- ESP-NOW peer discovery
- Broadcast state sharing
- Coordinated motor control across multiple boards

**Lesson:** Validates our ESP-NOW-based swarm architecture. Their peer discovery code is
a useful reference. However, SwarmDrive targets brushless motors (drones), not brushed
DC motors (ground robots). Different motor driver, but same communication architecture.

## 9.6 GitHub Open-Source Projects Worth Studying

### 9.6.1 ESP32-Camera-Robot-FPV

**URL:** https://github.com/search?q=esp32+camera+robot+car (various repos)
**Common pattern:** ESP32-CAM + L298N/TB6612 + TT motors + WiFi FPV streaming.
Dozens of implementations, mostly teleoperation without autonomy.

### 9.6.2 micropython-camera-driver

**URL:** https://github.com/lemariva/micropython-camera-driver
**Relevance:** Enables camera use in MicroPython on ESP32/ESP32-S3. Supports OV2640 and
OV5640. For rapid prototyping of vision algorithms (at the cost of speed).

### 9.6.3 esp-who (Espressif)

**URL:** https://github.com/espressif/esp-who
**Relevance:** Official face detection and recognition framework. Includes:
- Human face detection (MTMN)
- Face recognition (enrollment + identification)
- Cat face detection
- Color detection
Optimized for ESP32-S3 with vector instructions. Requires ESP-IDF.

### 9.6.4 PainlessMesh

**URL:** https://gitlab.com/painlessMesh/painlessMesh
**Relevance:** The most popular mesh networking library for ESP32. Self-configuring,
JSON-based messaging, automatic topology management. Used in many IoT projects and
increasingly in swarm robots.

### 9.6.5 Bluepad32

**URL:** https://github.com/ricardoquesada/bluepad32
**Relevance:** Bluetooth gamepad library for ESP32. Supports Xbox, PlayStation, Nintendo
controllers + many generic gamepads. Used in Paul McCabe's $25 robot. Useful for manual
override of swarm robots during development (grab a gamepad, take direct control of one
robot for testing).

## 9.7 Design Pattern Extraction

From studying these projects, recurring patterns emerge:

### 9.7.1 Patterns to Follow

1. **ESP32 + MOSFET H-bridge is the winning combination.** DRV8833 or TB6612, never L298N.
2. **Single Li-ion cell for power.** Avoids the complexity of multi-cell balancing and
   the voltage waste of linear regulators dropping from high voltages.
3. **Web server for control/debug.** ESP32's async web server is mature and reliable.
   Use it for teleoperation during development.
4. **Camera JPEG output for streaming.** OV2640's hardware JPEG saves CPU and bandwidth.
   Use RGB565 internally for processing, JPEG for WiFi transmission.
5. **FreeRTOS tasks for concurrency.** Even "Arduino" projects that need motor+camera+WiFi
   eventually implement FreeRTOS tasks.

### 9.7.2 Patterns to Avoid

1. **L298N motor driver.** Wastes 1.5-3V voltage drop. Requires 7V+ supply. Physically
   huge. There is no scenario where L298N is the right choice for a sub-$50 robot.
2. **Breadboard wiring.** Unreliable connections cause intermittent failures. Use soldered
   connections or screw terminals for anything that moves.
3. **Software serial for motor commands** (e.g., ESP32 sends serial commands to Arduino
   for motor control). Adds latency, complexity, and a second MCU. Use direct GPIO PWM.
4. **AMS1117-3.3 with single Li-ion.** Discussed in Chapter 6. The dropout voltage is
   too high. Use AP2112K or HT7833 instead.
5. **Overloading loop() with sequential operations.** Camera capture → process → send WiFi
   → read sensors → update motors in one big loop(). This creates unacceptable latency.
   Use FreeRTOS tasks.

## 9.8 Comparison Matrix

| Project | Cost | Camera | WiFi | Autonomy | Swarm | Motors | Open Source |
|---------|------|--------|------|----------|-------|--------|-------------|
| Random Nerd ESP32-CAM Car | $13 | ✅ | ✅ | ❌ | ❌ | TT | ✅ |
| DroneBot ESP32-CAM Car | $11 | ✅ | ✅ | ❌ | ❌ | TT | ✅ |
| Dirt Cheap Robot ($25) | $9 | ❌ | ✅ | ❌ | ❌ | TT | ✅ |
| Elegoo Smart Car v4 | $80 | ❌ | ❌ | Basic | ❌ | TT | Partial |
| SunFounder PiCar-X | $130+ | ✅ | ✅ | Basic | Possible | TT | ✅ |
| Kilobot | $14 | ❌ | ❌ | ✅ | ✅ (IR) | Vibration | ✅ |
| e-puck2 | $900 | ✅ | ✅ | ✅ | ✅ | Stepper | ✅ |
| Thymio | $150 | ❌ | Optional | ✅ | Limited | DC | Partial |
| **Our $30 Robot** | **$30** | **✅** | **✅** | **✅** | **✅ (ESP-NOW+Mesh)** | **N20 DC** | **✅** |

Our robot is the only design that checks all six capability boxes (camera, WiFi, autonomy,
swarm, proper motors, open source) below $100.

## 9.9 What We Borrow, What We Invent

**Borrowed from existing projects:**
- Web server + MJPEG streaming code (from ESP32-CAM projects)
- DRV8833 wiring pattern (from Dirt Cheap Robot and many others)
- FreeRTOS task architecture (from ESP-IDF examples)
- Camera initialization code (from esp32-camera library)
- ESP-NOW broadcast pattern (from SwarmDrive)
- Formation algorithms (from academic swarm literature)

**Novel to our design:**
- Integration of vision + ESP-NOW + differential drive in a $30 package
- Swarm-first software architecture (communication as primary design concern)
- Scaling analysis from 2 to 200 robots with topology transitions
- Camera-based neighbor identification for infrastructure-free relative positioning
- Cost-optimized BOM at swarm quantities (50-200 units) with PCB-as-chassis

## 9.10 Summary

The landscape of cheap robot projects is rich but fragmented. Most ESP32-CAM robots are
teleoperated webcams on wheels — no autonomy, no swarm capability. Research swarm
platforms (Kilobot, e-puck) are either too limited (Kilobot) or too expensive (e-puck)
for accessible swarm research.

Our $30 robot sits in an unoccupied niche: cheap enough for large swarms, capable enough
for meaningful autonomy, and connected enough for multi-robot coordination. By combining
the best patterns from existing projects (DRV8833, ESP32-CAM, FreeRTOS task architecture,
ESP-NOW) with swarm-specific design (formation control, leader election, mesh scaling),
we create something genuinely new — not just another teleoperated car with a camera.
