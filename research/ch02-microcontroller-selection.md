# Chapter 2: Microcontroller Selection

## 2.1 Requirements Analysis

Before comparing chips, we need to articulate exactly what our swarm robot's brain must do.
The microcontroller must simultaneously:

1. **Capture and process camera images** — At minimum QVGA (320×240) at 10+ FPS for
   line following or obstacle detection. Ideally VGA (640×480) for object/face detection.
   This requires a parallel camera interface (DVP) or SPI camera support, plus sufficient
   RAM to buffer at least one full frame.

2. **Drive two DC motors with PWM** — Two independent PWM channels minimum, four preferred
   (two per motor for bidirectional H-bridge control). PWM frequency of 1-25 kHz to avoid
   audible whine.

3. **Read sensor inputs** — ADC for IR distance sensors, digital GPIO for line followers
   and bumper switches, I2C for IMU (if used). At least 6-8 available GPIO after camera
   interface allocation.

4. **Communicate wirelessly** — WiFi and BLE are non-negotiable for swarm operation.
   ESP-NOW (which rides on the WiFi hardware) is our primary swarm protocol. The MCU must
   support simultaneous WiFi station mode + ESP-NOW, or simultaneous ESP-NOW + BLE.

5. **Run autonomy software** — PID controllers, state machines, reactive behaviors, swarm
   algorithms. Requires sufficient CPU headroom after vision and communication tasks.
   A dual-core processor is strongly preferred to isolate real-time motor control from
   vision processing.

6. **Cost ≤ $7 for complete module** — The MCU module (including dev board, USB interface,
   antenna, voltage regulator) must be ≤ $7 to leave budget for motors, sensors, and power.

Let's evaluate the candidates.

## 2.2 Candidate Microcontrollers

### 2.2.1 ESP32 (Original, 2016)

**Chip:** ESP32-D0WDQ6 (dual-core Xtensa LX6, 240 MHz)
**RAM:** 520 KB SRAM + optional 4-8 MB PSRAM
**Flash:** 4-16 MB (external SPI)
**WiFi:** 802.11 b/g/n (2.4 GHz)
**Bluetooth:** Classic + BLE 4.2
**Camera interface:** 8-bit DVP via I2S peripheral (bit-banged, shared with audio)
**PWM:** 16 channels (LED PWM controller), 8 channels (MCPWM — Motor Control PWM)
**ADC:** Two 12-bit SAR ADCs, 18 channels
**GPIO:** 34 GPIO pins (many shared with camera/flash/PSRAM)
**Price (module):** ESP32-WROOM-32 dev board: $2.50-4.00 (AliExpress)
**Price (with camera):** ESP32-CAM (AI-Thinker): $3.00-5.00 (AliExpress)

**Strengths:**
- The ESP32-CAM module is the cheapest camera-computer combination in existence.
  At $3 on AliExpress, it includes ESP32 + OV2640 camera + MicroSD slot + onboard
  flash LED. Nothing else comes close on price.
- Mature ecosystem. Thousands of tutorials, libraries, and projects.
- MCPWM peripheral is specifically designed for motor control (H-bridges, encoders).
- ESP-NOW support is battle-tested.
- Dual-core enables clean task separation: Core 0 for WiFi/communication, Core 1 for
  motor control and sensor reading.

**Weaknesses:**
- The ESP32-CAM module has very few exposed GPIO. After the camera interface, SD card,
  and flash LED consume their pins, only GPIO 2, 4, 12, 13, 14, 15 remain — and some
  of these have boot-mode restrictions. This is the single biggest limitation.
- No native USB (requires external USB-UART chip like CH340).
- Camera interface is via I2S peripheral hack, not a true DVP. This limits throughput
  and ties up DMA channels.
- The original ESP32's AI capabilities are minimal — no vector instructions for neural
  network inference.
- 520 KB SRAM is tight for vision. A single QVGA RGB565 frame is 153,600 bytes. With
  PSRAM (4MB), this is fine, but PSRAM access is slower (~40 MHz SPI vs internal SRAM).

**Verdict:** The ESP32-CAM is the default choice for budget builds. Its weaknesses (limited
GPIO, no native USB) are manageable. The GPIO limitation is real but solvable with an
I2C GPIO expander ($0.30) or by careful pin allocation.

### 2.2.2 ESP32-S3 (2022)

**Chip:** ESP32-S3 (dual-core Xtensa LX7, 240 MHz)
**RAM:** 512 KB SRAM + optional 2-8 MB PSRAM (octal SPI, faster than ESP32's quad SPI)
**Flash:** 4-16 MB
**WiFi:** 802.11 b/g/n (2.4 GHz)
**Bluetooth:** BLE 5.0 (no Classic Bluetooth)
**Camera interface:** LCD_CAM peripheral — true DVP controller, 8/16-bit, with DMA
**PWM:** 8 LEDC channels + 2 MCPWM groups (each with 3 pairs of PWM outputs)
**ADC:** Two 12-bit SAR ADCs, 20 channels
**GPIO:** 45 GPIO pins
**AI acceleration:** Vector instructions for int8/int16 MAC operations
**USB:** Native USB 1.1 (OTG) — no external UART chip needed
**Price (module):** ESP32-S3-WROOM-1 dev board: $3.50-5.00 (AliExpress)
**Price (with camera):** ESP32-S3-CAM modules: $5.00-8.00 (AliExpress)

**Strengths:**
- The LCD_CAM peripheral is a proper camera interface. Higher throughput, more reliable
  DMA transfers, and doesn't steal the I2S peripheral.
- 45 GPIO pins — a massive improvement over ESP32-CAM's pin starvation. Even with a
  camera attached, 15-20 GPIO remain available for motors, sensors, and communication.
- Native USB simplifies programming (no CH340 driver issues) and enables USB-based
  debug/logging.
- Vector instructions accelerate neural network inference by 2-5× over ESP32. This
  makes on-device person detection, gesture recognition, and simple image classification
  feasible.
- Octal SPI PSRAM is ~2× faster than ESP32's quad SPI PSRAM, improving vision frame rates.
- BLE 5.0 with extended advertising enables BLE mesh networking as an alternative to
  WiFi-based mesh.
- ESP-NOW works identically to ESP32.

**Weaknesses:**
- No Classic Bluetooth (only BLE). This means no Bluetooth Serial, no Bluetooth game
  controllers via classic SPP. The Bluepad32 library works via BLE on S3, but some older
  controllers require classic BT.
- ESP32-S3-CAM modules are $2-3 more expensive than ESP32-CAM. On a $30 budget, this is
  significant.
- Slightly less mature ecosystem — fewer tutorials specifically for S3-CAM, though most
  ESP32 code runs on S3 with minimal changes.

**Verdict:** The ESP32-S3 is objectively the better chip for our application. The question
is whether the $2-3 premium is justified. For a swarm robot that needs GPIO for sensors AND
motors AND camera, the answer is **yes**. The ESP32-CAM's GPIO starvation would require a
$0.30-1.00 I2C expander anyway, narrowing the cost gap. The S3's AI acceleration also future-
proofs the platform for more sophisticated vision tasks.

### 2.2.3 ESP32-C3 (2021)

**Chip:** ESP32-C3 (single-core RISC-V, 160 MHz)
**RAM:** 400 KB SRAM
**WiFi:** 802.11 b/g/n
**Bluetooth:** BLE 5.0
**Camera interface:** None
**Price:** $1.50-2.50 (dev board)

**Verdict:** Immediately disqualified. No camera interface, single core, insufficient RAM
for vision. Excellent for IoT sensors but not for a vision robot. Could serve as a
secondary communication co-processor in a two-MCU design, but that adds complexity.

### 2.2.4 RP2040 (Raspberry Pi, 2021)

**Chip:** RP2040 (dual-core ARM Cortex-M0+, 133 MHz)
**RAM:** 264 KB SRAM
**Flash:** External (typically 2-16 MB)
**WiFi/Bluetooth:** None (requires external module, e.g., RP2040+ESP32 combo)
**Camera interface:** PIO (Programmable I/O) can bit-bang a camera interface
**PWM:** 16 channels (8 slices × 2)
**Price:** Raspberry Pi Pico: $4; RP2040-Zero clone: $1.50-2.00 (AliExpress)

**Strengths:**
- Extremely cheap ($1.50 for a clone).
- PIO is uniquely powerful — can implement almost any digital protocol.
- Excellent PWM hardware.
- Mature C/C++ and MicroPython SDK.
- Deterministic timing (no WiFi stack stealing cycles).

**Weaknesses:**
- **No wireless.** This is fatal for a swarm robot. Adding an ESP32-C3 as a WiFi
  co-processor costs $1.50-2.50 and adds wiring complexity, power draw, and communication
  latency. The two-chip solution (RP2040 + ESP32-C3) costs $3-4.50 total — comparable to
  an ESP32-S3 but with more complexity.
- 264 KB RAM is very tight for vision. A QVGA grayscale frame is 76,800 bytes — nearly
  30% of total RAM. No PSRAM option.
- PIO camera interface works but is not well-documented for continuous streaming. Most
  RP2040 camera projects capture single frames.

**Verdict:** The RP2040 is a superb motor controller and sensor processor. It's a poor
choice as the sole MCU for a wireless vision robot. In a two-MCU architecture (RP2040 for
real-time control, ESP32 for WiFi/camera), it shines — but the two-MCU approach exceeds
our complexity and possibly cost budget.

### 2.2.5 STM32 Family

**Representative chips:**
- STM32F103C8T6 "Blue Pill" (Cortex-M3, 72 MHz): $1.50-2.00
- STM32F411CEU6 "Black Pill" (Cortex-M4F, 100 MHz): $2.50-3.50
- STM32H743 (Cortex-M7, 480 MHz): $8-12

**Strengths:**
- The STM32 family offers unmatched peripheral richness: DMA, timers, ADC, DAC, DCMI
  (Digital Camera Interface), hardware FPU (F4 and above).
- STM32H7 series can actually do meaningful image processing — 480 MHz Cortex-M7 with
  1 MB SRAM and DCMI is a legitimate vision platform.
- Real-time performance is more deterministic than ESP32 (no WiFi stack interrupts).

**Weaknesses:**
- **No WiFi/BLE.** Like the RP2040, STM32 requires an external wireless module. For a
  swarm robot, this is a dealbreaker unless you accept the two-MCU approach.
- DCMI (camera interface) is only on higher-end STM32 (F4, F7, H7). The cheap Blue Pill
  has no camera interface.
- STM32 ecosystem is powerful but steeper learning curve than ESP32/Arduino.
- Development boards are cheap, but adding WiFi module + camera + development board
  exceeds the ESP32-S3-CAM's all-in-one price.

**Verdict:** Excellent chips, wrong application. The STM32 excels in industrial motor
control and high-performance embedded systems, but for a $30 wireless vision swarm robot,
the lack of integrated WiFi is disqualifying.

### 2.2.6 Arduino Nano / ATmega328P

**Chip:** ATmega328P (8-bit AVR, 16 MHz)
**RAM:** 2 KB SRAM
**Flash:** 32 KB
**WiFi/Bluetooth:** None
**Camera interface:** None (8-bit, 16 MHz — mathematically impossible to stream video)
**Price:** Arduino Nano clone: $1.50-2.50

**Verdict:** Immediately disqualified for vision and wireless. The ATmega328P belongs to a
different era. It's still useful for dedicated motor control or sensor reading in a multi-MCU
system, but it cannot serve as the primary controller for a wireless vision robot. 2 KB of
RAM cannot hold even one line of a VGA image.

## 2.3 Decision Matrix

| Criterion                | ESP32-CAM | ESP32-S3-CAM | RP2040  | STM32F411 | ATmega328P |
|--------------------------|-----------|--------------|---------|-----------|------------|
| Camera interface         | ★★★☆     | ★★★★★       | ★★☆☆    | ★★★★ (F4+)| ☆☆☆☆      |
| WiFi/BLE integrated      | ★★★★★   | ★★★★★       | ☆☆☆☆    | ☆☆☆☆     | ☆☆☆☆      |
| ESP-NOW support          | ★★★★★   | ★★★★★       | ☆☆☆☆    | ☆☆☆☆     | ☆☆☆☆      |
| GPIO availability        | ★★☆☆     | ★★★★★       | ★★★★★  | ★★★★★    | ★★★☆      |
| Motor PWM hardware       | ★★★★     | ★★★★★       | ★★★★★  | ★★★★★    | ★★★☆      |
| RAM for vision           | ★★★☆     | ★★★★        | ★★☆☆    | ★★★☆     | ☆☆☆☆      |
| AI/ML acceleration       | ★☆☆☆     | ★★★☆        | ☆☆☆☆    | ★★☆☆     | ☆☆☆☆      |
| Dual-core                | ★★★★★   | ★★★★★       | ★★★★★  | ☆☆☆☆     | ☆☆☆☆      |
| Module cost              | ★★★★★   | ★★★★        | ★★★★★  | ★★★★     | ★★★★★    |
| Ecosystem/tutorials      | ★★★★★   | ★★★★        | ★★★★   | ★★★★     | ★★★★★    |
| **Total (swarm robot)**  | **38**    | **42**       | 27      | 27        | 16         |

## 2.4 The Winner: ESP32-S3 (with ESP32-CAM as Budget Alternative)

**Primary recommendation: ESP32-S3 with OV2640 camera module ($5-8)**

The ESP32-S3 wins on the combination of features that matter most for a swarm vision robot:
integrated WiFi/BLE, native camera interface, sufficient GPIO, dual-core, ESP-NOW support,
and AI acceleration. The $2-3 premium over the ESP32-CAM buys dramatically more GPIO (which
we desperately need for motors + sensors), a better camera interface, and future headroom
for on-device ML.

**Budget alternative: ESP32-CAM ($3-5)**

If the $30 budget is extremely tight, the ESP32-CAM remains viable. The GPIO limitation
requires either: (a) an I2C GPIO expander (PCF8574: $0.30), (b) careful pin multiplexing,
or (c) accepting fewer sensor inputs. For a bare-minimum "two motors + camera + ESP-NOW"
robot, the ESP32-CAM's GPIO is sufficient (barely).

### 2.4.1 Specific Module Recommendations

**Best value ESP32-S3-CAM module:**
- ESP32-S3-CAM with OV2640 (various manufacturers)
- N16R8 variant preferred (16MB flash, 8MB PSRAM)
- Type-C USB preferred over Micro-USB
- AliExpress price: $5.00-7.00 (search "ESP32-S3-CAM OV2640 Type-C")
- eBay price: $7.00-10.00

**Best value ESP32-CAM module:**
- AI-Thinker ESP32-CAM with OV2640
- AliExpress price: $2.80-4.50
- Note: Requires external USB-UART adapter for programming ($0.50-1.00 for CH340 module)
  unless you buy the version with USB daughterboard ($4.50-6.00)

**Important sourcing note:** ESP32-CAM modules below $2 on AliExpress may use counterfeit
ESP32 chips or low-quality OV2640 sensors. Camera image quality varies significantly between
manufacturers. Buy from sellers with >95% positive feedback and >1000 orders. The
$0.50-1.00 premium for a reputable seller is worth it.

## 2.5 ESP32-S3 Deep Dive: The Peripherals That Matter

### 2.5.1 LCD_CAM Peripheral (Camera Interface)

The ESP32-S3's LCD_CAM peripheral is a dedicated controller for camera and LCD interfaces.
For our robot, the camera side matters:

- Supports 8-bit and 16-bit DVP (Digital Video Port) cameras
- Hardware DMA — frames transfer to memory without CPU intervention
- Supports OV2640 (2MP), OV5640 (5MP), OV7670 (0.3MP), and many others
- Maximum throughput: 8-bit DVP at up to 40 MHz pixel clock
- Double-buffering support: one frame being processed while the next is captured

Pin allocation for OV2640 (8-bit DVP):
```
D0-D7:    8 data pins
XCLK:     Master clock output (typically 20 MHz)
PCLK:     Pixel clock input
VSYNC:    Vertical sync
HREF:     Horizontal reference
SDA/SCL:  I2C for camera configuration (SCCB protocol)
PWDN:     Power down (optional)
RESET:    Reset (optional)
```

Total: 14 pins dedicated to camera. On ESP32-S3 with 45 GPIO, this leaves 31 pins — more
than enough for motors, sensors, and communication peripherals.

On ESP32-CAM with ~16 usable GPIO, the camera consumes nearly all of them.

### 2.5.2 MCPWM (Motor Control PWM)

The ESP32-S3 has two MCPWM groups, each with:
- 3 pairs of PWM outputs (6 outputs per group, 12 total)
- Dead-time generation (for H-bridge shoot-through prevention)
- Hardware fault detection (for overcurrent protection)
- Capture module (for encoder input)
- Up to 160 MHz timer resolution

For our two-motor differential drive, we need 4 PWM outputs (2 per motor: IN1, IN2 for
the DRV8833). One MCPWM group handles this with room to spare. The second group is free
for servo control, buzzer, or LED dimming.

Configuration example (ESP-IDF):
```c
// Motor A: GPIO 4 (IN1), GPIO 5 (IN2)
// Motor B: GPIO 6 (IN1), GPIO 7 (IN2)
mcpwm_timer_config_t timer_config = {
    .group_id = 0,
    .clk_src = MCPWM_TIMER_CLK_SRC_DEFAULT,
    .resolution_hz = 1000000,  // 1 MHz resolution
    .count_mode = MCPWM_TIMER_COUNT_MODE_UP,
    .period_ticks = 1000,      // 1 kHz PWM frequency
};
```

### 2.5.3 ADC (Analog-to-Digital Converter)

The ESP32-S3 has two 12-bit SAR ADCs with 20 channels total:
- ADC1: 10 channels (GPIO 1-10)
- ADC2: 10 channels (GPIO 11-20)

**Important caveat:** ADC2 cannot be used while WiFi is active. Since our swarm robot
runs WiFi/ESP-NOW continuously, **only ADC1 channels are available.** This gives us 10
analog inputs — sufficient for IR distance sensors and battery voltage monitoring, but
plan pin assignments accordingly.

### 2.5.4 I2C, SPI, UART

- **I2C:** Two controllers, any GPIO assignable. Used for: IMU (MPU6050), GPIO expander
  (if needed), OLED display (optional debug).
- **SPI:** Four controllers (two usable by user, two reserved for flash/PSRAM). Used for:
  SD card (if needed). The camera uses its own LCD_CAM peripheral, not SPI.
- **UART:** Three controllers. UART0 typically used for USB-serial debug. UART1/2 available
  for GPS module or inter-robot wired communication (if desired).

### 2.5.5 ESP-NOW and WiFi Coexistence

A critical architectural question for swarm robots: **can the ESP32-S3 run ESP-NOW and
WiFi simultaneously?**

**Yes, with caveats.** ESP-NOW operates on the WiFi hardware but doesn't require a WiFi
connection. The ESP32 can:

1. Run ESP-NOW alone (no WiFi station/AP) — simplest, lowest power
2. Run ESP-NOW + WiFi station mode — ESP-NOW uses the current WiFi channel
3. Run ESP-NOW + WiFi SoftAP mode — ESP-NOW uses the AP channel
4. Run ESP-NOW + WiFi station + SoftAP — all on the same channel

**The channel constraint:** ESP-NOW transmits on the WiFi channel. If the ESP32 is connected
to a WiFi router on channel 6, ESP-NOW also uses channel 6. All swarm members must be on
the same channel, which happens naturally if they're all connected to the same AP — or if
they all use a pre-configured channel without AP connection.

For swarm operation, the recommended configuration:
- **Normal operation:** ESP-NOW only, on a fixed channel (e.g., channel 1). No WiFi overhead.
  All robots on the same channel.
- **Debug/update mode:** WiFi station mode activated on demand. ESP-NOW continues on the
  WiFi channel. Robots connect to a laptop's hotspot for firmware OTA updates or
  telemetry streaming.

## 2.6 Memory Architecture for Vision

Vision processing is the most memory-intensive task on our robot. Let's do the math:

**Frame buffer sizes:**
| Resolution | Color Format | Bytes/Frame | Frames in 512KB | Frames in 8MB PSRAM |
|-----------|-------------|-------------|-----------------|---------------------|
| QQVGA (160×120) | RGB565 | 38,400 | 13 | 218 |
| QVGA (320×240) | RGB565 | 153,600 | 3 | 54 |
| VGA (640×480) | RGB565 | 614,400 | 0 | 13 |
| QVGA (320×240) | Grayscale | 76,800 | 6 | 109 |
| QVGA (320×240) | JPEG | ~10,000-30,000 | 17-51 | many |

**Memory allocation strategy:**
1. **Camera DMA buffers:** 2× frame buffers in PSRAM for double-buffering (307,200 bytes
   for QVGA RGB565).
2. **Vision processing buffer:** 1× frame in PSRAM for the current processing frame
   (153,600 bytes).
3. **JPEG encode buffer:** For WiFi streaming, JPEG output buffer in PSRAM (~30,000 bytes).
4. **ESP-NOW buffers:** In internal SRAM (250 bytes per message, small ring buffer).
5. **Motor control variables:** In internal SRAM (trivial, <1 KB).
6. **FreeRTOS stacks:** In internal SRAM (~4-8 KB per task, 3-5 tasks = 20-40 KB).
7. **WiFi/BLE stack:** In internal SRAM (~50-80 KB).

**Total internal SRAM usage:** ~100-150 KB of 512 KB.
**Total PSRAM usage:** ~500 KB - 1 MB of 8 MB.

Comfortable margins on both. The ESP32-S3 with 8MB PSRAM has no memory constraints for
our application.

## 2.7 Power Consumption Considerations

MCU choice affects battery life. Estimated power consumption at 3.3V:

| Mode                          | ESP32-CAM  | ESP32-S3-CAM |
|-------------------------------|-----------|-------------|
| Deep sleep                    | 10 µA     | 7 µA        |
| Light sleep                   | 0.8 mA   | 0.24 mA     |
| Active, no WiFi/camera       | 30-50 mA  | 30-50 mA    |
| Active + WiFi TX              | 180-240 mA| 180-310 mA  |
| Active + camera streaming     | 150-200 mA| 130-180 mA  |
| Active + camera + WiFi TX     | 260-380 mA| 280-400 mA  |

The ESP32-S3 draws slightly more peak current due to higher PSRAM bandwidth, but the
difference is within measurement noise for our application. Both chips will be dominated
by motor power consumption (200-500 mA per motor under load), making MCU power differences
largely irrelevant.

## 2.8 Development Environment Compatibility

| Framework    | ESP32-CAM | ESP32-S3-CAM | Notes |
|-------------|-----------|-------------|-------|
| Arduino IDE  | ★★★★★   | ★★★★★      | Full support via ESP32 board package |
| PlatformIO   | ★★★★★   | ★★★★★      | Recommended for serious development |
| ESP-IDF      | ★★★★★   | ★★★★★      | Official framework, maximum control |
| MicroPython  | ★★★★    | ★★★★       | Camera support via micropython-camera-driver |
| CircuitPython| ★★☆☆    | ★★★☆       | Limited camera support |

All major frameworks support both chips. ESP-IDF provides the best ESP-NOW performance
and camera control. Arduino framework is the most accessible. MicroPython is viable but
slower for vision processing.

## 2.9 Two-MCU Architecture: When It Makes Sense

Some designs use two microcontrollers: one for wireless/vision, one for real-time motor
control. For example:

- **ESP32-CAM + Arduino Nano:** ESP32 handles camera and WiFi; Nano handles motors and
  sensors via serial (UART) commands. Common in Instructables projects.
- **ESP32-S3 + RP2040:** ESP32 handles camera, WiFi, and high-level decisions; RP2040
  handles precise motor control, encoder reading, and PID loops.

**When this makes sense:**
- When the primary MCU has insufficient GPIO (ESP32-CAM)
- When real-time motor control requires deterministic timing the WiFi stack disrupts
- When you already have both chips lying around

**When it doesn't (our case):**
- The ESP32-S3 has 45 GPIO — enough for camera + motors + sensors
- The ESP32-S3's dual cores already provide real-time isolation
- A second MCU adds $1.50-3.00, UART wiring, power consumption, and code complexity
- For a swarm of N robots, complexity per unit multiplied by N becomes burdensome

**Our decision: single ESP32-S3.** The dual-core architecture with FreeRTOS task pinning
(Core 0: WiFi + ESP-NOW + vision capture; Core 1: motor control + sensor reading + autonomy
logic) provides sufficient real-time isolation without a second MCU.

## 2.10 Recommended Pin Assignment (ESP32-S3-CAM)

This is a reference pin map for the complete robot. Actual pin numbers depend on the
specific ESP32-S3-CAM board variant.

```
Camera (OV2640) — 14 pins:
  D0-D7:   GPIO 11, 9, 8, 10, 12, 18, 17, 16
  XCLK:    GPIO 15
  PCLK:    GPIO 13
  VSYNC:   GPIO 6
  HREF:    GPIO 7
  SDA:     GPIO 4
  SCL:     GPIO 5

Motor Driver (DRV8833) — 4 pins:
  Motor A IN1:  GPIO 38 (MCPWM0A)
  Motor A IN2:  GPIO 39 (MCPWM0B)
  Motor B IN1:  GPIO 40 (MCPWM1A)
  Motor B IN2:  GPIO 41 (MCPWM1B)
  STBY/EN:      GPIO 42 (digital out)

Sensors — 6 pins:
  IR Left:      GPIO 1 (ADC1_CH0)
  IR Right:     GPIO 2 (ADC1_CH1)
  Line Left:    GPIO 3 (digital)
  Line Center:  GPIO 14 (digital)
  Line Right:   GPIO 21 (digital)
  Battery V:    GPIO 4 (ADC1_CH3) — via voltage divider

I2C (IMU/Expander) — 2 pins:
  SDA:    GPIO 47
  SCL:    GPIO 48

Status LED:     GPIO 46
Buzzer:         GPIO 45

Free:           GPIO 35, 36, 37, 43, 44
```

Total: 29 pins used, 5+ free. This is only possible on ESP32-S3; the ESP32-CAM would
require cutting at least the line following array or IMU.

## 2.11 Sourcing Guide

**Where to buy ESP32-S3-CAM modules (cheapest to most expensive):**

1. **AliExpress** ($5.00-7.00) — Search "ESP32-S3-CAM OV2640 N16R8 Type-C". Ships in
   15-30 days. Buy from stores with >1000 orders. Allow 4-6 weeks for delivery when
   planning a class or workshop.

2. **Temu** ($5.50-8.00) — Similar products, sometimes faster shipping to US/EU.

3. **eBay** ($7.00-10.00) — Often ships from US/EU warehouses, faster delivery.

4. **Amazon** ($9.00-14.00) — Premium for fast shipping. Good for prototyping, expensive
   for swarm builds.

5. **LCSC/JLCPCB** — For bare ESP32-S3-WROOM-1 modules ($2.50-3.50) if you're designing
   a custom PCB. Not recommended for first build.

**For a swarm of 10 robots:** Buy all modules from AliExpress in one order. Many sellers
offer quantity discounts (10% off for 5+, 15% off for 10+). Total MCU cost for 10 units:
~$45-60.

## 2.12 Summary

The ESP32-S3 with OV2640 camera is the clear winner for our $30 swarm robot. It uniquely
combines:

- Dual-core 240 MHz processor (isolated real-time control)
- Native camera interface with DMA (efficient vision capture)
- WiFi + BLE (swarm communication via ESP-NOW and mesh)
- 45 GPIO (enough for camera + motors + sensors without expanders)
- 8 MB PSRAM (comfortable vision buffer space)
- AI vector instructions (future-proof for on-device ML)
- $5-7 complete with camera (leaves $23-25 for everything else)

The ESP32-CAM remains a viable budget fallback at $3-5, with the tradeoff of severe GPIO
constraints and no AI acceleration. For a minimal "two motors + camera + ESP-NOW" robot,
it works. For a fully-sensored swarm unit, the ESP32-S3 is worth the premium.

Next chapter: we'll explore what those motor driver pins actually connect to.
