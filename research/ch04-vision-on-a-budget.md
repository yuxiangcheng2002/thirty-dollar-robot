# Chapter 4: Vision on a Budget

## 4.1 Why Vision Matters for Swarm Robots

Vision is the most information-rich sensor available at this price point. A single camera
frame at QVGA resolution (320×240) contains 76,800 pixels — each a measurement of the
environment. Compare this to:

- Ultrasonic sensor: 1 distance measurement per reading
- IR proximity sensor: 1 analog value per reading
- Line following array: 3-5 binary values per reading
- IMU: 6-9 axis values per reading

No other sensor below $5 provides this data density. For a swarm robot, vision enables
capabilities that are impossible or expensive with other sensors:

1. **Neighbor detection and identification.** Robots can visually identify other swarm
   members by color markers, LED patterns, or ArUco tags. This provides relative bearing
   and approximate distance — enough for formation control.

2. **Line following without dedicated sensors.** The camera can detect lines of any color,
   width, or curvature. A 3-sensor IR array costs $1-2 and only works with specific line
   widths on contrasting backgrounds. The camera works with any visual feature.

3. **Object tracking.** Color blob detection at 10-15 FPS is trivial on ESP32-S3. A swarm
   can collaboratively track a moving object, with each robot reporting sightings.

4. **Environmental awareness.** Floor color, wall detection, obstacle shape — all visible
   to a downward or forward-facing camera.

5. **WiFi streaming for debug.** Stream camera frames over WiFi to a laptop for algorithm
   debugging. Invaluable during development.

## 4.2 Camera Sensor Comparison

### 4.2.1 OV2640 (OmniVision, 2MP)

The default camera for ESP32-based projects.

**Specifications:**
- Resolution: Up to 1600×1200 (UXGA), commonly used at 640×480 (VGA) or 320×240 (QVGA)
- Frame rate: 15 FPS at UXGA, 30 FPS at VGA, 60 FPS at QVGA (theoretical)
- Output formats: JPEG, RGB565, YUV422, grayscale
- Interface: 8-bit DVP (parallel) or SCCB (I2C-like) for configuration
- Lens: Fixed focus, ~70° FOV (varies by module)
- Sensitivity: Good in daylight, poor in low light (small sensor, no IR filter removal)
- **Price: $1.00-2.00** (bare module). Included with ESP32-CAM ($3-5 total).

**Strengths:**
- Hardware JPEG compression — the sensor outputs compressed JPEG, reducing memory bandwidth.
  A QVGA JPEG frame is ~8-20KB vs 153KB for raw RGB565.
- Extremely well-supported in ESP32 ecosystem. The `esp_camera` library handles
  initialization, capture, and format conversion.
- Available in multiple form factors: bare module (for custom boards), FPC cable (for
  ESP32-S3 dev boards), integrated with ESP32-CAM.

**Weaknesses:**
- Fixed focus. Objects closer than ~30cm are blurry on most modules. For a downward-facing
  camera (floor distance ~5-10cm), this is a problem. Some modules have adjustable focus
  (gently rotate the lens barrel) but most are fixed.
- Image quality is mediocre. Small sensor, cheap optics, no ISP. Fine for robotics, poor
  for photography.
- Color accuracy varies wildly between manufacturers. White balance and exposure are
  configurable via SCCB registers but defaults are often poor.

### 4.2.2 OV7670 (OmniVision, 0.3MP)

An older, cheaper sensor.

**Specifications:**
- Resolution: 640×480 (VGA) maximum
- Frame rate: 30 FPS at VGA
- Output formats: RGB565, YUV422, grayscale (NO hardware JPEG)
- Interface: 8-bit DVP
- **Price: $0.50-1.00** (bare module)

**Strengths:**
- Cheapest camera sensor available.
- Lower resolution means less memory and processing needed per frame.

**Weaknesses:**
- **No hardware JPEG.** Every frame must be transferred as raw pixels. A VGA RGB565 frame
  is 614 KB — impossible to stream over WiFi in real-time without software JPEG encoding
  (which is CPU-intensive on ESP32).
- Requires more precise timing than OV2640. Many ESP32 projects report difficulty with
  OV7670 stability.
- Less community support for ESP32. The `esp_camera` library supports it but with fewer
  tested configurations.
- 0.3MP is adequate for line following but marginal for object recognition.

**Verdict:** Not recommended. The $0.50-1.00 savings vs OV2640 is offset by the loss of
hardware JPEG (critical for WiFi streaming) and worse ESP32 compatibility. Use OV2640.

### 4.2.3 OV5640 (OmniVision, 5MP)

A higher-end option.

**Specifications:**
- Resolution: Up to 2592×1944 (5MP)
- Frame rate: 15 FPS at 5MP, 30 FPS at 1080p, 60 FPS at 720p
- Output formats: JPEG, RGB565, YUV422
- Autofocus: Available on some modules (voice coil motor)
- **Price: $3.00-5.00** (module with FPC cable)

**Strengths:**
- Autofocus solves the fixed-focus problem of OV2640. Objects from 10cm to infinity are
  sharp.
- Higher resolution enables reading small text, QR codes at distance, or fine detail
  detection.
- Better image quality overall.

**Weaknesses:**
- $2-4 more expensive than OV2640. On a $30 budget, this is 7-13% of total.
- Higher power consumption.
- 5MP frames are too large for ESP32 to process. You'll use it at VGA or QVGA anyway,
  negating the resolution advantage.
- ESP32-S3 `esp_camera` supports OV5640 but with less testing than OV2640.

**Verdict:** Worthwhile if autofocus is required (e.g., reading QR codes for swarm
identification). Otherwise, the OV2640 at QVGA is sufficient for all our autonomy tasks.

### 4.2.4 Camera Comparison

| Sensor  | Resolution | JPEG HW | Autofocus | Price  | ESP32 Support |
|---------|-----------|---------|-----------|--------|---------------|
| OV7670  | 0.3 MP    | No      | No        | $0.70  | Fair          |
| OV2640  | 2 MP      | Yes     | No*       | $1.50  | Excellent     |
| OV5640  | 5 MP      | Yes     | Optional  | $4.00  | Good          |

*Some OV2640 modules allow manual focus adjustment by rotating the lens barrel.

**Winner: OV2640.** Best balance of cost, features, and ESP32 compatibility.

## 4.3 Camera Mounting and Orientation

The camera's mounting angle dramatically affects what the robot can "see" and therefore
what autonomous behaviors are possible.

### 4.3.1 Forward-Facing (Horizontal)

**Best for:** Obstacle detection, face detection, neighbor identification, object tracking.

**FOV coverage:** At 70° FOV, the camera sees objects from ~15cm to several meters ahead
(depending on resolution and object size). Blind spot directly below and behind.

**Swarm advantage:** Forward-facing cameras can detect other robots' visual markers (colored
dots, LED patterns, ArUco tags mounted on top/front of each robot). This enables:
- Relative bearing to neighbors (horizontal position in frame)
- Approximate distance to neighbors (apparent size of marker)
- Identity of neighbors (unique marker per robot)

### 4.3.2 Downward-Facing (45-90° Below Horizontal)

**Best for:** Line following, floor pattern detection, ground texture classification.

**Mounting angle:**
- 90° (straight down): Sees a small patch of floor directly below. Best resolution for
  line following but no forward vision.
- 45° (angled down): Compromise — sees floor ~5-15cm ahead. Good for line following with
  some forward awareness.
- 30° (slightly angled): Mostly forward with some floor visibility. Poor for precise line
  following.

**Line following with camera:** Mount at 45-60° below horizontal. The camera sees the line
a few centimeters ahead of the robot. Image processing extracts the line position (left,
center, right) and feeds a PID controller for steering.

### 4.3.3 Adjustable Mount (Recommended)

A small 3D-printed or bent-wire mount that allows the camera angle to be adjusted. This
lets the same hardware serve different autonomy modes:

- Angle down for line following
- Angle forward for obstacle avoidance or neighbor tracking
- Angle up for ceiling-mounted marker tracking (arena localization)

**Implementation:** A micro servo ($0.80-1.50, SG90) can provide active camera tilt. This
enables switching between forward and downward views in software. However, at ~$1, this
is a luxury on a $30 budget. A manually-adjustable friction mount (3D printed hinge or
wire clip) costs nothing.

## 4.4 Vision Processing on ESP32-S3

### 4.4.1 The esp_camera Library

Espressif's official camera library (`esp_camera`, part of esp32-camera component) handles:

- Camera initialization and configuration (resolution, format, frame rate, exposure, etc.)
- DMA-based frame capture (hardware double-buffering)
- Format conversion (JPEG ↔ RGB565 ↔ YUV422 ↔ grayscale)
- Frame buffer management (configurable buffer count)

**Basic usage (Arduino):**
```cpp
#include "esp_camera.h"

camera_config_t config;
config.ledc_channel = LEDC_CHANNEL_0;
config.ledc_timer = LEDC_TIMER_0;
config.pin_d0 = Y2_GPIO_NUM;  // ... etc for all camera pins
config.pin_xclk = XCLK_GPIO_NUM;
config.xclk_freq_hz = 20000000;  // 20 MHz XCLK
config.pixel_format = PIXFORMAT_RGB565;  // or PIXFORMAT_JPEG
config.frame_size = FRAMESIZE_QVGA;      // 320x240
config.fb_count = 2;                      // double buffer
config.grab_mode = CAMERA_GRAB_LATEST;    // drop old frames

esp_err_t err = esp_camera_init(&config);

// Capture a frame
camera_fb_t *fb = esp_camera_fb_get();
// fb->buf contains the image data
// fb->len is the buffer length
// fb->width, fb->height, fb->format are metadata
// Process the frame...
esp_camera_fb_return(fb);  // Return buffer to DMA pool
```

### 4.4.2 Color Blob Detection

The simplest and most useful vision algorithm for our robot: find regions of a specific
color in the frame. Applications: follow a colored object, detect colored markers on
neighbor robots, find a colored target.

**Algorithm (HSV thresholding):**
```cpp
// Convert RGB565 to HSV and threshold
void findColorBlob(camera_fb_t *fb, 
                   uint8_t h_min, uint8_t h_max,
                   uint8_t s_min, uint8_t v_min,
                   int *cx, int *cy, int *area) {
    uint16_t *pixels = (uint16_t *)fb->buf;
    long sum_x = 0, sum_y = 0, count = 0;
    
    for (int y = 0; y < fb->height; y++) {
        for (int x = 0; x < fb->width; x++) {
            uint16_t rgb565 = pixels[y * fb->width + x];
            
            // Extract RGB from RGB565
            uint8_t r = (rgb565 >> 8) & 0xF8;
            uint8_t g = (rgb565 >> 3) & 0xFC;
            uint8_t b = (rgb565 << 3) & 0xF8;
            
            // Simple HSV conversion (approximate)
            uint8_t max_c = max(r, max(g, b));
            uint8_t min_c = min(r, min(g, b));
            uint8_t delta = max_c - min_c;
            
            if (delta < s_min || max_c < v_min) continue;
            
            uint8_t h;
            if (delta == 0) h = 0;
            else if (max_c == r) h = 43 * (g - b) / delta;
            else if (max_c == g) h = 85 + 43 * (b - r) / delta;
            else h = 171 + 43 * (r - g) / delta;
            
            if (h >= h_min && h <= h_max) {
                sum_x += x;
                sum_y += y;
                count++;
            }
        }
    }
    
    *area = count;
    if (count > 0) {
        *cx = sum_x / count;  // Centroid X
        *cy = sum_y / count;  // Centroid Y
    }
}
```

**Performance on ESP32-S3:**
- QVGA (320×240) RGB565: ~15-25ms per frame (40-65 FPS processing)
- VGA (640×480) RGB565: ~60-100ms per frame (10-15 FPS processing)
- With camera capture overhead: effective 10-15 FPS at QVGA

This is fast enough for line following (5 FPS is sufficient) and color tracking (10 FPS
is smooth).

### 4.4.3 Line Following with Camera

Camera-based line following is more flexible than IR sensor arrays:

- Works with any line color on any background (configurable in software)
- Can see curves and intersections before reaching them (look-ahead)
- Can read line markings (dashed, colored, branching)
- Single camera replaces 3-5 IR sensors

**Algorithm:**

1. Capture frame at QVGA (320×240), RGB565 format
2. Crop to bottom 1/3 of frame (the road immediately ahead)
3. Convert to grayscale
4. Apply threshold: pixels below threshold = line (dark line on light background)
   or above threshold (light line on dark background)
5. Find centroid of thresholded pixels
6. Compute error: `error = centroid_x - (frame_width / 2)`
7. Feed error to PID controller → differential motor speeds

```cpp
float lineFollowPID(camera_fb_t *fb) {
    int region_top = fb->height * 2 / 3;  // Bottom third
    uint16_t *pixels = (uint16_t *)fb->buf;
    long sum_x = 0, count = 0;
    
    for (int y = region_top; y < fb->height; y++) {
        for (int x = 0; x < fb->width; x++) {
            uint16_t rgb565 = pixels[y * fb->width + x];
            // Quick grayscale: use green channel (most significant bits)
            uint8_t gray = (rgb565 >> 3) & 0xFC;
            if (gray < LINE_THRESHOLD) {  // Dark line
                sum_x += x;
                count++;
            }
        }
    }
    
    if (count < MIN_LINE_PIXELS) return 0;  // Line lost
    
    float centroid = (float)sum_x / count;
    float error = centroid - (fb->width / 2.0);
    return error / (fb->width / 2.0);  // Normalized: -1.0 to 1.0
}
```

### 4.4.4 Face Detection with ESP-WHO

Espressif's **ESP-WHO** framework provides pre-trained face detection and recognition
models optimized for ESP32-S3:

- **Face detection:** MTMN (Multi-task Cascaded Convolutional Networks) — detects face
  bounding boxes. ~200ms per frame on ESP32-S3 at QVGA.
- **Face recognition:** Trains and recognizes individual faces. Stores up to 7 face
  embeddings in flash.

**Practical use for swarm robot:** Face-following robot. The camera detects a face and the
robot steers to keep it centered. Multiple robots can collaboratively track a person
moving through a room — as one robot loses sight, it alerts others via ESP-NOW.

**Limitations:** Face detection at 200ms/frame (5 FPS) is usable but laggy. Only works
with frontal faces. Sensitive to lighting. ESP-WHO requires ESP-IDF (not Arduino), adding
development complexity. For a swarm demo, face detection is impressive but not essential.

### 4.4.5 QR Code / ArUco Marker Detection

**ArUco markers** are black-and-white square patterns with unique IDs, commonly used in
robotics for localization. Each swarm robot could carry a small ArUco marker for
identification by other robots' cameras.

**Problem:** ArUco detection requires OpenCV, which doesn't run on ESP32. Options:

1. **Stream to a central server.** Robots stream JPEG frames via WiFi to a laptop running
   OpenCV. The laptop detects ArUco markers and broadcasts positions back via WiFi.
   Works well for lab setups but adds infrastructure.

2. **Simplified pattern detection on-device.** Instead of full ArUco, use simple colored
   patterns (red circle, blue square, green triangle) that are detectable with basic
   color thresholding. Each robot gets a unique color combination.

3. **Use LED patterns.** Each robot has an addressable LED (WS2812B, $0.05) that blinks
   a unique pattern. Cameras detect the blinking LED and decode the ID. Very robust
   in controlled lighting.

**Recommendation:** For initial swarm deployment, use unique color markers (colored tape
or stickers, $0.01 each) and camera-based color blob detection. This is the simplest
approach that provides both bearing and approximate distance (from blob size).

## 4.5 WiFi Video Streaming

One of the most useful development features: stream the camera feed to a browser.

### 4.5.1 MJPEG Streaming

MJPEG (Motion JPEG) is the simplest video streaming format: a sequence of JPEG images
sent over HTTP. Every browser supports it natively.

```cpp
#include "esp_http_server.h"

static esp_err_t stream_handler(httpd_req_t *req) {
    camera_fb_t *fb = NULL;
    char part_buf[64];
    
    httpd_resp_set_type(req, "multipart/x-mixed-replace;boundary=frame");
    
    while (true) {
        fb = esp_camera_fb_get();
        if (!fb) continue;
        
        size_t hlen = snprintf(part_buf, 64,
            "\r\n--frame\r\nContent-Type: image/jpeg\r\n"
            "Content-Length: %u\r\n\r\n", fb->len);
        
        httpd_resp_send_chunk(req, part_buf, hlen);
        httpd_resp_send_chunk(req, (const char *)fb->buf, fb->len);
        
        esp_camera_fb_return(fb);
    }
    return ESP_OK;
}
```

**Performance:**
- QVGA JPEG at quality 10: ~8-15 KB/frame → 10-15 FPS over WiFi
- VGA JPEG at quality 10: ~20-40 KB/frame → 5-8 FPS over WiFi
- SVGA and above: <5 FPS, significant latency

**Swarm consideration:** Video streaming consumes significant WiFi bandwidth (~100-300
KB/s per robot). In a swarm of 10 robots all streaming simultaneously, this overwhelms a
typical WiFi access point. Solutions:
- Stream from only one robot at a time (selected by user or round-robin)
- Reduce frame rate to 1-2 FPS for monitoring, full rate only for active debug
- Use ESP-NOW for swarm communication and WiFi only for video streaming (different
  protocols, same radio — but ESP-NOW packets are tiny)

### 4.5.2 WebSocket Streaming

For lower latency (important for teleoperation), WebSocket streaming sends individual
JPEG frames over a WebSocket connection:

```javascript
// Browser-side
const ws = new WebSocket('ws://192.168.4.1:81/stream');
ws.onmessage = (event) => {
    const img = document.getElementById('stream');
    img.src = URL.createObjectURL(new Blob([event.data]));
};
```

WebSocket adds ~50-100ms less latency than MJPEG over HTTP because it avoids HTTP
chunked encoding overhead. Useful for teleoperation demos.

## 4.6 Vision Algorithms for Swarm Applications

### 4.6.1 Relative Neighbor Localization

Each swarm robot needs to know where its neighbors are. With a forward-facing camera:

**Method: Colored marker detection**

1. Each robot wears a unique colored marker (e.g., robot 1 = red, robot 2 = blue, etc.)
   For larger swarms, use two-color combinations (red-green, red-blue, etc.)

2. Each robot's camera performs color blob detection for all known marker colors.

3. For each detected blob:
   - **Bearing:** `angle = atan2(cx - frame_center_x, focal_length)` — approximately
     `angle ≈ (cx - 160) × FOV / 320` for a 70° FOV camera at QVGA.
   - **Distance (approximate):** `distance ∝ 1 / sqrt(blob_area)`. Calibrated per
     marker size. Accurate to ±15-25% at 20-100cm range.
   - **Identity:** Which color = which robot ID.

4. Broadcast detected neighbor positions via ESP-NOW. Other robots fuse this information
   with their own observations.

This provides a cheap, infrastructure-free relative positioning system. Accuracy is
limited (bearing ±5°, distance ±20%) but sufficient for formation control at the precision
level of a $30 robot.

### 4.6.2 Optical Flow (Advanced)

Optical flow estimates the robot's own motion by tracking feature movement between
consecutive frames. This provides:
- Heading change (rotation) from lateral flow pattern
- Forward speed from expansion flow pattern
- Obstacle proximity from flow divergence

**Feasibility on ESP32-S3:** Simple block-matching optical flow is possible at QQVGA
(160×120) at ~5-10 FPS. Lucas-Kanade is too slow without hardware acceleration. Useful
as a supplementary sensor but not reliable enough as primary navigation.

### 4.6.3 Floor Segmentation

For obstacle avoidance without dedicated distance sensors, the camera can distinguish
"floor" (safe to drive) from "obstacle" (not safe):

1. In the first frame, sample the floor color from the bottom center of the image
2. In subsequent frames, classify each pixel as "floor-colored" or "not floor-colored"
3. The boundary between floor and non-floor is the obstacle boundary
4. Steer to keep the floor region centered and wide

This works surprisingly well on uniform floors (tile, carpet, linoleum) but fails on
patterned or cluttered floors.

## 4.7 Camera Configuration Tips

### 4.7.1 Resolution Selection

For our swarm robot, the optimal resolution depends on the task:

| Task | Recommended Resolution | Format | FPS |
|------|----------------------|--------|-----|
| Line following | QVGA (320×240) | RGB565 | 15+ |
| Color blob tracking | QVGA (320×240) | RGB565 | 10-15 |
| Obstacle avoidance | QQVGA (160×120) | RGB565 | 20+ |
| Face detection | QVGA (320×240) | RGB565 | 3-5 |
| WiFi streaming | VGA (640×480) | JPEG | 8-12 |
| WiFi streaming (low BW) | QVGA (320×240) | JPEG | 10-15 |

**Default for autonomy: QVGA RGB565.** Best balance of information content and processing
speed. For WiFi streaming during debug, switch to JPEG format dynamically.

### 4.7.2 Exposure and White Balance

Auto-exposure and auto-white-balance are enabled by default on OV2640. For robotics:

- **Lock exposure** when operating in consistent lighting. Auto-exposure causes brightness
  fluctuations that confuse color thresholding.
- **Lock white balance** to prevent color shifts. If the red marker looks orange one frame
  and crimson the next, blob detection fails.
- **Increase contrast** for line following. Makes the line stand out more sharply.

```cpp
sensor_t *s = esp_camera_sensor_get();
s->set_whitebal(s, 0);     // Disable auto white balance
s->set_awb_gain(s, 0);     // Disable AWB gain
s->set_exposure_ctrl(s, 0); // Disable auto exposure
s->set_aec_value(s, 300);  // Manual exposure (0-1200)
s->set_contrast(s, 2);     // Increase contrast (-2 to 2)
s->set_brightness(s, 0);   // Neutral brightness (-2 to 2)
```

### 4.7.3 Reducing Motion Blur

At 0.3 m/s robot speed, a 30ms exposure produces ~9mm of motion blur — visible as smearing
on QVGA images. Reduce exposure time:

```cpp
s->set_aec_value(s, 100);  // Short exposure (bright conditions only)
```

This requires well-lit environments. For dimly lit conditions, add the onboard flash LED
(ESP32-CAM has one built in) or accept motion blur.

## 4.8 The All-in-One: ESP32-CAM vs Separate ESP32-S3 + Camera

Two architectural approaches:

### 4.8.1 ESP32-CAM Module (All-in-One)

The AI-Thinker ESP32-CAM integrates ESP32 + OV2640 + MicroSD + flash LED on a single
board (27×40mm). At $3-5, it's the cheapest all-in-one option.

**Layout:**
```
┌───────────────────────────────┐
│  [OV2640]     [LED]           │
│                               │
│  [ESP32-S]     [MicroSD]      │
│                               │
│  [Antenna (PCB trace)]        │
│                               │
│  GND 13 15 14 2 4  ← GPIO    │
│  5V  12  -  - 3V3 - ← Power  │
└───────────────────────────────┘
```

Available GPIO after camera: 2, 4, 12, 13, 14, 15 (6 pins).
GPIO 4 is shared with flash LED. GPIO 12 affects boot mode (must be LOW during boot).
Effectively: **4-5 usable GPIO.**

This is barely enough: 4 pins for DRV8833 + 0-1 pin for sensors. No I2C, no ADC for
battery monitoring, no line following array. The ESP32-CAM robot is a "camera + two motors"
system with no room for additional sensors.

### 4.8.2 ESP32-S3 Dev Board + Separate OV2640 Module

An ESP32-S3 development board ($3.50-5) plus a separate OV2640 module ($1-2) connected
via FPC cable or dupont wires.

**Advantages:**
- 15-20+ GPIO available after camera connection
- More flexible camera positioning (cable allows remote mounting)
- Better antenna placement (not blocked by camera)

**Disadvantages:**
- Two separate components to wire and mount
- $1-2 more expensive than ESP32-CAM
- FPC cable connectors can be fragile

**For the ESP32-S3-CAM modules** (e.g., Freenove ESP32-S3-CAM, generic ESP32-S3-CAM):
these integrate the S3 and OV2640 on one board, similar to ESP32-CAM but with the S3's
superior GPIO. At $5-8, they're the recommended option — all-in-one convenience with
adequate GPIO.

## 4.9 Advanced: Multi-Robot Visual Communication

An underexplored capability: robots communicating visually, not just via radio.

### 4.9.1 LED-Based Visual Signaling

Each robot carries a bright addressable LED (WS2812B/NeoPixel, $0.05 each). By modulating
the LED's color and blink pattern, robots can transmit information visually:

- **Simple:** Solid color = robot state (green = idle, red = obstacle detected, blue = 
  following a target). Nearby robots' cameras detect the color change.
- **Pattern-coded:** Blink sequences encode numeric IDs or commands. A 4-bit code at
  5 Hz encodes one of 16 values in 0.8 seconds. Slow but functional.
- **Continuous:** LED brightness modulated at camera frame rate creates a "visual UART."
  At 15 FPS camera, Nyquist limit is 7.5 symbols/second. Very low bandwidth but
  independent of radio (works even with WiFi/ESP-NOW disabled).

### 4.9.2 Overhead Camera for Arena Localization

For structured swarm experiments (lab, classroom), a single overhead camera (webcam or
Raspberry Pi camera) on a laptop provides global positioning:

1. Each robot has a unique ArUco marker on top
2. Laptop runs OpenCV ArUco detection → positions and headings for all robots
3. Laptop broadcasts positions via WiFi to all robots
4. Robots use this for ground-truth localization during algorithm development

This is infrastructure (not per-robot cost) but dramatically improves swarm experiments.
A cheap USB webcam ($5-10) mounted on a desk lamp arm covers a 1×1m arena.

## 4.10 Bill of Materials: Vision System

| Component | Qty | AliExpress | Notes |
|-----------|-----|-----------|-------|
| OV2640 camera (with ESP32-S3-CAM) | 1 | Included | Part of MCU module |
| WS2812B LED (for visual signaling) | 1 | $0.05 | Optional but recommended |
| Colored markers (tape/stickers) | 1 set | $0.10 | For neighbor identification |

**Vision system additional cost: $0.05-0.15** (camera is included with MCU module)

The camera is essentially free because it comes bundled with the ESP32-CAM or ESP32-S3-CAM
module. The incremental cost of adding vision to our robot is near zero — the most
important insight of this chapter.

## 4.11 Summary

Vision is the highest-value, lowest-incremental-cost sensor on our swarm robot. The OV2640
camera, bundled with the ESP32-S3-CAM module, provides:

- Color blob detection at 10-15 FPS (neighbor tracking, object following)
- Line following without dedicated IR sensors
- WiFi video streaming for development and debugging
- Face detection via ESP-WHO (demonstration capability)
- Visual communication via LED detection

The key realization: **the camera replaces $2-4 worth of dedicated sensors** (line following
array, additional IR proximity sensors) while providing richer information. In a swarm
context, the camera enables visual neighbor identification — a capability that would
otherwise require expensive RF-based ranging systems.

For our $30 budget, the vision system's incremental cost above the MCU module is effectively
$0.15 (one LED and some colored tape). This makes vision the most cost-effective sensing
modality available.
