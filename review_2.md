# NIMO Smart Perpetual Calendar – Review 2

> **Team:** 07  
> **Branch:** VLSI Electronics Engineering  
> **Academic Year:** 2026–2027  
> **Units:** Millimetres (mm)

## 1. Design Overview

| Parameter | Dimension / Specification |
|---|---|
| Overall enclosure | 180 × 120 × 80 mm |
| Outer body | 3 mm clear acrylic |
| Inner skeleton | 12 × 12 mm rails |
| Date wheel | 60mm × 3–4 mm |
| Number of positions | 31 |
| Angular spacing | 11.6129° |
| Controller | ESP32 DevKit V1 |
| Display | 2.4-inch ILI9341 TFT |
| RTC | DS3231 |
| Motor | 28BYJ-48 + ULN2003 |
| Speaker | 50 mm |
| Amplifier | PAM8403 |
| Power | Rechargeable 5V power-bank module |

## 2. 2D Part Sketches

| Drawing No. | Part Name | Dimensions |
|---|---|---|
| NIMO-DR-01 | Front Panel | 180 × 120 × 80 mm |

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

1.OUTER STRUCTURE AND PANELS
<img width="3694" height="2543" alt="image" src="https://github.com/user-attachments/assets/6aa3ce6b-9f71-4479-9d48-b72e74bbe368" />
2.MECHANISM MOUNT 
<img width="4032" height="3024" alt="GEAR " src="https://github.com/user-attachments/assets/6df66191-5283-4aa7-9740-b644f63ebacc" />
3.FINAL PREVIEW WITH ALL PARTS 
<img width="4032" height="3024" alt="WhatsApp Image 2026-11-12 at 9 43 48 AM (1)" src="https://github.com/user-attachments/assets/466e505b-9f52-4fa0-9454-7feb43066cad" />



## 6.FLOWCHART


flowchart TD
    A([START]) --> B[Power ON from battery]
    B --> C[Initialize ESP32, TFT, RTC and stepper motor]
    C --> D{RTC working?}

    D -- NO --> E[Display RTC error]
    E --> C

    D -- YES --> F[Read date and time from DS3231]
    F --> G[Calculate day, month and year<br/>Check month length and leap year]
    G --> H[Determine required date-wheel position]
    H --> I[Command date-wheel indexing mechanism]
    I --> J[Display date and time on TFT]

    J --> K{Button pressed?}
    K -- NO --> J
    K -- YES --> L{Which button?}

    L -- UP --> M[Increment date]
    L -- DOWN --> N[Decrement date]
    L -- MODE / SELECT --> O[Enter setting mode]

    M --> P[Validate date and handle month/year rollover]
    N --> P
    O --> Q[Select and confirm settings]
    Q --> P

    P --> R[Update RTC if date was changed]
    R --> S[Move wheel to selected date position]
    S --> T[Refresh TFT display]
    T --> J

    classDef startend fill:#c9f2d5,stroke:#245b3c,color:#111;
    classDef process fill:#dcecff,stroke:#17365d,color:#111;
    classDef decision fill:#fff0b3,stroke:#987500,color:#111;
    classDef input fill:#e8dafa,stroke:#604080,color:#111;
    classDef error fill:#ffdada,stroke:#a33,color:#111;

    class A startend;
    class B,C,F,G,H,I,J,P,Q,R,S,T process;
    class D,K,L decision;
    class M,N,O input;
    class E error;


## 7. Design Notes

All dimensions are preliminary design values.

Actual electronic module dimensions, mounting-hole locations, gear geometry and clearances must be measured and verified before fabrication.

 Team 07