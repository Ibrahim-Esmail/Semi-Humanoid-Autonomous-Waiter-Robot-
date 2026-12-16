<a id="top"></a>
 
<h1 align="center">Flash Semi-Humanoid Autonomous Waiter Robot</h1>
<h3 align="center">Graduation Project · Alexandria University, Faculty of Engineering</h3>
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/edb980be-132c-4073-bbbe-7a2bd6a4ba4f" alt="The CYBERWAIT team and the developed service robot" width="82%" />
</p>
 
<p align="center"><em><strong>Figure 1:</strong> The graduation team and the robot</em></p>
 
---
 
## Overview
 
Flash is a graduation project that combines an autonomous restaurant service robot with a digital ordering platform. The system covers mechanical design, custom electronics, embedded control, autonomous navigation and restaurant-order management.
 
> **This repository focuses on the robot hardware and its real-world implementation.**
 
## Table of Contents
 
1. [Project at a Glance](#project-at-a-glance)
2. [Hardware Contribution](#hardware-contribution)
3. [Hardware System](#hardware-system)
   - [System Power and Wiring Overview](#system-power-and-wiring-overview)
   - [Battery Pack and Power Architecture](#battery-pack-and-power-architecture)
   - [Power Distribution PCB](#power-distribution-pcb)
   - [Motor Drive and Hoverboard Electronics](#motor-drive-and-hoverboard-electronics)
   - [Control Electronics and Sensing](#control-electronics-and-sensing)
5. [Other Subsystems](#other-subsystems)
6. [Project Presentation](#project-presentation)
 
---
 
## Project at a Glance
 
The project has four connected subsystems:
 
| # | Subsystem | Scope |
|:-:|---|---|
| 1 | **Robot hardware** | Battery and power distribution, motor drive electronics, control electronics, sensors and the physical drive base |
| 2 | **Mechanical system** | Chassis, structural frame, lifting mechanism, body panels and head assembly |
| 3 | **Autonomous robotics** | ROS 2-based sensing, localization, mapping, navigation and obstacle avoidance |
| 4 | **Digital restaurant platform** | Customer ordering, kitchen and order coordination, and service-status interaction |
 

 
---
 
## Hardware Contribution
 
My work on the robot hardware:
 
- Planned the hardware system and calculated the power required by each component.
- Selected the 10S2P lithium-ion battery pack and assembled it by spot welding.
- Selected the 10S, 30 A BMS and the battery charger for the pack.
- Reused my own PCB design as the control unit board and integrated it into the system.
- Integrated the hoverboard motor controller with the BLDC motors and connected the complete system.
 

 
---
 
## Hardware System


### System Power and Wiring Overview

The first step of the project was to plan the whole hardware system in this diagram. Before selecting parts or designing any board, I mapped every component the robot needs and how each one connects, covering both power and signals. The diagram was then used to work out the power each component requires and to choose the battery, BMS and voltage converters.

Each line type is color-coded by the legend: 42 V, 12 V, 5 V, ground, serial, I²C, PWM, digital signal, USB and the 3-phase motor lines.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3ebcf407-1a8b-4380-8588-5ab6d0b8a620"width="100%" />
</p>
<p align="center"><em><strong>Figure 2:</strong> System power and signal wiring diagram</em></p>

---


 
### Battery Pack and Power Architecture
 
The robot is powered by a **10S2P lithium-ion battery pack** built from 18650 cells.
 
| Parameter | Value |
|---|---:|
| Battery configuration | 10S2P Li-ion (18650 cells) |
| Nominal voltage | 36 V |
| Fully charged voltage | 42 V |
| Capacity | 4,400 mAh (4.4 Ah) |
| Nominal stored energy | 158.4 Wh |
| Battery management | 10S, 30 A BMS |
 
Nominal energy:
 
```math
E = V \times Ah = 36 \times 4.4 = 158.4 \text{ Wh}
```
 
The estimated runtime is about **1.8 hours**, after allowing roughly 20% for conversion and system losses. This is a design estimate. Actual runtime depends on operating conditions and load.
 
#### Battery Assembly Workflow
 
The battery pack was built in these steps:
 
1. Charge and check the cells.
2. Arrange the cells in the battery holder.
3. Spot-weld the cell interconnections.
4. Connect the battery management system (BMS).
5. Insulate and finish the pack with PVC heat-shrink.
 
Real-life photographs of the process:
 
<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/6b5f49fc-32c7-48ac-aca3-fbe08c171f07" alt="Battery cell charging and checking setup" width="100%" />
      <br />
      <em><strong>Figure 3:</strong> Cell charging and checking setup</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/ab377d7e-9590-4c14-9ba7-bf0b4dd1b65a" alt="Cell arrangement in the battery holder" width="100%" />
      <br />
      <em><strong>Figure 4:</strong> Cell arrangement in the holder</em>
    </td>
  </tr>
</table>
 
#### Assembled Battery Pack
 
The finished 10S2P pack after spot welding, BMS connection and PVC heat-shrink insulation:
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/1841534f-58ce-4063-84a9-a0c4504c0966" alt="Final assembled battery pack" width="30%" />
</p>
<p align="center"><em><strong>Figure 5:</strong> Final assembled battery pack</em></p>
 
#### Battery Management System and Charging
 
A **10S, 30 A BMS** is sized for the robot's load as the robot's peak current is below 30 A the BMS protects the pack against:
- Overcharge,
- Over-discharge,
- Overcurrent and
- Short circuit, and
- Balances the cells through the balance leads. 
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/2b176532-115d-4df8-8104-0237f0855f0f"width="40%" />
</p>
<p align="center"><em><strong>Figure 6:</strong> BMS balance-lead connection hardware</em></p>
 
---
 
### Power Distribution PCB
 
A custom power distribution PCB distributes the battery supply to the robot electronics. It converts the 42 V battery line to **12 V** and **5 V** with DC-DC converters and includes a spare converter position.
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/f1923607-40c0-4b03-b05a-9b8b49d4ce7a" alt="Power distribution PCB design" width="30%" />
</p>
<p align="center"><em><strong>Figure 7:</strong> Power distribution PCB</em></p>
 

 
---
 
### Motor Drive and Hoverboard Electronics
 
The robot base uses **two hoverboard BLDC drive motors**. The hoverboard driver electronics handle the motor phase connections, Hall-sensor feedback and the control interface. The ESP32 sends PWM commands to the driver, and Hall/encoder feedback provides speed and position information.
 
<p align="center">
  <img src="https://github.com/user-attachments/assets/8a84565b-6870-4343-991e-a0f2a7661b90" alt="Hoverboard motor-drive electronics" width="70%" />
</p>
<p align="center"><em><strong>Figure 8:</strong> Hoverboard motor-drive electronics</em></p>
 
The drive base also includes the motor-wheel assemblies and their wiring:
 
<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/a3d612f6-4c83-498c-878b-73352d8bcbe0" alt="Drive base and wheel assembly" width="700%" />
      <br />
      <em><strong>Figure 9:</strong> Drive base and wheel assembly</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/d9221ab6-b09b-4864-80fe-ea02f43854f4" alt="Motor wiring detail" width="70%" />
      <br />
      <em><strong>Figure 10:</strong> Motor wiring detail</em>
    </td>
  </tr>
</table>
 

 
---
 
### Control Electronics and Sensing
 
The control electronics connect the embedded controller to the robot's sensors and actuators:
 
| Component | Role |
|---|---|
| **ESP32** | Microcontroller for low-level control and hardware interfacing |
| **BNO055 IMU** | 9-DOF orientation sensing (accelerometer, gyroscope and magnetometer) |
| **RPLIDAR A1** | 360° environmental scanning for mapping and obstacle detection |
| **Raspberry Pi 4** | High-level computing for perception, navigation and decision-making |
 
The control unit board and the BNO055 board:
 
<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/d618099a-fe86-4299-b117-3c3e6a59ce08" alt="Control unit board" width="80%" />
      <br />
      <em><strong>Figure 11:</strong> Control unit board</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/5e8ab305-8135-4bf8-8d0d-d3b2583040e6" alt="BNO055 IMU board" width="50%" />
      <br />
      <em><strong>Figure 12:</strong> BNO055 IMU board</em>
    </td>
  </tr>
</table>
 

 
---
 
## Other Subsystems
 
A short summary of the remaining subsystems, for context.
 
### Mechanical Design
 
- Built around a **5 mm carbon-steel base** and a modular **V-slot aluminum-profile frame**.
- The outer body uses 3 mm black acrylic panels.
- A motorized lifting mechanism raises the serving area.
- The head assembly houses the navigation camera and supports pan movement.
 
### Robotics and Autonomous Navigation
 
- **ROS 2 Jazzy** and micro-ROS connect the high-level computer to the microcontroller.
- LiDAR and IMU data are combined with EKF-based sensor fusion.
- Gazebo and RViz are used for simulation and visualization.
- Navigation uses **A\*** for path planning on a static map and **PPO-based reinforcement learning** for dynamic obstacles.
 
### Digital Ordering Platform
 
- Features: QR-based menu access, menu browsing, cart management, order submission, payment flow and order-status interaction.
- Stack: React 18, Vite, TypeScript, Tailwind CSS, Vercel serverless functions and Supabase (PostgreSQL).
 

 
---
 
## Project Presentation
 
The full graduation project presentation is available here:
 
[**Open the Flash Graduation Project Presentation (PPTX)**](https://github.com/user-attachments/files/36387925/graduation_project_Hardware.Part.pptx)
 

 
