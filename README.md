
# Incremental Forming of Perforated Stainless-Steel Sheets

## Project Overview

This project investigates the deformation behaviour of perforated SS304L stainless-steel sheets during Single Point Incremental Sheet Forming (SPIF).

Incremental Sheet Forming (ISF) is a flexible manufacturing process that produces complex sheet-metal geometries without requiring dedicated dies. This study focuses on optimizing process parameters and analysing their effects on forming forces, perforation distortion, sheet thickness, surface quality, and fracture behaviour.

Finite Element Analysis (FEA) simulations were performed using ABAQUS CAE with the Johnson-Cook material model. The simulation results were validated through experiments conducted on a 3-axis CNC vertical milling machine.

## Objectives

- Study the forming behaviour of perforated SS304L sheets.
- Analyse the effect of spindle speed, feed rate, step depth, and wall angle.
- Investigate contact force variations in the Z-direction.
- Measure radial and circumferential perforation distortion.
- Evaluate sheet thickness variation and surface quality.
- Compare experimental results with numerical simulations.
- Identify suitable process parameters for improved forming performance.

## Materials and Equipment

**Workpiece Material:** SS304L Stainless Steel

**Forming Tool:** 10 mm hemispherical ball-end tool made of Vanadis 4E with Duplex Variantic-1000 PVD coating.

**Experimental Equipment:**
- 3-axis CNC Vertical Milling Machine (FANUC Series)
- Kistler Dynamometer
- Charge Amplifier
- Optical Microscope
- Surface Profilometer

## Software and Technologies

| Software / Tool | Application |
|---|---|
| SolidWorks | CAD model development |
| Autodesk Fusion 360 | Toolpath generation |
| ABAQUS CAE | Finite Element Analysis |
| Design-Expert | Taguchi L9 experimental design |
| DynoWare | Contact force measurement |
| DinoCapture | Perforation distortion measurement |
| ImageJ | Image analysis |

## Methodology

The project was carried out through the following stages:

1. **CAD Modelling:** A truncated cone geometry was developed using SolidWorks.
2. **Toolpath Generation:** Spiral toolpaths were generated using Autodesk Fusion 360.
3. **Experimental Design:** Taguchi L9 orthogonal array was used to design nine experimental combinations.
4. **FEA Simulation:** The forming process was simulated in ABAQUS CAE using the Johnson-Cook material model.
5. **Experimental Validation:** CNC-based forming experiments were conducted using a hemispherical ball-end tool.
6. **Force Measurement:** Contact forces in the Z-direction were recorded using a Kistler dynamometer.
7. **Deformation Analysis:** Perforation distortion, sheet thickness, surface quality, and fracture depth were evaluated.
8. **Validation:** Experimental observations were compared with simulation results.

## Process Parameters

The following process parameters were investigated:

| Parameter | Values |
|---|---|
| Spindle Speed | 300, 600, 900 RPM |
| Feed Rate | 400, 800, 1200 mm/min |
| Step Depth | 0.1, 0.2, 0.3 mm |
| Wall Angle | 40°, 50°, 60° |

**Workpiece Geometry:**
- Material: SS304L
- Initial sheet thickness: 1 mm
- Truncated cone depth: 20 mm
- Outer radius: 35 mm

## Simulation Details

The numerical simulations were performed using ABAQUS CAE.

- Material constitutive model: Johnson-Cook
- Sheet representation: Deformable shell
- Tool representation: Analytical rigid body
- Element type: S4RT
- Global seed size: 10
- Analysis: Explicit finite element simulation
- Temperature condition: Room temperature

### Johnson-Cook Material Constants

| Parameter | Value |
|---|---:|
| A | 277 MPa |
| B | 1300 MPa |
| n | 0.473 |
| C | 0.019 |
| m | 0.497 |

## Experimental Setup

A FANUC 3-axis CNC vertical milling machine was used to perform the incremental forming experiments.

A Kistler dynamometer connected to a charge amplifier was installed beneath the blank holder to measure contact forces in the Z-direction.

The formed sheets were subsequently analysed to evaluate:
- Radial perforation growth
- Circumferential perforation growth
- Sheet thickness variation
- Surface quality
- Maximum forming depth before fracture

A mixture of MoS2 and Omega 612 oil was used as the lubricant to improve surface quality and reduce friction during forming.

## Results and Discussion

### 1. Contact Force Analysis

Contact force in the Z-direction was measured experimentally and compared with ABAQUS simulation results.

For the 40° wall angle:

| Step Depth | Experimental Force | Simulation Force | Error |
|---|---:|---:|---:|
| 0.1 mm | 1180 N | 1146.97 N | 2.79% |
| 0.2 mm | 1020 N | 1592.95 N | 35.96% |
| 0.3 mm | 1130 N | 1599.51 N | 29.35% |

The fluctuations in contact force were associated with the perforations in the sheet, which caused intermittent loss of contact between the tool and workpiece.

### 2. Perforation Distortion

The perforations underwent deformation during the forming process due to non-uniform plastic strain distribution.

Both radial and circumferential distortion were investigated.

Maximum perforation distortion was observed at a 60° wall angle, indicating increased deformation at steeper wall angles.

### 3. Sheet Thickness Variation

Sheet thickness was evaluated for different wall angles and step depths.

The average sheet thickness values reported were:

- 40° wall angle: 0.7313 mm
- 50° wall angle: 0.65 mm

The results demonstrated the influence of wall angle and step depth on material thinning.

### 4. Surface Quality

Surface quality improved with decreasing step depth.

A step depth of 0.1 mm produced a smoother surface with less visible tool marks compared with larger step depths.

### 5. Maximum Depth Before Fracture

Fracture was observed at a 60° wall angle under higher step-depth conditions.

| Step Depth | Maximum Depth Before Fracture |
|---|---:|
| 0.2 mm | 18.289 mm |
| 0.3 mm | 11.891 mm |

The higher step depth resulted in earlier fracture under the investigated experimental conditions.

## Optimized Process Parameters

Based on the experimental observations and simulation results, the following parameters were identified as suitable for improved forming performance:

| Parameter | Optimized Value |
|---|---:|
| Wall Angle | 40° |
| Step Depth | 0.1 mm |
| Spindle Speed | 300 RPM |
| Feed Rate | 800 mm/min |

These parameters provided better thickness retention, smoother surface formation, and reduced heat generation according to the study.

## Key Findings

- ABAQUS simulations were compared with experimental contact force measurements.
- Perforation distortion increased with wall angle.
- Smaller step depths improved surface quality.
- Higher wall angles resulted in greater deformation and increased thinning.
- MoS2 and Omega 612 oil provided improved lubrication compared with multipurpose grease.
- The 40° wall angle and 0.1 mm step depth provided better forming performance.

## Future Scope

- Investigate incremental sheet forming at elevated temperatures.
- Study different perforation sizes, shapes, and patterns.
- Explore localized and tool-assisted heating methods.
- Extend the investigation to other biocompatible materials.
- Further improve the accuracy of numerical simulations.

## Applications

Potential applications of incremental sheet forming include:

- Customized biomedical implants.
- Cranial and facial implants.
- Automobile body components.
- Aerospace sheet-metal components.
- Low-volume customized manufacturing.

## Author

**Veeranala Varshitha Preetham**

B.Tech – Mechanical Engineering

Indian Institute of Technology Bhubaneswar

**Project Supervisor:** Dr. Gaurav Bartarya

## Acknowledgement

This project was carried out at the School of Mechanical Sciences, Indian Institute of Technology Bhubaneswar, under the supervision of Dr. Gaurav Bartarya.

