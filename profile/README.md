# F.E.L.I.X. Rover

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

```text
[ Raspberry Pi (High-Level) ]  <--- UART / USB / CAN --->  [ Teensy 4.1 (Low-Level) ]
                                                                   |
                          +----------------------------------------+----------------------------------------+
                          |                                        |                                        |
                 [ Power Supply ]                         [ Motor Drivers ]                          [ Sensors & I/O ]
           (+BATT, +5V, +3V3, VBAT_SENSE)           (6x PWM/DIR + Encoder A/B)                    (I2C, SPI, UART, GPIO)
