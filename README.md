# Open Fermentation & Curing Chamber (ESP32-S3)

An open-source hardware and firmware platform that converts a standard domestic refrigerator into a precision, closed-loop climate chamber for dough fermentation, proofing, and charcuterie/food curing.

## Overview

Commercial proofing cabinets and curing chambers with accurate temperature and relative humidity control typically cost thousands of dollars, making reproducible environmental control inaccessible to independent researchers, artisan bakers, and makers.

This project bridges applied physics and embedded systems to democratize lab-grade thermal and hygrometric regulation using affordable off-the-shelf components, open wiring schematics, and customizable control logic.

## Key Features

- **Dual-Loop Environmental Control:** Independent regulation of temperature (heating and cooling) and relative humidity.
- **Compressor Protection:** Built-in minimum off-time delays and hysteresis logic to prevent refrigerator compressor short-cycling.
- **Hardware Safety Interlocks:** Sensor timeout detection, fail-safe relay states, and thermal cutoff protections.
- **Telemetry & Calibration Ready:** Designed for continuous data logging and step-response analysis via Home Assistant and Python scripts.

## Hardware Architecture & Bill of Materials (BOM)

| Component | Specification / Model | Role |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32-S3 | Main control logic, sensor polling, and Wi-Fi telemetry |
| **Temp / RH Sensor** | Sensirion SHT30 / SHT31 (I²C) | High-accuracy internal chamber temperature and humidity feedback |
| **Solid-State Relays** | SSR-40DA (Zero-Cross) | Opto-isolated switching for AC loads (compressor & heater) |
| **Heating Element** | Silicone Heating Cable | Gentle, distributed thermal input for proofing/fermentation |
| **Cooling Unit** | Standard Refrigerator Compressor | Active cooling and dehumidification cycle |
| **Humidifier** | 24V Ultrasonic Mist Maker | Fine aerosol humidification for high-RH curing profiles |
| **Air Circulation** | 120 mm DC Fan | Uniform internal airflow to minimize thermal and humidity gradients |

## Wiring Diagram

> **Electrical Safety Warning:** This build involves switching 110V/230V AC mains power (refrigerator compressor and heating cable). Mains wiring must be properly insulated, grounded, fused, and enclosed in a non-conductive junction box. Only work on mains circuits if qualified to do so safely.

![Wiring Diagram](docs/wiring-diagram.jpeg)

*(If your schematic is stored in `docs/`, ensure the filename matches `wiring-diagram.jpeg` so it renders automatically above.)*

### Default GPIO Pinout (`ESP32-S3 DevKitC-1`)

| Signal / Peripheral | GPIO Pin | Notes |
| :--- | :--- | :--- |
| **SHT31 SDA** | `GPIO 8` | I²C Data line |
| **SHT31 SCL** | `GPIO 9` | I²C Clock line |
| **Compressor (SSR-40DA)** | `GPIO 4` | Active-high DC control signal |
| **Heating Cable (Relay IN1)** | `GPIO 5` | 220V silicone heater control |
| **Humidifier (Relay IN2)** | `GPIO 6` | 24V ultrasonic mist maker control |

*(Pin assignments are configurable in `firmware/fermentation-chamber.yaml` depending on your specific ESP32-S3 board layout.)*

## Repository Structure

```text
├── docs/               # Wiring schematics, enclosure notes, and thermodynamic design
├── firmware/           # ESPHome / C++ configurations and control logic for ESP32-S3
├── scripts/            # Python scripts for telemetry logging and PID parameter tuning
├── LICENSE             # Open-source license (MIT)
└── README.md           # Project documentation
```

## Firmware & Control Logic

The firmware runs on an **ESP32-S3** (built with ESPHome / C++) and manages four actuators based on filtered readings from the **SHT3x** probe:

1. **Heating Loop:** Modulates the silicone heating cable through an SSR when chamber temperature drops below the target setpoint.
2. **Cooling Loop:** Engages the refrigerator compressor when temperature exceeds the upper deadband, enforcing a mandatory minimum idle interval between cycles.
3. **Humidification Loop:** Drives the 24V ultrasonic mist maker to maintain target relative humidity without overshooting.
4. **Circulation Fan:** Runs continuously or duty-cycled to prevent stratification inside the insulated cabinet.

## Roadmap

- [x] Hardware assembly, SSR isolation, and baseline wiring schematic
- [x] Core ESP32-S3 temperature and humidity control loop
- [ ] Automated Python step-response analysis and PID auto-tuning scripts
- [ ] Integration of kinetic pH monitoring for dough acidification studies

## License

This project is released under the **MIT License**. See the
