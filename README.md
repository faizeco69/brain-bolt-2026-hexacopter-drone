# Brain Bolt 2026 — Modular Hexacopter Drone

Team Echelon Five · National Level · Autodesk India Private Limited problem statement

## Overview

The Autodesk India challenge is to research and design a **safe, civilian, non-weaponized modular multi-mission UAV platform for Bharat**. The brief targets agriculture, disaster response, healthcare logistics, inspection, environmental monitoring, mapping, and observation, using one airframe rather than separate mission-specific aircraft.

The submitted concept is a foldable six-arm hexacopter built in Autodesk Fusion. Its central universal bay is intended to accept interchangeable payload modules through an indigenous tool-less quick-lock mechanism. The design report describes generative-design work on arm-folding joints and payload mounts, together with structural simulation and motion studies. It identifies carbon-fiber composite tubing for the primary frame and arms, generatively designed 3D-printed payload-bay/quick-lock parts, and standardized metric Grade 8.8 or stainless-steel A2 fasteners. The report's total aircraft weight is left blank, and the supplied presentation does not enumerate the two mission-module configurations or numerical validation results; these values are therefore not asserted here.

## System and design flow

```mermaid
flowchart TD
    A[Autodesk India Brain Bolt challenge] --> B[Define civilian multi-mission requirements and Indian field conditions]
    B --> C[Choose foldable six-arm hexacopter architecture]
    C --> D[Size central body, arms, landing gear, battery, and payload envelope]
    D --> E[Build complete Autodesk Fusion CAD assembly]
    E --> F[Design universal payload bay and tool-less quick-lock interface]
    F --> G[Develop interchangeable mission payload modules]
    E --> H[Generative design of arm-fold joints and payload mounts]
    H --> I[Refine for local manufacturing and standard fasteners]
    I --> J[Structural FEA and motion-study validation]
    G --> K[Check payload retention, sensing, safety, and field changeover]
    J --> L[Review manufacturability, maintenance, and deployment]
    K --> L
    L --> M[Render, explode, document, and present final assembly]
    subgraph Airframe architecture
      R1[Six foldable / replaceable arms] --> R2[Hexagonal central body]
      R2 --> R3[Battery and flight-controller enclosure]
      R2 --> R4[Universal quick-lock payload bay]
      R2 --> R5[Landing gear]
      R4 --> R6[Interchangeable civilian mission modules]
    end
    C -. defines .-> R1
    D -. defines .-> R2
    F -. implements .-> R4
```

## Key specifications

| Parameter | Value / definition | Source |
|---|---|---|
| Challenge | Research and develop a Modular Multi-Mission UAV Platform for Bharat; Autodesk India Private Limited, IMECE India 2026 National Level | Problem statement |
| Mission scope | Civilian multi-purpose platform; agriculture, disaster response, healthcare/logistics, inspection, environmental monitoring, mapping, observation | Problem statement and presentation |
| Safety | Civilian and non-weaponized; secure battery/payload locking, fail-safe landing, geofencing-ready electronics | Problem statement |
| Configuration | Stable hexacopter; six foldable and replaceable arms | Problem statement |
| Payload interface | Central universal bay, quick-lock interchange, payload-lock sensing; tool-less modularity described in presentation | Problem statement and presentation |
| Maximum payload | 2 kg (design assumption) | Presentation, p. 9 |
| Arm | L = 317.5 mm, W = 35 mm, H = 25 mm, thickness = 5 mm | Presentation, p. 8 |
| Clamp | H = 10 mm, W = 165 mm, L = 263.8 mm | Presentation, p. 8 |
| Central body | Hexagonal body, diameter = 240 mm, thickness = 5 mm | Presentation, p. 8 |
| Landing gear | Height = 523 mm | Presentation, p. 8 |
| Propeller | 14-inch size (rendered in source as 14″) | Presentation, p. 9 |
| Motor | Diameter = 42 mm | Presentation, p. 9 |
| Propeller shaft spacing | 420 mm propeller-to-propeller | Presentation, p. 9 |
| Battery | LiPo, 170 × 76 × 65 mm | Presentation, p. 9 |
| Thrust-to-weight ratio | 2:1 (presentation label appears as “thrust to height ratio”) | Presentation, p. 9; label retained as reported |
| Total aircraft weight | Not specified; field is blank in presentation | Presentation, p. 9 |
| Frame and arms | Carbon-fiber composite tubing | Presentation, p. 8 |
| Payload bay / quick lock | Generatively designed 3D-printed structural components | Presentation, p. 8 |
| Fasteners | Standard metric Grade 8.8 / stainless steel A2 | Presentation, p. 8 |
| Validation evidence | Report describes generative design, FEA, and motion studies; numerical loads, stresses, and motion results are not enumerated in extracted report text | Presentation |

## Visual showcase

![Hexacopter isometric render](images/hexacopter%20isometric.jpeg)

![Hexacopter isometric render, alternate view](images/hexxacopter%20isometric%202.jpeg)

![Hexacopter isometric render, third view](images/hexacopter%20isometric%203.jpeg)

## Repository structure

```text
.
├── cad/
│   └── final drone assem.zip               # original Fusion/SolidWorks assembly and assets
├── docs/
│   ├── AUTODESK India Problemstatement.pdf
│   └── Drone Presentation.pdf
├── images/                                  # original drone renders
├── .gitattributes                           # Git LFS rules
├── .gitignore
└── README.md
```

The CAD archive and original documents are preserved. The assembly ZIP is stored through Git LFS to keep CAD and presentation assets together with the project.
