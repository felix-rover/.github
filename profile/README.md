# F.E.L.I.X. Rover

![First Prototype Render](../assets/render.jpeg)

Central repository and system documentation for the **F.E.L.I.X.** project, an autonomous 6WD rocker-bogie rover developed as a Master's thesis project.

This page provides an overview of the architecture, links to each subsystem repository, and shared guidelines to keep hardware, firmware, high-level software, and mechanics aligned.

---

## Organization Structure

The project is split into independent repositories by domain:

| Repository | Description | Main Stack / Tools |
| :--- | :--- | :--- |
| **[`felix-hardware`](https://github.com/felix-rover/felix-hardware)** | Hierarchical schematics, PCBs (`v1-breakout` → `v2-smd`), local libraries, and manufacturing files (Gerbers, BOM). | KiCad 10 |
| **[`felix-firmware`](https://github.com/felix-rover/felix-firmware)** | Low-level code for motor control, encoder/sensor reading, battery telemetry, and communication with the high-level computer. | PlatformIO / C++, Teensy 4.1 |
| **[`felix-software`](https://github.com/felix-rover/felix-software)** | High-level stack, navigation, remote control, and complex sensor management. | Raspberry Pi, Python / ROS 2 |
| **[`felix-cad`](https://github.com/felix-rover/felix-cad)** | 3D models, mechanical assemblies, brackets, and 3D-printing files. | CAD / STEP / STL |
| **[`felix-docs`](https://github.com/felix-rover/felix-docs)** | Central documentation, interface specifications, power budget, and practical guides. | Markdown, PDF |

---

## System Architecture

The rover is organized into two main layers connected by a dedicated communication bus:

![System overview](https://raw.githubusercontent.com/felix-rover/felix-docs/main/assets/system_overview.png)

---

## Roadmap & To-Do

### Parts Selection & Procurement
- [ ] Order steering servos (4x Miuzei 20 kg)
- [ ] Order low-level MCU (Teensy 4.1)
- [ ] Order I2C PWM driver for steering servos (PCA9685)
- [ ] Decide main battery pack (4S Li-ion/LiPo capacity, C-rate, BMS, and charger)
- [ ] Finalize power distribution components (12V / 6V / 5V buck converters, High-Level buck, XT60, 15A fuse, main switch / E-stop)
- [ ] Source connectors, headers, wiring harness, and mounting hardware
- [ ] *(Optional / Future)* Order 2x additional JGB37-520 motors + encoders for full 6WD expansion

### Mechanical / CAD (`felix-cad`)
- [ ] Create `felix-cad` repository
- [ ] Upload first rocker-bogie prototype CAD assembly
- [ ] Finalize steering mechanism & servo mounts (FL, FR, RL, RR)
- [ ] Design chassis mounting for PCB, battery pack, IMU, and LiDAR STL-19P
- [ ] Fabricate / 3D-print and assemble mechanical prototype

### Hardware & PCB (`felix-hardware`)
- [x] Complete `v1-breakout` hierarchical schematics (`Power_Supply`, `MCU_core`, `Motor_Drivers`, `Sensors_IO`)
- [ ] Run ERC and finalize `v1-breakout` PCB layout & routing
- [ ] Run DRC and generate manufacturing outputs (Gerbers, drill files, BOM, CPL)
- [ ] Order, assemble, and bench-test `v1-breakout` power rails (`12V`, `6V`, `5V`, `3.3V`, `VBAT_SENSE`)
- [ ] *(Future)* Design integrated `v2-smd` PCB revision

### Low-Level Firmware (`felix-firmware`)
- [ ] Create `felix-firmware` repository
- [ ] Bench-test drive motors (JGB37-520), TB6612FNG drivers, and quadrature encoders on Teensy 4.1
- [ ] Bench-test PCA9685 and calibrate steering servos (center trim & angle limits)
- [ ] Integrate BNO055 IMU and battery voltage monitoring (`VBAT_SENSE`)
- [ ] Implement closed-loop motor velocity PID and wheel odometry
- [ ] Implement rocker-bogie steering kinematics (Ackermann / point-turn)
- [ ] Implement HL ↔ LL serial command protocol from `felix-docs` (including watchdog / emergency halt)

### High-Level Architecture & Software (`felix-software`)
- [ ] Decide High-Level SBC / compute unit (and its power requirements)
- [ ] Create `felix-software` repository and define software stack (e.g., ROS 2 vs custom)
- [ ] Define High-Level peripherals & telemetry link (Wi-Fi / radio, camera, remote control UI)
- [ ] Integrate LiDAR STL-19P on High-Level SBC
- [ ] Integrate and test end-to-end HL ↔ LL communication over Serial / USB

### Documentation (`felix-docs`)
- [x] Publish two-level system architecture diagram (`system_overview.drawio` / `.png`)
- [ ] Add remaining component datasheets (Teensy 4.1, PCA9685, Miuzei 20 kg, STL-19P, buck converters)
- [ ] Update `CommandTable` for Felix Rover (4-wheel steering, 6WD encoders, battery telemetry)
- [ ] Update system architecture diagram once High-Level SBC and peripherals are finalized
