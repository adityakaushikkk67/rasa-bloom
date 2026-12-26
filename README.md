# RASA Bloom (Model 01)

A pocket-sized, screenless harmonic synthesizer combining real-time embedded DSP, contactless magnetic sensing, and an acoustic piezo tap chamber—housed in a minimalist aluminum and brushed brass enclosure.

> **Status:** Pre-build / Architecture Locked (Benchtop Phase 1 starting February 2027)

---

## Hardware Architecture

Bloom eliminates screens and menu-diving in favor of three tactile, continuous physical inputs:

| Subsystem | Component | Interface / Role |
| :--- | :--- | :--- |
| **MCU / DSP Engine** | ESP32-S3 DevKitC-1 (Dual-core 240 MHz) | Real-time polyphonic audio synthesis & sensor polling |
| **Audio DAC** | PCM5102A Stereo DAC | I2S digital-to-analog output (3.5 mm stereo jack) |
| **Flywheel Sensor** | AS5600 12-bit Magnetic Encoder | I2C contactless angle/velocity sensing for arpeggiator momentum |
| **Harmonic Control** | 45–60 mm Linear Slide Potentiometer (B10K) | ADC analog input for chord voicing / filter tension |
| **Acoustic Tap Chamber** | 27 mm Brass Piezo Disc + 1 MΩ bleed resistor + 1N4148 clamping diodes | Voltage-clamped ADC transient detection for velocity-sensitive percussion |
| **Visual Feedback** | 8× Warm Amber LEDs (diffused bar) | State, tempo, and tap-velocity indication |
| **Mechanical / Enclosure** | 6061 Aluminum shell, brushed brass flywheel & diaphragm, recessed 45–50 mm watch crystal (0.5 mm bezel lip) | CNC-milled final build (3D-printed PLA/PETG for Prototype 1) |

### Key Design Decisions
* **Zero AI in audio generation:** 100% deterministic C++ DSP synthesis driven directly by physical motion and human touch.
* **Analog input protection:** The piezo chamber uses a parallel `1 MΩ` bleed resistor and dual `1N4148` Schottky/switching clamp diodes to prevent high-voltage spikes from damaging the ESP32-S3 ADC pin.
* **Serviceable acoustic glass:** The rear watch crystal (mineral glass for Prototype 1; synthetic sapphire for final) is recessed `0.5 mm` below the retaining aluminum bezel lip and bolted with 4× M2 hex screws—eliminating table contact and glue.

---

## Planned Wiring (Phase 1 Breadboard)

```text
ESP32-S3
 ├── I2S (BCK, LRCK, DIN) ──► PCM5102A DAC ──► 3.5 mm Headphone Out
 ├── I2C (SDA, SCL)       ──► AS5600 Magnetic Encoder (Flywheel)
 ├── ADC1                 ──► B10K Linear Slide Potentiometer
 └── ADC2 (Clamped)       ──► 27 mm Piezo Disc + 1MΩ + 2× 1N4148 Diodes
