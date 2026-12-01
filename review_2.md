# NIMO Smart Perpetual Calendar — Review 2

> **Team:** 07  
> **Branch:** VLSI Electronics Engineering  
> **Academic Year:** 2026–2027  
> **Units:** Millimetres (mm)

## 1. Updated Design Overview

The updated NIMO model uses a larger rectangular enclosure to accommodate the 180 mm date ring, internal gear teeth, drive gear, TFT display, and supporting frame.

| Parameter | Updated dimension / specification |
|---|---|
| Overall enclosure / front panel | **360 × 220 mm** |
| Enclosure depth | **80 mm** |
| Outer body | 3 mm clear acrylic |
| Inner skeleton | 12 × 12 mm rails |
| Date wheel / ring | **Ø180 × 3–4 mm** |
| Date positions | 31 |
| Angular spacing per date | 11.6129° |
| Internal ring gear | 114 teeth |
| Small drive gear | 20 teeth |
| Gear module | 1.25 mm |
| Pressure angle | 20° |
| Gear pitch centre distance | **58.75 mm** |
| Controller | ESP32 DevKit V1 |
| Display | 2.4-inch ILI9341 TFT |
| RTC | DS3231 |
| Motor | 28BYJ-48 stepper motor + ULN2003 driver |
| Speaker | 50 mm |
| Amplifier | PAM8403 |
| Power | Rechargeable 5 V power-bank module |

### Date Wheel Positioning

- Front-panel coordinate origin: bottom-left corner.
- X-axis: horizontal.
- Z-axis: vertical.
- Date wheel centre: **X = 260 mm, Z = 112 mm**.
- Date wheel outer diameter: **180 mm**.
- Date wheel radius: **90 mm**.
- Date step: **360° ÷ 31 = 11.6129°**.

## 2. Internal Gear and Drive Gear

The date ring is driven by a small spur gear engaging the internal teeth on the back of the ring.

| Gear parameter | Internal date ring | Small drive gear |
|---|---:|---:|
| Number of teeth | 114 | 20 |
| Module | 1.25 mm | 1.25 mm |
| Pressure angle | 20° | 20° |
| Pitch diameter | 142.5 mm | 25 mm |

**Gear ratio:** 114:20 = **5.7:1**.

**Centre distance:** (142.5 − 25) ÷ 2 = **58.75 mm**.

The small gear centre is positioned 58.75 mm from the date ring centre, along the chosen radial direction. The gear pair must be checked for smooth engagement and clearance before cutting the final acrylic parts.

## 3. 2D Part Sketch / Drawing Register

| Drawing No. | Part name | Updated dimensions / specification |
|---|---|---|
| NIMO-DR-01 | Front panel | 360 × 220 mm |
| NIMO-DR-02 | Rear panel | 360 × 220 × 3 mm |
| NIMO-DR-03 | Side panels | 220 × 80 × 3 mm (2 pieces) |
| NIMO-DR-04 | Top and bottom panels | 360 × 80 × 3 mm (2 pieces) |
| NIMO-DR-05 | Internal mounting plate | 324 × 184 × 3 mm (initial layout; verify against rail positions) |
| NIMO-DR-06 | Frame rails | 12 × 12 mm section; cut lengths to suit 360 × 220 mm frame |
| NIMO-DR-07 | Corner brackets | Finalize to suit 12 × 12 mm rails |
| NIMO-DR-08 | TFT bezel | Cut-out to match actual TFT module |
| NIMO-DR-09 | Date wheel | Ø180 × 3–4 mm |
| NIMO-DR-10 | Wheel hub | Bore to match the selected shaft / hub |
| NIMO-DR-11 | Wheel axle | Ø6 mm concept; confirm with selected bearing and hub |
| NIMO-DR-12 | Bearing supports | Match actual bearing dimensions |
| NIMO-DR-13 | Motor bracket | Match 28BYJ-48 mounting dimensions |
| NIMO-DR-14 | Gear pair | 114-tooth internal ring + 20-tooth pinion, module 1.25, 20° pressure angle |
| NIMO-DR-15 | Hall sensor bracket | Match selected sensor and magnet position |
| NIMO-DR-16 | Speaker grille | Ø42 mm opening for 50 mm speaker (confirm speaker frame clearance) |
| NIMO-DR-17 | Button plate | 3 button positions |
| NIMO-DR-18 | ESP32 mount | Approx. 55 × 28 mm; verify board dimensions |
| NIMO-DR-19 | RTC and audio mounts | Match actual modules / PCB dimensions |
| NIMO-DR-20 | Power-bank mount | Match selected power-bank module |
| NIMO-DR-21 | Cable guides | Route to suit wiring |

## 4. Front Panel Coordinate Reference

| Component | Centre / position |
|---|---|
| Date wheel | X = 260 mm, Z = 112 mm |
| Speaker | X = 82 mm, Z = 45 mm |
| TFT | Upper-left region |
| Buttons | Right-side control region |

Use the front-panel origin at the bottom-left corner. Confirm every cut-out against the physical component before exporting the final DXF.

## 5. Mechanical Assembly and Validation

1. Fix the date ring concentrically on its hub and axle.
2. Position the 20-tooth drive gear so its centre is 58.75 mm from the date ring centre.
3. Align the gear faces in the same plane and provide suitable axial clearance.
4. Support the date ring with bearings or rollers; do not let the motor shaft carry the ring's weight.
5. Rotate the ring by hand through a full revolution and check for tight spots, tooth collision, and wobble.
6. Confirm the 31 date positions are spaced by 11.6129°.
7. Test a small acrylic gear segment and the pinion before laser-cutting the full ring.
8. Confirm the motor bracket, hub bore, bearing fit, and sensor bracket against the actual hardware.

## 6. Electronics and Control

- ESP32 DevKit V1 is the main controller.
- DS3231 provides real-time clock data.
- 28BYJ-48 stepper motor is driven through the ULN2003 module.
- TFT displays time, date, and calendar status.
- Hall sensor provides a home/reference position for the wheel.
- PAM8403 amplifier drives the 50 mm speaker.
- Rechargeable 5 V power-bank module supplies the system.

The calendar should retain basic timekeeping and date display when internet connectivity is unavailable.

## 7. Items to Confirm Before Final Laser Cutting

- Measure the actual motor shaft and finalize the pinion bore.
- Confirm the hub, axle, and bearing dimensions.
- Verify the internal gear tooth profile and mesh in the assembly.
- Confirm the date ring's final outside diameter and tooth-root clearance.
- Check all panel sizes against the final 360 × 220 × 80 mm enclosure.
- Confirm the physical TFT, speaker, buttons, RTC, ESP32, and power-bank module cut-outs.

> **Dimension update note:** The earlier page contained conflicting smaller enclosure and date-wheel dimensions. This revision uses the updated 360 × 220 mm front panel, 80 mm depth, and Ø180 mm date wheel described for the current model. Dimensions marked “verify” or “match actual component” should be measured before fabrication.

## 8. image previews for the selected concept 
## 1.front view with the wheels.
<img width="882" height="1280" alt="WhatsApp Image 2026-11-28 at 11 22 19 PM (1)" src="https://github.com/user-attachments/assets/3ea09a9f-2a71-424e-a6f7-4f5f888d2ea8" />

## 2.exploaded preview.
<img width="1113" height="1600" alt="WhatsApp Image 2026-11-28 at 11 21 36 PM (1)" src="https://github.com/user-attachments/assets/a0aec617-48c9-4fe0-b6e2-259fb4d946df" />

## 3.motor and gear allignment.
<img width="964" height="1418" alt="WhatsApp Image 2026-11-28 at 11 20 19 PM" src="https://github.com/user-attachments/assets/a4db738d-ba6d-4c12-b427-661439e8fb6c" />
