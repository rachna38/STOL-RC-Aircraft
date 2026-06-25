# STOL RC Aircraft Design and Manufacturing

## Overview

This repository documents the complete design, aerodynamic analysis, manufacturing, and assembly of a **Short Take-Off and Landing (STOL) Radio-Controlled Aircraft**.

The project follows a complete workflow, from defining design requirements to manufacturing and final assembly.

---

## Project Workflow

Initial Aircraft Dimensions
    │
    ▼
Airfoil Selection
    │
    ▼
CAD Design (Fusion 360)
    │
    ▼
Aerodynamic Analysis (XFLR5)
    │
    ▼
Manufacturing
    │
    ▼
Assembly
    │
    ▼
Testing & Validation
```

---

# 1. Aircraft Design

The project began by determining the aircraft requirements and sizing calculations.

### Parameters Considered

- Wing Span
- Wing Chord
- Aspect Ratio
- Wing Area
- Estimated Aircraft Weight
- Cruise Speed
- Stall Speed
- Centre of Gravity

These parameters were selected to achieve stable low-speed flight and excellent STOL performance.

---

# 2. CAD Modelling

The aircraft was modelled using **Autodesk Fusion 360**.

The following components were designed:

- Wing
- Fuselage
- Horizontal Stabilizer
- Vertical Stabilizer
- Ailerons
- Elevator
- Rudder

The CAD model was continuously refined to reduce weight while maintaining structural strength.

---

# 3. Aerodynamic Analysis

Aerodynamic performance was analysed using **XFLR5**.

## Airfoil Analysis

Different airfoils were evaluated based on:

- Lift Coefficient (CL)
- Drag Coefficient (CD)
- Lift-to-Drag Ratio (L/D)
- Stall Characteristics
- Pitching Moment (Cm)

The selected airfoil provided high lift and good low-speed characteristics suitable for STOL operation.

## Wing Analysis

The complete wing was analysed for:

- Lift Distribution
- Induced Drag
- Span Efficiency
- Angle of Attack Performance
- Reynolds Number Effects
- Longitudinal Stability

The analysis helped optimize the wing before manufacturing.

---

# 4. Manufacturing

Individual aircraft components were manufactured using different materials depending on structural and functional requirements.

## Materials Used

| Component | Material |
|-----------|----------|
| Wing | Foam |
| Fuselage | Aeroply/ Palsa  |
| Motor Mount |FOAM and Plywood |
| Landing Gear | Carbon Fibre / Aluminium |
| Wing Spar | T spar Aluminium rod |
| Hinges | Nylon Hinges / Tape Hinges |

### Manufacturing Techniques

- Foam Cutting
- Laser Cutting
- Manual Fabrication
- Sanding and Finishing
- monokote covering 
- Taping 

---

# 5. Assembly

After fabrication, the aircraft was assembled systematically.

### Wing Assembly

- Spar Installation
- Wing Skin Assembly
- Aileron Installation
- Hinge Installation
- Servo Installation

### Fuselage Assembly

- Motor Mount Installation
- Landing Gear Installation
- Electronics Bay Assembly

### Tail Assembly

- Horizontal Stabilizer
- Vertical Stabilizer
- Elevator
- Rudder

---

# 6. Electronics Integration

The aircraft was equipped with:

- Brushless DC Motor
- Electronic Speed Controller (ESC)
- Receiver
- Transmitter
- Servos
- LiPo Battery
- Propeller

Control surfaces were calibrated before testing.

---

# 7. Final Inspection

Before flight testing, the following checks were completed:

- Centre of Gravity Verification
- Control Surface Movement
- Servo Direction Check
- Motor Thrust Test
- Structural Inspection
- Fastener Tightening

---

# Software Used

- Autodesk Fusion 360
- XFLR5
- Python
- Git
- GitHub

---

# Repository Structure

```
STOL-RC-Aircraft/
│
├── CAD/
│   ├── Wing
│   ├── Fuselage
│   ├── Tail
│   └── Assembly
│
├── XFLR5/
│   ├── Airfoil Analysis
│   ├── Wing Analysis
│   └── Results
│
├── Manufacturing/
│   ├── 3D Printed Parts
│   ├── Foam Components
│   └── Assembly Photos
│
├── Images/
│
├── Documentation/
│
└── README.md
```

---

# Future Improvements

- CFD Validation using ANSYS Fluent
- Structural FEA
- Weight Optimization
- Flight Testing
- Performance Evaluation
- Design Iterations
