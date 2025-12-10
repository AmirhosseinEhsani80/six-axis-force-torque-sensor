# Six-Axis Force–Torque Sensor: Design, Optimization, Fabrication, and Calibration

This repository documents the complete development of a six-axis force–torque (F/T) sensor, including structural optimization, simulation, fabrication, strain gauge placement, circuitry design, calibration, and experimental validation. The work was published in the 11th RSI International Conference on Robotics and Mechatronics (ICRoM 2023).

**Conference paper:**  
Ehsani, A. et al., “Design and Fabrication of an Optimized Six-Axis Force–Torque Sensor,” ICRoM 2023.  
DOI: https://doi.org/10.1109/ICRoM60803.2023.10412501

## Overview

The goal of this project is to design and fabricate a six-axis F/T sensor capable of measuring forces and torques along the x, y, and z axes with high accuracy while remaining low-cost and manufacturable. The sensor structure, electronics, optimization pipeline, and calibration procedure were developed entirely from scratch.

The uploaded paper provides full details of the methodology, simulation results, strain analysis, calibration curves, fabrication process, and experimental accuracy.


<img width="517" height="685" alt="image" src="https://github.com/user-attachments/assets/415a48f6-68f1-46b9-8ee2-d36b2eabb0aa" />


## Design and Optimization

The sensor employs a cross-shaped elastic structure with deformable beams. Key features include:

- Multi-objective genetic algorithm optimization of six geometric parameters  
- Separate cost functions for maximizing strain for Fx, Fy, Fz, Mx, My, and Mz  
- Full symmetry along x and y axes  
- Strain gauge placement selected based on analytical strain distribution  
- Aluminum 7075-T6 for the elastic body and 6061 for other components  

Optimization ensures maximum measurable strain while maintaining manufacturability and structural robustness.

## Finite Element Modeling

ANSYS was used to:

- Simulate strain under forces (500 N) and torques (20 Nm)  
- Verify linearity, convergence, and agreement with analytical strain curves  
- Compute the safety factor (2.1064) to ensure the design does not enter plastic deformation  
- Validate symmetry-based strain distribution in x and y directions  

These simulations are discussed in the paper (Figs. 4–6).

<img width="756" height="412" alt="image" src="https://github.com/user-attachments/assets/9073b9a2-f7bf-456a-9006-5afdeaf73476" />


## Strain Gauge Circuitry

<img width="866" height="528" alt="image" src="https://github.com/user-attachments/assets/351eb8cd-a740-4c98-b246-7e7babbbe67e" />

A total of 16 dual strain gauges (32 single gauges) were installed. Circuitry includes:

- Six Wheatstone bridges  
- Different bridge configurations for force vs. torque axes  
- HX711 16-bit ADC modules for data acquisition  
- Arduino Mega for digital readout  

Gauge installation was performed under a microscope due to precision requirements.

## Fabrication Process

Components were machined using:

- CNC milling  
- Wire-cut machining for internal cuts  
- Magnetic stone finishing  
- Tumbling and anodizing to prevent electrical shorting  
- 3-day stress relief process in sunlight  

The elastic body was machined from 7075-T6 to ensure high stiffness and stable strain behavior.

## Calibration and Experimental Validation

Calibration was performed using a custom-built setup:

- Chrome-rod alignment system  
- Pulley-based force and torque application  
- Weights from 1 g to 55 g  
- MATLAB curve-fitting for calibration equations  

The calibration curve for the z-axis force and equivalent curves for other axes are reported in the paper (Fig. 12).

### Achieved Accuracy

- **Force axes:** 10 mN  
- **Torque axes:** 3.5 mNm  

These results confirm the sensor’s reliability and precision.

## Summary

This project demonstrates the complete engineering pipeline required to create a fully functional six-axis force–torque sensor:

- Conceptual design  
- Genetic optimization  
- Analytical modeling  
- Finite element simulation  
- Precision fabrication  
- Strain gauge installation and circuitry  
- Calibration and experimental validation  

The full conference paper is included in this repository for reference.

> **Additional Materials**  
> Researchers who require access to source code, experimental datasets, calibration files, or other supplementary materials associated with this study may contact **Amirhossein Ehsani** at **amirhosseinehsani80@gmail.com**. Relevant resources can be provided upon reasonable request for scholarly and research purposes.

