# Chapter 8: Software Architecture

## 8.1 Framework Selection

### 8.1.1 ESP-IDF (Espressif IoT Development Framework)

Espressif's official C/C++ framework. Built on FreeRTOS.

**Strengths:**
- Maximum performance and control. Direct access to all hardware peripherals.
- Official ESP-NOW, WiFi, BLE, and camera APIs.
- FreeRTOS provides real-time task scheduling, queues, semaphores.
- ESP-WHO (face detection) and ESP-DL (deep learning) require ESP-IDF.
- OTA (Over-The-Air) firmware updates — critical for swarm deployment.

**Weaknesses:**
- Steeper learning curve than Arduino.
- Verbose API (more boilerplate code).
- Build system (CMake + idf.py) has quirks.

**When to use:** Production swarm firmware. When you need maximum control over ESP-NOW
timing, camera DMA, and motor PWM.

### 8.1.2 Arduino Framework (on ESP32)

The Arduino core for ESP32 provides familiar `setup()`/`loop()` structure with access to
most ESP-IDF features through wrapper libraries.

**Strengths:**
- Familiar to millions of hobbyists and students.
- Most ESP32 tutorials use Arduino framework.
- Libraries like `ESP32Servo`, `esp_camera`, and custom ESP-NOW wrappers available.
- PlatformIO integration for proper project management.

**Weaknesses:**
- `loop()` is a single-threaded model. For multi-task robotics, you must manually
  create FreeRTOS tasks — at which point you're using ESP-IDF anyway, just with
  Arduino's initialization.
- Some ESP-IDF features (MCPWM, advanced ESP-NOW callbacks) require direct ESP-IDF
  API calls even within Arduino.
- Slightly higher overhead (Arduino abstraction layer).

**When to use:** Prototyping, education, single-robot testing. Graduate to ESP-IDF for
production swarm firmware.

### 8.1.3 MicroPython

Python running on ESP32.

**Strengths:**
- Interactive REPL for rapid experimentation.
- Easier syntax for beginners.
- Camera support via `micropython-camera-driver` (third-party).

**Weaknesses:**
- **5-50× slower** than C for image processing. A color blob detection that takes 20ms
  in C takes 200-1000ms in MicroPython. This is disqualifying for real-time vision.
- ESP-NOW support exists but is less mature than C.
- Higher memory overhead.
- No ESP-WHO or ESP-DL support.

**When to use:** Quick sensor testing, LED demos. Not for vision-based autonomy.

### 8.1.4 Recommendation

**Use Arduino framework for development, with direct ESP-IDF API calls where needed.**
This provides the fastest development cycle while maintaining access to ESP-NOW, MCPWM,
and camera APIs. Structure the code as FreeRTOS tasks from the start.

For a swarm research platform, eventually migrate core firmware to pure ESP-IDF for
tighter control over timing and memory.

## 8.2 FreeRTOS Task Architecture

The ESP32-S3's dual cores enable a clean separation between time-critical and
computation-heavy tasks:

```
┌──────────────────────────────────────────────────────────┐
│ CORE 0 (Protocol Core)                                    │
│                                                           │
│  Task: WiFi/ESP-NOW Communication    Priority: 5          │
│    - ESP-NOW send/receive callbacks                       │
│    - WiFi station management                              │
│    - MJPEG streaming (when enabled)                       │
│    - OTA firmware updates                                 │
│    - Swarm message parsing and routing                    │
│                                                           │
│  Task: Camera Capture                Priority: 4          │
│    - DMA-based frame capture                              │
│    - Frame buffer management                              │
│    - JPEG encoding (for streaming)                        │
│                                                           │
│  Task: Vision Processing             Priority: 3          │
│    - Color blob detection                                 │
│    - Line detection                                       │
│    - Neighbor identification                              │
│    - Publishes processed results to shared queue          │
│                                                           │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ CORE 1 (Real-Time Core)                                   │
│                                                           │
│  Task: Motor Control                 Priority: 6 (highest)│
│    - PWM output to DRV8833                                │
│    - PID controller (if encoders present)                 │
│    - Safety: emergency stop on collision                  │
│    - Runs at 100 Hz (10ms period)                         │
│                                                           │
│  Task: Sensor Reading                Priority: 5          │
│    - IR proximity sensors (1 kHz poll)                    │
│    - IMU reading (100 Hz)                                 │
│    - Battery voltage (1 Hz)                               │
│    - Bumper switches (interrupt-driven)                   │
│    - Publishes sensor data to shared queue                │
│                                                           │
│  Task: Behavior/Autonomy            Priority: 4          │
│    - State machine for current behavior                   │
│    - Consumes vision results and sensor data              │
│    - Produces motor commands                              │
│    - Handles swarm coordination messages                  │
│    - Runs at 20-50 Hz                                     │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### 8.2.1 Inter-Task Communication

FreeRTOS queues connect the task pipeline:

```cpp
// Shared data structures
typedef struct {
    float line_error;       // -1.0 to 1.0 (line position)
    int blob_count;         // Number of color blobs detected
    struct {
        int16_t cx, cy;     // Centroid
        int16_t area;       // Blob area in pixels
        uint8_t color_id;   // Which color (0=red, 1=blue, etc.)
    } blobs[MAX_BLOBS];
    uint32_t timestamp_ms;
} VisionResult;

typedef struct {
    bool ir_left;           // Left IR obstacle
    bool ir_right;          // Right IR obstacle
    float heading_deg;      // IMU heading (integrated gyro)
    float battery_voltage;
    bool bump_left;
    bool bump_right;
    uint32_t timestamp_ms;
} SensorData;

typedef struct {
    int16_t left_speed;     // -255 to 255
    int16_t right_speed;    // -255 to 255
    bool emergency_stop;
} MotorCommand;

// FreeRTOS queues
QueueHandle_t vision_queue;   // VisionResult, depth 2
QueueHandle_t sensor_queue;   // SensorData, depth 5
QueueHandle_t motor_queue;    // MotorCommand, depth 2
QueueHandle_t swarm_rx_queue; // SwarmMessage, depth 10
QueueHandle_t swarm_tx_queue; // SwarmMessage, depth 10
```

### 8.2.2 Task Creation

```cpp
void setup() {
    // Initialize hardware
    setupCamera();
    setupMotors();
    setupSensors();
    setupESPNow();
    
    // Create queues
    vision_queue = xQueueCreate(2, sizeof(VisionResult));
    sensor_queue = xQueueCreate(5, sizeof(SensorData));
    motor_queue  = xQueueCreate(2, sizeof(MotorCommand));
    swarm_rx_queue = xQueueCreate(10, sizeof(SwarmMessage));
    swarm_tx_queue = xQueueCreate(10, sizeof(SwarmMessage));
    
    // Core 0 tasks
    xTaskCreatePinnedToCore(cameraTask, "camera", 4096, NULL, 4, NULL, 0);
    xTaskCreatePinnedToCore(visionTask, "vision", 8192, NULL, 3, NULL, 0);
    xTaskCreatePinnedToCore(commTask,   "comm",   4096, NULL, 5, NULL, 0);
    
    // Core 1 tasks
    xTaskCreatePinnedToCore(motorTask,   "motor",   2048, NULL, 6, NULL, 1);
    xTaskCreatePinnedToCore(sensorTask,  "sensor",  2048, NULL, 5, NULL, 1);
    xTaskCreatePinnedToCore(behaviorTask,"behavior",4096, NULL, 4, NULL, 1);
}
```

## 8.3 Multi-Robot Communication Protocols

This is the heart of the swarm architecture. Our robot supports three communication layers,
each serving a different purpose:

### 8.3.1 Layer 1: ESP-NOW (Real-Time Swarm Coordination)

ESP-NOW is Espressif's connectionless peer-to-peer protocol. It operates on the WiFi
physical layer but without association, authentication, or IP stack overhead.

**Key characteristics:**
- **Latency:** <1ms (measured: 0.3-0.8ms typical)
- **Payload:** 0-250 bytes per frame
- **Encryption:** Optional (CCMP), adds ~0.5ms
- **Addressing:** MAC address based. Broadcast (FF:FF:FF:FF:FF:FF) or unicast.
- **Peer limit:** 20 encrypted peers, or 6 encrypted + unlimited unencrypted.
  Broadcast requires no peer registration.
- **Reliability:** Best-effort (no ACK for broadcast, optional ACK for unicast)
- **Range:** ~100-200m open air, ~30-50m indoors (same as WiFi)
- **Channel:** Must match between all devices. Default: channel 1.

**Protocol design for our swarm:**

```cpp
// Swarm message format (fits in 250-byte ESP-NOW payload)
typedef struct __attribute__((packed)) {
    uint8_t  msg_type;      // Message type ID
    uint8_t  robot_id;      // Sender's robot ID (0-254)
    uint16_t sequence;      // Sequence number (wraps at 65535)
    uint32_t timestamp_ms;  // Sender's local timestamp
    uint8_t  payload[240];  // Type-specific payload
} SwarmMessage;             // Total: 8 + 240 = 248 bytes

// Message types
enum SwarmMsgType {
    MSG_HEARTBEAT    = 0x01,  // "I'm alive" + battery + position
    MSG_OBSTACLE     = 0x02,  // Obstacle detected at relative position
    MSG_NEIGHBOR     = 0x03,  // Visual detection of another robot
    MSG_FORMATION    = 0x10,  // Formation command (position assignment)
    MSG_VELOCITY     = 0x11,  // Velocity command (for leader-follower)
    MSG_ELECTION     = 0x20,  // Leader election message
    MSG_CONSENSUS    = 0x21,  // Consensus value exchange
    MSG_CUSTOM       = 0xFF,  // User-defined payload
};

// Heartbeat payload (sent every 100-500ms by each robot)
typedef struct __attribute__((packed)) {
    float    est_x, est_y;   // Estimated position (relative frame)
    float    est_heading;    // Estimated heading (degrees)
    float    battery_v;      // Battery voltage
    uint8_t  state;          // Current behavior state
    uint8_t  neighbor_count; // How many neighbors I see
} HeartbeatPayload;          // 22 bytes
```

**ESP-NOW initialization:**
```cpp
#include <esp_now.h>
#include <WiFi.h>

uint8_t broadcastAddr[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};

void onDataRecv(const esp_now_recv_info_t *info, 
                const uint8_t *data, int len) {
    SwarmMessage msg;
    memcpy(&msg, data, min(len, (int)sizeof(msg)));
    xQueueSendFromISR(swarm_rx_queue, &msg, NULL);
}

void onDataSent(const uint8_t *mac, esp_now_send_status_t status) {
    // Optional: track delivery success for unicast
}

void setupESPNow() {
    WiFi.mode(WIFI_STA);
    WiFi.channel(1);  // All swarm members on channel 1
    
    esp_now_init();
    esp_now_register_recv_cb(onDataRecv);
    esp_now_register_send_cb(onDataSent);
    
    // Register broadcast peer
    esp_now_peer_info_t peer = {};
    memcpy(peer.peer_addr, broadcastAddr, 6);
    peer.channel = 1;
    peer.encrypt = false;
    esp_now_add_peer(&peer);
}

void swarmBroadcast(SwarmMessage *msg) {
    esp_now_send(broadcastAddr, (uint8_t*)msg, sizeof(SwarmMessage));
}
```

### 8.3.2 Layer 2: Mesh Networking (PainlessMesh / ESP-WiFi-Mesh)

For swarms exceeding 20 units, ESP-NOW's peer limit becomes a constraint. Mesh networking
provides multi-hop communication where messages relay through intermediate nodes.

**PainlessMesh:**
- Library: https://gitlab.com/painlessMesh/painlessMesh
- Self-configuring mesh: nodes automatically discover and connect to each other.
- Tree topology: one root node, others connect as branches.
- Message routing: any node can send to any other node (multi-hop).
- JSON-based messaging (higher overhead than raw ESP-NOW, but more flexible).
- Built on ESP-IDF WiFi AP+STA mode (each node is simultaneously an AP and a station).

**ESP-WiFi-Mesh (Official Espressif):**
- Part of ESP-IDF: `esp_mesh.h`
- More efficient than PainlessMesh (binary protocol, lower overhead).
- Tree topology with automatic root election.
- Supports up to 1000 nodes (theoretical).
- More complex API than PainlessMesh.

**Trade-offs:**

| Property | ESP-NOW (Broadcast) | PainlessMesh | ESP-WiFi-Mesh |
|----------|-------------------|-------------|--------------|
| Latency | <1ms | 10-50ms | 5-20ms |
| Max nodes | Unlimited (broadcast) | ~50-100 | ~1000 |
| Reliability | Best-effort | Reliable (TCP-based) | Reliable |
| Topology | Flat (all hear all) | Tree | Tree |
| Multi-hop | No | Yes | Yes |
| Setup | Manual channel | Auto-config | Auto-config |
| Bandwidth | 250 bytes/msg | ~1 KB/msg typical | ~1 KB/msg |
| CPU overhead | Minimal | Moderate | Moderate |
| Coexists with WiFi | Yes (same channel) | Replaces WiFi | Replaces WiFi |

**Recommended hybrid approach:**
```
Swarm size 2-20:   ESP-NOW broadcast only
Swarm size 20-50:  ESP-NOW broadcast + coordinator relay
Swarm size 50-200: ESP-WiFi-Mesh for routing + ESP-NOW for time-critical
```

### 8.3.3 Layer 3: WiFi Infrastructure (Debug & Monitoring)

Standard WiFi station mode for connecting to a laptop/router. Used for:
- Video streaming (MJPEG to browser)
- Telemetry dashboard (WebSocket to a React/Vue app)
- OTA firmware updates
- Remote parameter tuning

**Not used for swarm coordination.** WiFi infrastructure adds a single point of failure
(the router) and higher latency than ESP-NOW. It's a development tool, not a runtime
communication channel.

### 8.3.4 BLE (Supplementary)

BLE 5.0 on the ESP32-S3 can serve as a third wireless channel:
- **BLE advertising:** Each robot broadcasts BLE advertisements containing its ID and state.
  Nearby robots' BLE scanners detect these. Provides RSSI-based distance estimation.
  Range: ~10-30m. No connection required.
- **BLE mesh (Bluetooth Mesh):** Multi-hop mesh protocol. Lower bandwidth than WiFi mesh
  but lower power. ESP-IDF includes a Bluetooth Mesh stack.

**Use case:** When ESP-NOW is saturated with position updates, BLE advertising provides
a secondary channel for presence detection and coarse ranging (RSSI → distance, ±30%
accuracy).

## 8.4 Swarm Communication Scaling Analysis

### 8.4.1 Bandwidth Requirements

**Per-robot communication budget:**

| Message Type | Size | Frequency | Bandwidth/Robot |
|-------------|------|-----------|----------------|
| Heartbeat | 30 bytes | 5 Hz | 150 B/s |
| Obstacle report | 20 bytes | 2 Hz (avg) | 40 B/s |
| Neighbor sighting | 25 bytes | 5 Hz | 125 B/s |
| Formation command | 16 bytes | 1 Hz | 16 B/s |
| **Total TX per robot** | | | **~331 B/s** |

**Total air traffic for the swarm (broadcast, all robots hear everything):**

| Swarm Size | Total Broadcast Traffic | Air Time % (at 1 Mbps) | Feasible? |
|-----------|------------------------|----------------------|-----------|
| 10 | 3.3 KB/s | 2.6% | ✅ Easy |
| 20 | 6.6 KB/s | 5.3% | ✅ Comfortable |
| 50 | 16.5 KB/s | 13.2% | ⚠️ Getting busy |
| 100 | 33 KB/s | 26.4% | ⚠️ Needs optimization |
| 200 | 66 KB/s | 52.8% | ❌ Congested, needs hierarchy |

ESP-NOW broadcast at 1 Mbps (802.11b) can sustain ~100 KB/s of aggregate traffic before
packet loss becomes significant. At 50 robots, we're using ~16% of this capacity — fine
with some margin. At 100+, we need to reduce per-robot message rates or implement
hierarchy.

### 8.4.2 Scaling Strategy by Swarm Size

**Tier 1: 2-20 robots (ESP-NOW broadcast)**

The simplest topology. Every robot broadcasts heartbeats and sensor events. Every robot
hears every broadcast. No routing, no hierarchy.

```
    ┌───┐  ┌───┐  ┌───┐
    │ R1│──│ R2│──│ R3│    All-to-all broadcast
    └───┘  └───┘  └───┘    ESP-NOW, single channel
      │  ╲  │  ╱  │
    ┌───┐  ┌───┐  ┌───┐
    │ R4│──│ R5│──│ R6│
    └───┘  └───┘  └───┘
```

**Channel management:** All on channel 1. No router needed.
**Leader election:** Bully algorithm via ESP-NOW. Highest ID wins by default; robots can
volunteer or delegate.
**Failure handling:** If a robot's heartbeat stops for 2 seconds, others mark it as lost.

**Tier 2: 20-50 robots (ESP-NOW + Coordinator Relay)**

ESP-NOW's encrypted peer limit is 20, but broadcast mode is unlimited. The solution:

- All robots broadcast heartbeats (no peer registration needed for broadcast).
- For unicast (targeted commands), use unencrypted peers (unlimited) or route through
  a coordinator.
- Elect 2-3 coordinator nodes. Coordinators maintain unicast peer lists for their
  neighborhood (~15 robots each). Messages to distant robots relay through coordinators.

```
         ┌──────────────┐
         │  Coordinator  │
         │  (elected)    │
         └───────┬───────┘
         ┌───────┼───────┐
    ┌────┴──┐ ┌──┴───┐ ┌─┴─────┐
    │Group A│ │Group B│ │Group C│   ~15 robots per group
    │15 bots│ │15 bots│ │15 bots│   Coordinator relays between groups
    └───────┘ └──────┘ └───────┘
```

**Reduce broadcast rate:** At 50 robots, reduce heartbeat to 2 Hz (from 5 Hz). Use
position prediction (Kalman filter) between updates.

**Tier 3: 50-200 robots (Mesh Networking)**

At this scale, flat broadcast saturates the channel. Transition to mesh:

- Use ESP-WiFi-Mesh with tree topology.
- Root node connects to WiFi infrastructure (laptop) for monitoring.
- Messages route through the tree. Leaf-to-leaf communication traverses the tree.
- ESP-NOW can still be used for time-critical local messages between physical neighbors
  (robots within 2-3m) while mesh handles longer-range routing.

```
                    [Root/Gateway]
                    /      |      \
               [Node]   [Node]   [Node]
              / | \      / \      / | \
            [L] [L][L] [L] [L] [L][L][L]
            
L = Leaf node (robot)
Node = Relay node (also a robot)
Root = Elected gateway to WiFi infrastructure
```

**Channel congestion at 100+:** All mesh nodes share the same WiFi channel. At 100 nodes
with mesh overhead, effective bandwidth per node drops significantly. Mitigations:
- Minimize payload sizes (binary, not JSON)
- Reduce update rates (1-2 Hz heartbeat)
- Use local-only ESP-NOW for neighbor coordination (doesn't traverse mesh)
- Split into sub-swarms on different WiFi channels if physically separated

**Tier 4: 200+ robots (Hierarchical Multi-Channel)**

At 200+, a single WiFi channel cannot support the traffic. Advanced strategies:

- **Multi-channel mesh:** Groups of 50 robots on different channels (1, 6, 11). Gateway
  robots with two WiFi interfaces bridge between channels.
- **BLE mesh for presence:** Low-bandwidth BLE mesh for heartbeats and presence. WiFi
  reserved for high-bandwidth messages.
- **TDMA scheduling:** Time-division multiple access — each robot gets a dedicated
  transmit slot. Requires synchronized clocks (achievable via mesh time sync).

This is research territory, not a solved problem for ESP32 swarms. Academic swarm
platforms (Kilobot, Robotarium) at this scale use centralized infrastructure (overhead
cameras, central computer) rather than peer-to-peer communication.

### 8.4.3 Vision Streaming at Scale

Video streaming competes with swarm communication for WiFi bandwidth:

| Robots Streaming | Frame Size (QVGA JPEG) | FPS | Bandwidth |
|-----------------|----------------------|-----|-----------|
| 1 | 15 KB | 10 | 150 KB/s |
| 5 | 15 KB | 2 | 150 KB/s |
| 10 | 15 KB | 1 | 150 KB/s |
| 20 | 15 KB | 0.5 | 150 KB/s |

**Total streaming bandwidth budget: ~150 KB/s** (to avoid impacting ESP-NOW). This means:
- 1 robot: full 10 FPS stream
- 5 robots: 2 FPS each (slideshow)
- 20 robots: 0.5 FPS (snapshot every 2 seconds)

**Recommendation:** Stream from at most 1-2 robots simultaneously for debugging. Use
ESP-NOW for swarm coordination (tiny packets). Never stream video on the same channel
as active ESP-NOW swarm traffic if latency matters.

**Alternative:** Designate a separate WiFi channel for video streaming. One robot at a time
switches to the "debug channel" to stream video, while the swarm channel remains dedicated
to ESP-NOW.

## 8.5 Swarm Coordination Algorithms

### 8.5.1 Reynolds Flocking (Boids)

The classic swarm algorithm, described by Craig Reynolds in 1987. Three rules:

1. **Separation:** Steer away from neighbors that are too close.
2. **Alignment:** Steer toward the average heading of neighbors.
3. **Cohesion:** Steer toward the average position of neighbors.

```cpp
struct Vec2 { float x, y; };

Vec2 computeFlocking(uint8_t my_id, RobotState *neighbors, int n_neighbors) {
    Vec2 separation = {0, 0};
    Vec2 alignment  = {0, 0};
    Vec2 cohesion   = {0, 0};
    
    for (int i = 0; i < n_neighbors; i++) {
        float dx = neighbors[i].x - my_state.x;
        float dy = neighbors[i].y - my_state.y;
        float dist = sqrt(dx*dx + dy*dy);
        
        // Separation: repel from close neighbors
        if (dist < SEPARATION_DIST && dist > 0) {
            separation.x -= dx / dist;
            separation.y -= dy / dist;
        }
        
        // Alignment: match neighbors' headings
        alignment.x += cos(neighbors[i].heading);
        alignment.y += sin(neighbors[i].heading);
        
        // Cohesion: move toward group center
        cohesion.x += dx;
        cohesion.y += dy;
    }
    
    if (n_neighbors > 0) {
        alignment.x /= n_neighbors;
        alignment.y /= n_neighbors;
        cohesion.x /= n_neighbors;
        cohesion.y /= n_neighbors;
    }
    
    // Weighted sum
    Vec2 result;
    result.x = W_SEP * separation.x + W_ALI * alignment.x + W_COH * cohesion.x;
    result.y = W_SEP * separation.y + W_ALI * alignment.y + W_COH * cohesion.y;
    return result;
}
```

**Data requirements:** Each robot needs positions and headings of neighbors. Provided via
ESP-NOW heartbeats. Works well with 5-50 robots. Computationally trivial.

### 8.5.2 Formation Control

Assign each robot a desired position relative to a leader or formation center.

**Position-based formation:**
```cpp
// Formation definitions (offsets from leader)
const Vec2 triangle_formation[] = {
    {0, 0},            // Leader
    {-0.15, -0.15},    // Left wing
    {0.15, -0.15},     // Right wing
    {0, -0.30},        // Tail
};

void formationControl(uint8_t my_slot, Vec2 leader_pos, float leader_heading) {
    Vec2 offset = triangle_formation[my_slot];
    
    // Rotate offset by leader's heading
    float cos_h = cos(leader_heading);
    float sin_h = sin(leader_heading);
    Vec2 target;
    target.x = leader_pos.x + offset.x * cos_h - offset.y * sin_h;
    target.y = leader_pos.y + offset.x * sin_h + offset.y * cos_h;
    
    // Drive toward target position
    Vec2 error = {target.x - my_state.x, target.y - my_state.y};
    float dist = sqrt(error.x*error.x + error.y*error.y);
    float angle_to_target = atan2(error.y, error.x);
    float heading_error = angle_to_target - my_state.heading;
    
    // P controller for now (PID for production)
    float turn = KP_TURN * heading_error;
    float speed = KP_SPEED * dist;
    
    setMotors(speed - turn, speed + turn);
}
```

**Slot assignment:** Each robot needs a unique slot in the formation. Assigned by the
leader via ESP-NOW unicast, or self-assigned based on robot ID.

### 8.5.3 Leader Election

When the current leader fails (battery dies, gets stuck), the swarm must elect a new one.

**Bully Algorithm (simple, suitable for small swarms):**
1. When a robot doesn't hear the leader's heartbeat for 2 seconds, it initiates election.
2. It broadcasts an ELECTION message with its own ID.
3. Any robot with a higher ID responds with "I'm taking over" and starts its own election.
4. The robot with the highest ID that's still alive becomes leader.
5. New leader broadcasts LEADER_ANNOUNCE.

**Criteria beyond ID:** Battery level, sensor health, position (closest to group center).
Use a composite score:
```cpp
float electionScore(RobotState *me) {
    return me->battery_v * 100.0     // Battery is most important
         + (255 - me->robot_id)      // Lower IDs preferred (arbitrary)
         - me->obstacle_count * 10;  // Penalize stuck robots
}
```

### 8.5.4 Consensus Algorithms

Robots agree on a shared value (e.g., target heading, group speed, rendezvous point)
through iterative averaging:

```cpp
// Simple average consensus
float my_value = initial_estimate;

void onConsensusMsg(uint8_t sender_id, float sender_value) {
    // Update my value toward sender's value
    my_value = my_value + CONSENSUS_GAIN * (sender_value - my_value);
    // CONSENSUS_GAIN = 0.1 to 0.5
    // After many iterations, all robots converge to the same value
}
```

**Convergence:** With N robots broadcasting at 5 Hz and gain = 0.3, consensus converges
within 2-5 seconds for small swarms (10-20 robots). Convergence slows with mesh topology
(messages must propagate through relay nodes).

### 8.5.5 Collective Search (Swarm Foraging)

A swarm behavior where robots collaboratively search for a target:

1. **Disperse:** Robots spread out using repulsive flocking (separation only).
2. **Random walk:** Each robot performs a random walk with obstacle avoidance.
3. **Detection:** When a robot detects the target (color blob via camera), it broadcasts
   TARGET_FOUND with its position.
4. **Recruitment:** Nearby robots steer toward the broadcaster. Distant robots continue
   searching.
5. **Convergence:** Robots converge on the target, forming a cluster around it.

This requires only ESP-NOW broadcast and camera-based color detection — both capabilities
our $30 robot has.

## 8.6 Behavior Architecture

### 8.6.1 Subsumption Architecture

Rodney Brooks' subsumption architecture layers behaviors by priority:

```
Priority    Behavior            Input               Output
───────────────────────────────────────────────────────────
7 (highest) Emergency Stop      Bump sensor          Stop motors
6           Obstacle Avoidance  IR sensors + camera   Turn away
5           Swarm Separation    ESP-NOW neighbors     Repel
4           Formation Keep      ESP-NOW + vision      Drive to slot
3           Line Following      Camera / IR array     Follow line
2           Exploration         Random walk           Wander
1           Idle                None                  Stop
```

Higher-priority behaviors **suppress** lower-priority ones. If an obstacle is detected,
obstacle avoidance overrides formation keeping. If a collision occurs, emergency stop
overrides everything.

```cpp
void behaviorTask(void *params) {
    while (true) {
        SensorData sensors;
        VisionResult vision;
        SwarmMessage swarm_msg;
        
        // Read latest sensor data
        xQueuePeek(sensor_queue, &sensors, 0);
        xQueuePeek(vision_queue, &vision, 0);
        
        MotorCommand cmd = {0, 0, false};
        
        // Priority-ordered behavior stack
        if (sensors.bump_left || sensors.bump_right) {
            cmd = emergencyStop();
        } else if (sensors.ir_left || sensors.ir_right) {
            cmd = obstacleAvoidance(&sensors);
        } else if (swarm_mode == FORMATION) {
            cmd = formationKeep(&vision, &neighbors);
        } else if (swarm_mode == LINE_FOLLOW) {
            cmd = lineFollow(&vision);
        } else {
            cmd = explore();
        }
        
        xQueueOverwrite(motor_queue, &cmd);
        vTaskDelay(pdMS_TO_TICKS(20));  // 50 Hz behavior loop
    }
}
```

### 8.6.2 State Machine for Swarm Modes

```
                    ┌─────────┐
         ┌─────────│  IDLE    │─────────┐
         │         └────┬────┘         │
         │              │ CMD_EXPLORE   │ CMD_FORMATION
         │              ▼              │
         │         ┌─────────┐         ▼
         │    ┌───│ EXPLORE  │    ┌──────────┐
         │    │    └────┬────┘    │ FORMATION │
         │    │         │ TARGET   │          │
         │    │         ▼ FOUND    └────┬─────┘
         │    │    ┌──────────┐        │
         │    │    │ CONVERGE │        │
         │    │    └──────────┘        │
         │    │                        │
         │    │    LOW_BATTERY          │ LOW_BATTERY
         │    ▼         │              │
         │  ┌──────────┐│              │
         └──│ RETURN   │◄─────────────┘
            │ TO BASE  │
            └──────────┘
```

## 8.7 OTA Firmware Updates for Swarm

Updating firmware on 50 robots one-by-one via USB is unsustainable. OTA (Over-The-Air)
updates are essential for swarm management.

### 8.7.1 ESP32 OTA Architecture

ESP-IDF provides robust OTA with dual-partition scheme:
- **Partition A:** Currently running firmware
- **Partition B:** New firmware downloaded via WiFi
- After download completes, boot switches to Partition B
- If new firmware fails (crash loop), automatic rollback to Partition A

### 8.7.2 Swarm OTA Strategy

1. **Command:** Operator sends OTA_UPDATE message via ESP-NOW broadcast (or WiFi).
2. **Staging:** One robot at a time connects to WiFi, downloads firmware from HTTP server
   on laptop, reboots with new firmware.
3. **Verification:** Updated robot broadcasts FIRMWARE_VERSION. Operator confirms.
4. **Cascade:** Next robot updates. Continue until all robots are on new firmware.

**Time estimate:** ~30 seconds per robot (download + reboot). For 50 robots: ~25 minutes
if serialized. With 5 simultaneous downloads: ~5 minutes.

```cpp
void performOTA(const char *firmware_url) {
    esp_http_client_config_t config = {
        .url = firmware_url,
    };
    esp_https_ota(&config);
    esp_restart();
}
```

## 8.8 Debug and Monitoring

### 8.8.1 Swarm Dashboard

A web application running on a laptop that visualizes the swarm:

- Each robot's position (from ESP-NOW heartbeats, relayed through a gateway robot)
- Battery levels (color-coded: green/yellow/red)
- Active behavior state per robot
- Obstacle detections (aggregated map)
- Formation shape overlay
- Live video feed from selected robot

**Implementation:** Gateway robot connects to laptop's WiFi. Receives all ESP-NOW
broadcasts and forwards to laptop via WebSocket. Dashboard in HTML/JS renders the swarm
state.

### 8.8.2 Serial Debug

Each robot outputs debug logs via USB serial (115200 baud). For bench testing, connect
USB cable. For field debugging, ESP-NOW debug messages:

```cpp
// Broadcast a debug log to the monitoring gateway
void swarmLog(const char *fmt, ...) {
    SwarmMessage msg;
    msg.msg_type = MSG_DEBUG_LOG;
    msg.robot_id = MY_ROBOT_ID;
    va_list args;
    va_start(args, fmt);
    vsnprintf((char*)msg.payload, 240, fmt, args);
    va_end(args);
    swarmBroadcast(&msg);
}
```

## 8.9 Software Bill of Materials

All software is open-source and free:

| Component | License | Source |
|-----------|---------|--------|
| ESP-IDF v5.x | Apache 2.0 | https://github.com/espressif/esp-idf |
| Arduino-ESP32 | LGPL 2.1 | https://github.com/espressif/arduino-esp32 |
| esp32-camera | Apache 2.0 | https://github.com/espressif/esp32-camera |
| ESP-NOW | Apache 2.0 | Part of ESP-IDF |
| ESP-WHO | Apache 2.0 | https://github.com/espressif/esp-who |
| PainlessMesh | GPL 3.0 | https://gitlab.com/painlessMesh/painlessMesh |
| FreeRTOS | MIT | Included in ESP-IDF |
| ArduinoJSON | MIT | https://arduinojson.org/ |

Total software cost: **$0.00**

## 8.10 Summary

The software architecture is structured around three key principles:

1. **Dual-core task isolation:** Core 0 handles WiFi, ESP-NOW, and camera. Core 1 handles
   motors, sensors, and behavior decisions. FreeRTOS queues connect them.

2. **Layered communication:** ESP-NOW for real-time swarm coordination (<1ms latency),
   mesh networking for large swarms (50+), WiFi for debug/monitoring. Each layer serves
   a distinct purpose.

3. **Behavior subsumption:** Priority-ordered behaviors from emergency stop (highest) to
   idle exploration (lowest). Swarm coordination behaviors (formation, flocking) integrate
   as mid-priority layers that are overridden by safety behaviors.

The communication architecture scales from 2 robots (simple ESP-NOW broadcast) to 200
(hierarchical mesh with coordinator relay), with bandwidth analysis showing that ESP-NOW
broadcast comfortably supports 20-30 robots and requires optimization above 50.
