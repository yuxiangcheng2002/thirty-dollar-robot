# Chapter 7: Chassis & Structure

## 7.1 Structural Requirements

The chassis must:

1. **Hold all components securely** — ESP32 module, motor driver, battery, motors, sensors,
   caster wheel. Approximately 8-12 individual components.
2. **Position wheels and caster for stable differential drive** — Two drive wheels on a
   common axle line, caster at opposite end. Wheelbase determines turning behavior.
3. **Mount the camera** — Forward-facing or adjustable angle, with clear FOV.
4. **Protect electronics** — Battery, wiring, and PCB should be shielded from impacts.
5. **Enable swarm identification** — Space for a colored marker, LED, or ArUco tag visible
   to other robots' cameras.
6. **Be reproducible at scale** — The 50th chassis must be identical to the 1st.
7. **Cost ≤ $1-3** — Structure is the most compressible cost category.

**Target dimensions:** 80-100mm long × 60-80mm wide × 40-60mm tall (excluding camera).
Compact enough that 10 robots fit on a standard desk.

## 7.2 Chassis Material Comparison

### 7.2.1 3D Printed (FDM)

**If you have a 3D printer, this is the default choice.**

**Material:** PLA (easiest) or PETG (stronger, slightly harder to print)
**Cost per chassis:** $0.30-1.00 in filament (depending on size and infill)
**Print time:** 1-3 hours per chassis (single unit)
**Accuracy:** ±0.2-0.5mm (adequate for motor mounts and screw holes)

**Strengths:**
- Complete design freedom. Motor mounts, battery pocket, sensor brackets, and cable
  channels can be integrated into a single part.
- Highly reproducible. Print 50 identical chassis from the same STL file.
- Lightweight (PLA: ~1.24 g/cm³, hollow structure).
- Easy to iterate. Modify the CAD file, print a new version in 2 hours.
- Community has published dozens of ESP32 robot chassis on Thingiverse, Printables, and
  GitHub. Many are directly usable or easily modified.

**Weaknesses:**
- Requires a 3D printer ($150-300 for a decent FDM printer like Ender-3 or Prusa Mini).
  This is shared infrastructure, not per-unit cost, but it's a significant barrier.
- Print time scales linearly: 50 chassis at 2 hours each = 100 hours of printing (4+ days
  continuous). For large swarms, this is a bottleneck. Consider multiple printers or a
  print farm service.
- PLA is brittle. A drop from table height can crack motor mounts. PETG is better.
- Layer lines create rough surfaces that may affect wheel/caster contact.

**Swarm considerations:**
- At 50+ units, 3D printing becomes a time bottleneck. See PCB-as-chassis (7.2.5) for an
  alternative that scales better.
- Print a "swarm pack" of 10 chassis at once on a large bed (Ender-3 bed: 220×220mm can
  fit 4-6 small robot chassis).
- Use low infill (15-20%) for speed. Robot is light enough that structural strength isn't
  critical.

### 7.2.2 Laser-Cut Acrylic or MDF

**If you have access to a laser cutter.**

**Material:** 3mm acrylic ($2-5/sheet, yields 5-10 chassis) or 3mm MDF ($1-2/sheet)
**Cost per chassis:** $0.30-1.00
**Cut time:** 5-15 minutes per chassis
**Assembly:** Layer-stack construction (2-3 layers with standoffs)

**Design approach:**
```
Layer 1 (bottom): Motor mounts (cutouts for N20 motors), caster hole, battery pocket
Layer 2 (middle): Electronics platform (ESP32 mount, DRV8833 mount), wire slots
Layer 3 (top, optional): Camera mount, protective cover
Layers connected with M3 standoffs or snap-fit tabs
```

**Strengths:**
- Faster per-unit than 3D printing for flat parts.
- Acrylic looks polished and professional.
- Very reproducible (CNC-controlled cutting).
- Easy to add living hinges, snap-fits, and interlocking tabs in the design.

**Weaknesses:**
- 2D design only (flat layers). Complex 3D features require multiple layers and assembly.
- Laser cutter access required (makerspaces, FabLabs, or online services like Ponoko).
- Motor mounting in flat sheets is less elegant than 3D-printed integrated mounts.
- MDF absorbs moisture and weakens. Acrylic cracks on impact.

**Swarm considerations:** Laser cutting scales well. A 400×600mm sheet yields 10-15 chassis
in one job. Cut 100 chassis in an afternoon.

### 7.2.3 Cardboard / Foam Board

**The zero-cost option.**

Paul McCabe's Hackaday $25 robot proved that corrugated cardboard + hot glue is a
legitimate chassis material for cheap robots.

**Cost:** $0.00-0.10 (found materials)
**Tools:** Knife/scissors, hot glue gun ($5 one-time), ruler

**Strengths:**
- Free. Literally zero cost.
- Easy to cut, fold, and glue. No special tools.
- Lightweight.
- Surprisingly rigid when properly folded (corrugated cardboard is an engineered structure).
- Perfect for workshops where participants build their own chassis.

**Weaknesses:**
- Not reproducible at scale. Each cardboard chassis is handmade with variations.
- Not durable. Moisture, repeated handling, and impacts degrade cardboard.
- Looks rough. For demos and presentations, cardboard screams "prototype."
- Motor mounting requires creative solutions (hot glue, zip ties, tape).
- Not dimensionally precise. Holes for screws and sensors must be hand-cut.

**Foam board (5mm Depron or Dollar Tree foam board):**
- More rigid than cardboard per weight
- Easy to cut with a craft knife
- Takes hot glue well
- $1 for a sheet that yields 5+ chassis
- Better appearance than cardboard

**Swarm considerations:** Cardboard is viable for a "build your own swarm" workshop where
each participant customizes their robot. It's not viable for a research swarm where
mechanical consistency matters.

### 7.2.4 Generic Robot Chassis Kit

Pre-made chassis from AliExpress/Amazon.

**2WD Smart Car Chassis Kit:**
- Includes: Acrylic base plate, 2× TT motors, 2× wheels, caster, battery box, screws
- Size: ~20 × 15cm (large for a swarm robot)
- **Price: $3-5** (AliExpress), $8-12 (Amazon)

**Mini Round Robot Chassis:**
- Diameter: ~10-12cm
- Includes: PCB or acrylic plate, hardware
- **Price: $2-4** (AliExpress)

**Strengths:**
- Ready-made. No design, no fabrication, no tools.
- Includes motors and wheels (if you use TT motors, the kit provides them).

**Weaknesses:**
- Designed for TT motors, not N20. If using N20 motors (our recommendation), the motor
  mounts don't fit.
- Larger than necessary for a compact swarm robot.
- The included TT motors and wheels are duplicates if you're buying N20 separately.
- At $3-5, the chassis alone consumes 10-17% of the $30 budget.

**Verdict:** The cheapest kits ($3-4 on AliExpress) are viable if you accept TT motors
and the larger form factor. For N20 motors, a custom chassis (3D printed or laser cut)
is necessary.

### 7.2.5 PCB-as-Chassis

**The most scalable option for large swarms.**

The robot's PCB serves double duty as the structural chassis. Components are soldered
directly to the PCB, which has cutouts for motors, battery holder, and caster.

**Cost per PCB (JLCPCB/PCBWay):**
- 5 boards (minimum order): $2 + $5 shipping = $1.40/board
- 10 boards: $2 + $5 shipping = $0.70/board
- 50 boards: $8 + $10 shipping = $0.36/board
- 100 boards: $12 + $12 shipping = $0.24/board

**At 50+ units, a custom PCB costs less than 3D printing material.**

**Design approach:**
```
┌─────────────────────────────────┐
│ ○ ○ ○         ESP32-S3-CAM      │ ← Headers/castellated pads
│           mounted here           │
│                                  │
│  [DRV8833]    [TP4056]          │ ← Surface-mount or through-hole
│                                  │
│  ┌──┐                    ┌──┐   │
│  │M1│ ← motor cutout     │M2│  │ ← motors press-fit or screwed
│  └──┘                    └──┘   │
│                                  │
│         [18650 holder]           │ ← Battery underneath
│                                  │
│        ○ (caster hole)           │
└─────────────────────────────────┘
```

**Strengths:**
- All electronics integrated. No wiring between separate breakout modules.
- Extremely reproducible. Every unit is identical.
- Cost decreases dramatically with volume (see table above).
- Compact. No wasted space for mounting separate modules.
- Professional appearance.
- Structurally rigid (1.6mm FR4 is stiff and durable).

**Weaknesses:**
- Requires PCB design skills (KiCad, EasyEDA). 10-20 hours for initial design.
- Minimum order quantity (5-10 boards). First prototype batch is $7-10 total.
- 2-week lead time from order to delivery (JLCPCB standard shipping).
- Design errors require a new PCB revision (vs reprinting a chassis in 2 hours).
- If using an ESP32-S3-CAM all-in-one module, the PCB mostly provides interconnect and
  structure — the ESP32 module is still a pre-made board soldered on as a header module.

**Recommendation for swarm builds:**
- **1-10 robots:** 3D printed chassis. Fastest iteration, no PCB design needed.
- **10-50 robots:** Consider PCB-as-chassis. Design investment amortizes over 50 units.
- **50+ robots:** PCB-as-chassis is the clear winner on cost, consistency, and assembly time.

## 7.3 Chassis Design Principles

### 7.3.1 Center of Gravity

The robot's center of gravity (CG) must be:
- **Between the drive wheels and the caster** (longitudinally). If CG is ahead of the
  wheels, the robot tips forward. If behind the caster, it tips backward.
- **Centered laterally** (left-right). Asymmetric weight distribution causes curved
  driving.

**Battery placement is critical.** An 18650 cell weighs 45-50g — often the heaviest single
component. Place it at the geometric center of the chassis, between the wheels.

```
        Caster (rear)
            │
            │  ← Battery here (CG centered)
            │
   Wheel ───┼─── Wheel (drive axle)
            │
        Camera (front, elevated)
```

### 7.3.2 Motor Mounting

N20 motors need secure mounting that:
- Holds the motor body firmly (12mm diameter)
- Aligns the shaft perpendicular to the chassis
- Allows the wheel to spin freely without rubbing

**3D printed:** Design a snug cylindrical pocket (12.1mm inner diameter) with a retention
clip or zip-tie slot. The motor press-fits in and is retained by friction + clip.

**PCB-as-chassis:** Use a cutout slightly larger than the motor body (12.5mm × 25mm) with
mounting tabs that accept M2 screws through the motor's mounting holes (if present) or
a 3D-printed motor clip that screws to the PCB.

**Laser-cut:** Two layers with semicircular cutouts that sandwich the motor body. Secured
with M3 bolts through both layers.

### 7.3.3 Caster Mounting

The ball caster height must match the drive wheel height to keep the chassis level:

**Calculation:**
- Wheel diameter: 34mm → wheel center height: 17mm
- Motor center height above chassis bottom: ~6mm (half of 12mm motor)
- Caster must raise the rear of the chassis to the same height as the wheel axle

If wheels are 34mm diameter and mounted so the axle is 17mm above ground, and the chassis
is 6mm above the axle (half motor diameter), the rear of the chassis is 23mm above ground.
The caster ball + housing must be ~23mm tall, or spacers must be added.

**Most small ball casters are 10-15mm tall.** A 3D-printed spacer or stack of washers makes
up the difference.

### 7.3.4 Swarm Identification Features

Each robot in a swarm needs to be identifiable:

**Physical ID markers:**
- Colored tape on top (visible to overhead camera): $0.01
- Unique ArUco marker printed on paper, glued to top: $0.01
- Colored LED (WS2812B) on top, unique color per robot: $0.05 (configured in software)

**Design the chassis with a flat top surface** (~25×25mm minimum) for mounting identification
markers. If using ArUco markers, a white background behind the marker improves detection.

### 7.3.5 Wire Management

With 8+ components connected by wires, cable management is essential:

- **Channels in 3D-printed chassis:** Design recessed channels for wires.
- **Zip ties:** $0.01 each. The universal wire organizer.
- **Hot glue:** Secure wires to the chassis surface. Removable with isopropyl alcohol.
- **Proto board:** A small piece of perf board ($0.10-0.20) serves as a central connection
  point where all wires converge. Solder-based connections are more reliable than breadboard.

## 7.4 Reference Chassis Designs

### 7.4.1 "Minimum Viable Chassis" (Cardboard)

```
Materials: Corrugated cardboard, hot glue, zip ties
Tools: Knife, ruler, hot glue gun
Cost: ~$0.05 (glue sticks)
Time: 30-45 minutes

Base plate: 90 × 70mm cardboard rectangle
Motor mounts: Fold cardboard strips into U-channels, hot-glue to base
Battery pocket: Cardboard walls on three sides, friction fit
ESP32 mount: Hot-glue the module directly to the base plate
Caster: Marble in a cardboard cup, glued to rear underside
```

### 7.4.2 "Clean and Compact" (3D Printed)

```
Material: PLA, 15% infill, 0.2mm layer height
Print time: ~90 minutes
Cost: ~$0.50 filament
Dimensions: 85 × 65 × 15mm (base plate)

Features:
- Integrated N20 motor pockets (press-fit, 12.1mm ID)
- 18650 battery channel (runs lengthwise, center)
- M2 standoff holes for ESP32-S3-CAM module
- DRV8833 pocket with solder pad access holes
- TP4056 module pocket with USB port exposure
- Ball caster mount (rear, with height-adjustment spacer)
- Top-mount camera bracket (adjustable angle via friction hinge)
- Cable channels connecting all component areas
- Flat top surface with ArUco marker recess (25×25mm)
```

**This design would be published as STL/STEP files in the project repository.**

### 7.4.3 "Swarm Scale" (PCB-as-Chassis)

```
PCB: 2-layer, 1.6mm FR4, 85 × 65mm
Fabrication: JLCPCB ($0.24/board at 100 qty)
Assembly: 20-30 minutes per unit

Integrated on PCB:
- ESP32-S3-CAM module footprint (castellated pad or header)
- DRV8833 IC directly soldered (MSOP-10, saves breakout board cost)
- TP4056 charging IC directly soldered (SOP-8)
- DW01A protection IC directly soldered
- Decoupling capacitors (0805 SMD)
- Battery holder footprint (through-hole)
- Motor connector pads
- Sensor connector headers
- Power switch footprint
- Status LED (0805 SMD)
- WS2812B footprint (for swarm ID LED)
- Voltage divider resistors (0603 SMD)

Not on PCB (attached mechanically):
- N20 motors (in cutouts, secured with clips)
- 18650 cell (in holder soldered to PCB)
- Camera (part of ESP32-S3-CAM module)
- Ball caster (screwed to underside)
- Wheels (on motor shafts)
```

**The PCB-as-chassis consolidates ~$2-3 worth of breakout boards** (DRV8833 breakout,
TP4056 breakout, proto board) into the PCB itself. At 50+ units, the bare component
cost (IC + passives) is $0.50-1.00 less than buying breakout boards.

## 7.5 Assembly Guide

### 7.5.1 Assembly Order (3D Printed Chassis)

1. **Motors first.** Press-fit N20 motors into chassis pockets. Secure with a drop of
   hot glue or a printed clip. Solder motor leads (red/black wires, ~10cm).

2. **Battery holder.** Screw or glue to chassis center. Route wires to power area.

3. **ESP32-S3-CAM module.** Mount on M2 standoffs (4mm height). This elevates the module
   above the chassis, allowing wires to route underneath.

4. **DRV8833 module.** Mount adjacent to ESP32 with double-sided tape or M2 screws.
   Solder signal wires to ESP32 GPIO and motor leads to output.

5. **TP4056 module.** Mount at edge of chassis with USB port accessible. Wire to battery
   holder (through the protection IC).

6. **Sensors.** IR modules at front corners (hot glue or small screws). IMU on main board
   or near chassis center (double-sided tape).

7. **Caster.** Screw to rear underside. Add spacer if height doesn't match wheels.

8. **Wheels.** Press onto motor shafts. Should be snug friction fit on 3mm D-shaft.

9. **Wiring.** Connect all power and signal wires. Use proto board as junction if needed.

10. **Test.** Insert battery, flip switch, verify ESP32 boots, motors respond, camera
    streams.

### 7.5.2 Assembly Time

| Method | First unit | Subsequent units | 10 units | 50 units |
|--------|-----------|-----------------|----------|----------|
| Cardboard | 60-90 min | 30-45 min | 5-7 hours | 25-35 hours |
| 3D printed | 45-60 min | 20-30 min | 4-5 hours | 17-25 hours |
| PCB-as-chassis | 30-45 min | 15-20 min | 2.5-3.5 hours | 12-17 hours |

PCB-as-chassis is fastest because there's no mechanical assembly of breakout boards —
everything is pre-positioned on the PCB. The main assembly is soldering + motor/battery
attachment.

## 7.6 Structural Comparison

| Property | Cardboard | 3D Printed | Laser-Cut | PCB-as-Chassis |
|----------|-----------|-----------|-----------|---------------|
| Cost/unit | $0.05 | $0.50 | $0.50 | $0.24-1.40 |
| Reproducibility | Poor | Excellent | Excellent | Excellent |
| Durability | Poor | Good | Fair | Excellent |
| Design effort | None | Medium (CAD) | Medium (2D) | High (PCB + CAD) |
| Fab time/unit | 30 min | 90 min (print) | 10 min (cut) | 0 min (ordered) |
| Assembly time | 45 min | 30 min | 35 min | 20 min |
| Scales to 100+ | No | Slow | Yes | Yes (best) |
| Weight | Light | Light | Medium | Medium |

## 7.7 Open-Source Chassis Designs Worth Studying

1. **Otto DIY** (https://www.ottodiy.com/) — A biped robot with open-source 3D-printed
   body. Excellent example of designing for 3D printing with snap-fits and integrated
   features. Not a wheeled robot, but the CAD methodology is instructive.

2. **Elegoo Smart Robot Car** — While not open-source, teardown photos reveal efficient
   chassis design: layered acrylic with standoffs, smart use of space.

3. **Mini-Pupper** (https://minipupper.com/) — Open-source quadruped with PCB-as-chassis
   design. Shows how a complex robot can use the PCB as primary structure.

4. **SMARS** (https://www.smarsfun.com/) — Simple modular robot with 3D-printed chassis
   designed for easy modification. Good example of modular design for education.

5. **Kilobot** — At 33mm diameter, the Kilobot uses a custom circular PCB as its entire
   structure. All components (motors, battery, IR sensors, MCU) mount directly to the PCB.
   The ultimate PCB-as-chassis design.

## 7.8 Swarm Formation: Physical Considerations

### 7.8.1 Robot Footprint and Minimum Formation Spacing

With an 85×65mm chassis + 34mm wheel protrusion on each side, the robot's physical
envelope is approximately 85×100mm.

**Minimum safe spacing between robots in formation:** 150-200mm center-to-center.
This allows ~50-100mm gap between robot edges — enough to avoid collisions during
slight tracking errors.

**Arena size for swarm formations:**
- 5 robots in a line: ~1m linear
- 10 robots in a 2D grid (5×2): ~1m × 0.5m
- 20 robots in a circle: ~1.5m diameter
- 50 robots in free formation: ~2m × 2m arena

A standard 6-foot folding table (180×76cm) comfortably holds 10-15 robots. A floor area
of 2×2m (using tape to mark the arena boundary) handles 20-50 robots.

### 7.8.2 Visual Marker Placement

For camera-based swarm identification, markers must be visible to neighboring robots:

- **Top-mounted marker:** Visible to overhead camera (if used). Not visible to other
  robots' forward-facing cameras.
- **Front-mounted marker:** Visible to robots behind this one. Most useful for
  leader-follower formations.
- **360° marker (LED ring or cylindrical sticker):** Visible from all directions. Most
  useful for general formations. A WS2812B LED on a short stalk above the chassis
  provides 360° visibility.

**Recommendation:** Mount WS2812B LED on a 3-4cm vertical post at the center of the robot.
Visible from all directions, configurable color/pattern in software, $0.05 per robot.

## 7.9 Bill of Materials: Structure

### 3D Printed Chassis

| Component | Qty | Cost | Notes |
|-----------|-----|------|-------|
| PLA filament (~15g) | 1 | $0.30-0.50 | 15% infill |
| M2×8mm screws | 4 | $0.10 | For ESP32 mounting standoffs |
| M2×12mm standoffs | 4 | $0.10 | Nylon or brass |
| Hot glue sticks | 2 | $0.05 | For motor retention and wiring |
| WS2812B LED | 1 | $0.05 | Swarm ID |
| ArUco marker (printed) | 1 | $0.01 | Paper, glued on top |
| **Total** | | **$0.61-0.81** | |

### PCB-as-Chassis (at 50+ units)

| Component | Qty | Cost @50 | Notes |
|-----------|-----|----------|-------|
| Custom PCB (85×65mm) | 1 | $0.36 | JLCPCB, 2-layer |
| M2 hardware (screws, standoffs) | 1 set | $0.10 | For ESP32 module mounting |
| WS2812B LED | 1 | $0.05 | Soldered to PCB |
| **Total** | | **$0.51** | |

## 7.10 Summary

The chassis is the most flexible cost category in our design:

- **Minimum cost:** Cardboard/foam board ($0.05) — functional, ugly, non-reproducible
- **Recommended (small swarm):** 3D printed PLA ($0.60) — clean, reproducible, iterable
- **Recommended (large swarm):** PCB-as-chassis ($0.36-0.51 at 50+ units) — integrates
  electronics and structure, fastest assembly, most consistent

The transition from 3D-printed to PCB-as-chassis at 50+ units is a key scaling decision.
It requires upfront PCB design investment (10-20 hours) but saves assembly time and
improves consistency across the fleet.

Physical design for swarm use adds two requirements not present in single-robot builds:
360° visibility markers (WS2812B LED on a post) and consistent dimensions (identical
motor placement, wheel alignment, and CG location across all units).
