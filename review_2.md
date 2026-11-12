# NIMO Smart Perpetual Calendar – Review 2

> **Team:** 07  
> **Branch:** VLSI Electronics Engineering  
> **Academic Year:** 2026–2027  
> **Units:** Millimetres (mm)

## 1. Design Overview

| Parameter | Dimension / Specification |
|---|---|
| Overall enclosure | 360 × 220 × 150 mm |
| Outer body | 3 mm clear acrylic |
| Inner skeleton | 12 × 12 mm rails |
| Date wheel | Ø110 × 3–4 mm |
| Number of positions | 31 |
| Angular spacing | 11.6129° |
| Controller | ESP32 DevKit V1 |
| Display | 2.4-inch ILI9341 TFT |
| RTC | DS3231 |
| Motor | 28BYJ-48 + ULN2003 |
| Home sensor | Hall sensor + magnet |
| Speaker | 50 mm |
| Amplifier | PAM8403 |
| Power | Rechargeable 5V power-bank module |

## 2. 2D Part Sketches

| Drawing No. | Part Name | Dimensions |
|---|---|---|
| NIMO-DR-01 | Front Panel | 360 × 220 × 3 mm |
| NIMO-DR-02 | Rear Panel | 360 × 220 × 3 mm |
| NIMO-DR-03 | Side Panels | 150 × 220 × 3 mm |
| NIMO-DR-04 | Top and Bottom Panels | 360 × 150 × 3 mm |
| NIMO-DR-05 | Internal Mounting Plate | 324 × 184 × 3 mm |
| NIMO-DR-06 | Frame Rails | 12 × 12 mm section |
| NIMO-DR-07 | Corner Brackets | To be finalized |
| NIMO-DR-08 | TFT Bezel | To match actual TFT |
| NIMO-DR-09 | Date Wheel | Ø110 × 3–4 mm |
| NIMO-DR-10 | Wheel Hub | To match shaft |
| NIMO-DR-11 | Wheel Axle | Ø6 mm concept |
| NIMO-DR-12 | Bearing Supports | To match bearings |
| NIMO-DR-13 | Motor Bracket | To match 28BYJ-48 |
| NIMO-DR-14 | Gear Pair | To be calculated |
| NIMO-DR-15 | Hall Sensor Bracket | To match sensor |
| NIMO-DR-16 | Speaker Grille | Ø42 mm opening |
| NIMO-DR-17 | Button Plate | 3 button positions |
| NIMO-DR-18 | ESP32 Mount | Approx. 55 × 28 mm |
| NIMO-DR-19 | RTC and Audio Mounts | To match PCBs |
| NIMO-DR-20 | Power Bank Mount | To match module |
| NIMO-DR-21 | Cable Guides | To suit wiring |

## 3. Front Panel Coordinate Reference

- Panel size: 360 × 220 mm.
- Origin: bottom-left corner.
- X-axis: horizontal.
- Z-axis: vertical.

| Component | Centre / Position |
|---|---|
| Date wheel | X = 260, Z = 112 mm |
| Speaker | X = 82, Z = 45 mm |
| Buttons | X = 324 mm |
| Button 1 | Z = 45 mm |
| Button 2 | Z = 70 mm |
| Button 3 | Z = 95 mm |
| TFT | Upper-left region |

## 4. Drawing Requirements

Every 2D sketch must include:

1. Part name and drawing number.
2. Units in mm.
3. Front, top and side views where required.
4. Overall dimensions.
5. Hole diameters and centre distances.
6. Material and thickness.
7. Quantity required.
8. Manufacturing notes.

## 5. Onshape Workflow

1. Create a new Onshape document.
2. Set units to millimetres.
3. Create a separate Part Studio for each part.
4. Start a sketch on the appropriate plane.
5. Draw the geometry.
6. Apply dimensions using the Dimension tool.
7. Extrude parts where required.
8. Create engineering drawings.
9. Add dimensions and annotations.
10. Export drawings as PDF.
11. Upload the PDFs to this Wiki page.

## 6. Review 2 Checklist

- [ ] All parts have dimensioned 2D sketches.
- [ ] Component dimensions verified.
- [ ] Outer body dimensions finalized.
- [ ] Inner skeleton dimensions finalized.
- [ ] Date wheel mechanism dimensioned.
- [ ] Motor mounting bracket completed.
- [ ] Electronics mounting positions finalized.
- [ ] Onshape Part Studios completed.
- [ ] Complete assembly checked.
- [ ] Wiki drawings uploaded.
- [ ] Dimensions reviewed by project guide.

## 7. Design Notes

All dimensions are preliminary design values.

Actual electronic module dimensions, mounting-hole locations, gear geometry and clearances must be measured and verified before fabrication.

 Team 07