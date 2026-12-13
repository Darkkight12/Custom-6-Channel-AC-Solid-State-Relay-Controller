# 6-Channel AC Solid-State Relay Controller

A custom-built, Arduino Nano-based, 6-channel AC Solid-State Relay (SSR) controller using MOC3021 optocouplers and BT136 TRIACs. Designed for independent AC load switching, lighting automation, sequential control, and other AC switching applications.

The project incorporates a zero-cross detection system for synchronized AC switching, with scope for future expansion into advanced lighting control and automation.

## Features

- **6 Independent AC Channels:** Individually control six AC loads.
- **Custom TRIAC-Based SSR:** Uses MOC3021 optocouplers and BT136 TRIACs instead of conventional mechanical relays.
- **Zero-Cross Detection:** Detects AC waveform zero crossings to synchronize switching operations.
- **Programmable Switching:** Supports custom switching sequences and patterns.
- **Lighting Effects:** Multiple programmable lighting patterns and sequences.
- **Adjustable Timing:** Configurable switching intervals and pattern duration.
- **Microcontroller Control:** Arduino Nano-based control system.
- **Expandable Design:** Supports additional control features such as potentiometers, push buttons, and LDR-based automation.

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Nano | 1 |
| MOC3021 Optocoupler | 6 |
| BT136-600D TRIAC | 6 |
| Resistors | As required |
| Zero-cross detection circuit | 1 |
| AC input and output terminals | As required |

## Working Principle

Each channel consists of a MOC3021 optocoupler and a BT136 TRIAC.

The Arduino Nano controls the optocoupler input. When activated, the optocoupler provides an isolated gate-triggering path for the TRIAC, allowing the connected AC load to operate.

The TRIAC continues conducting until its current falls below its holding current, normally around the AC current zero crossing.

### Zero-Cross Detection

The zero-cross detection circuit monitors the AC waveform and generates a logic signal whenever the waveform passes through zero volts.

The Arduino Nano can use this signal to synchronize switching operations with the AC supply frequency.

Benefits include:

- Synchronized AC switching.
- Reduced switching transients for suitable switching loads.
- Improved timing accuracy for AC-controlled applications.
- A foundation for more advanced AC power control.

**Note:** The MOC3021 is a random-phase optocoupler, not an integrated zero-cross optocoupler. Zero-cross synchronization is implemented separately through the detection circuit and firmware. Zero-cross switching is not the same as phase-angle dimming.

## Applications

This controller is designed as a general-purpose AC switching platform, not limited to lighting chasers.

### 1. Lighting Automation
- Independent control of multiple lighting circuits.
- Automatic lighting schedules.
- Sequential lighting operations.
- Decorative and architectural lighting.

### 2. AC Lighting Chaser
- Multiple programmable chasing patterns.
- Sequential ON/OFF operations.
- Adjustable pattern speed.
- Custom lighting sequences.

### 3. Home Automation
- Scheduled switching of AC lighting.
- Automatic control of multiple electrical loads.
- Sensor-based switching.
- Centralized control of multiple AC channels.

### 4. Multi-Channel AC Load Controller
- Independent switching of AC loads.
- Automated switching sequences.
- Timed operation of compatible electrical devices.
- Coordinated operation of multiple channels.

### 5. Industrial and Laboratory Automation
- Demonstration of multi-channel AC switching.
- Automated control of suitable resistive loads.
- Timing and sequencing experiments.
- Microcontroller-based AC control systems.

### 6. Temperature-Based Control
With an additional temperature sensor, the controller could be extended to operate compatible AC loads based on temperature thresholds.

### 7. Automatic Day/Night Lighting
An LDR sensor can be added to detect ambient light and automatically control lighting channels.

**Application limitations:** These are potential applications, not all verified capabilities of the current prototype. Load compatibility, TRIAC current ratings, thermal management, switching behavior, and electrical protection must be evaluated for each application. This design is not intended for arbitrary motors, inductive loads, or safety-critical equipment without further engineering.

## Control and Expansion

Potential control additions:

| Feature | Purpose |
|---|---|
| Potentiometer | Adjust switching speed and timing |
| Push Buttons | Change patterns and control channels |
| LDR | Automatic day/night operation |
| Temperature Sensor | Temperature-based switching |
| Zero-Cross Detector | AC waveform synchronization |
| Display | Show operating mode and channel status |

## Future Improvements

- Advanced zero-cross synchronized switching.
- Phase-angle AC power control with suitable gate-driver design.
- Brightness control for compatible dimmable AC lighting.
- Wi-Fi-based control using ESP32.
- Web-based monitoring and configuration.
- Real-time clock for scheduled operations.
- EEPROM-based configuration storage.
- Current and temperature monitoring.
- Custom PCB design and enclosure.

## Safety Precautions

**WARNING: This project involves potentially lethal AC mains voltage (230–243 V AC).**

- Never touch the circuit while connected to mains.
- Use appropriate fuses and overcurrent protection.
- Maintain adequate creepage and clearance distances.
- Provide proper electrical isolation between low-voltage and mains circuits.
- Use a suitably rated enclosure and terminals.
- Ensure adequate TRIAC thermal management.
- Verify component ratings and circuit operation before connecting loads.
- Perform mains testing only with appropriate equipment and qualified supervision.

A zero-cross detector does not itself provide galvanic isolation unless its circuit is specifically designed to do so.

## Project Status

Hardware prototype under development. Firmware and additional features will be updated as the project progresses.

## License

This project is intended for educational and experimental purposes. License details will be added when the repository is published.
