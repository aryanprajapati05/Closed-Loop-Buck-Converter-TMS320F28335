# Closed-Loop Buck Converter Using TMS320F28335 DSP

## Project Overview

This project presents the design and simulation of a Closed-Loop DC-DC Buck Converter using PSIM, SimCoder, and the Texas Instruments TMS320F28335 DSP.

The objective was to regulate a constant 5 V output voltage despite variations in input voltage and load conditions using a PI-based feedback control system.

The converter employs ADC-based voltage sensing, digital PI control, and PWM duty-cycle adjustment to achieve accurate voltage regulation.

---

## Project Objectives

- Design a Buck Converter for 24V to 5V conversion.
- Implement closed-loop voltage regulation.
- Generate PWM using TMS320F28335 DSP.
- Sense output voltage using ADC feedback.
- Maintain a stable output voltage under varying load conditions.
- Validate controller performance through simulation.

---

## System Specifications

| Parameter | Value |
|------------|--------|
| Input Voltage (Vin) | 24 V |
| Output Voltage (Vo) | 5 V |
| Output Power | 100 W |
| Output Current | 20 A |
| Switching Frequency | 20 kHz |
| Controller | PI Controller |
| DSP | TMS320F28335 |
| Software | PSIM + SimCoder |

---

# Design Calculations

## 1. Duty Cycle Calculation

For an ideal Buck Converter:

D = Vo / Vin

D = 5 / 24

D = 0.2083

Therefore,

**Duty Cycle = 20.83%**

---

## 2. Load Resistance Calculation

R = Vo² / Po

R = 5² / 100

R = 25 / 100

R = 0.25 Ω

Therefore,

**Load Resistance = 0.25 Ω**

---

## 3. Inductor Design

Formula:

L = ((Vin − Vo) × D) / (ΔIL × fs)

Where:

- Vin = 24 V
- Vo = 5 V
- D = 0.2083
- fs = 20 kHz
- Inductor Current Ripple = 20%

Output Current:

Io = Po / Vo

Io = 100 / 5

Io = 20 A

Current Ripple:

ΔIL = 20% × 20

ΔIL = 4 A

Substituting values:

L = ((24 − 5) × 0.2083) / (4 × 20000)

L = 3.9577 / 80000

L = 0.000049 H

L = 0.049 mH

Therefore,

**Inductor Value = 0.049 mH**

---

## 4. Capacitor Design

Formula:

C = ΔIL / (8 × fs × ΔVo)

Where:

- ΔIL = 4 A
- fs = 20 kHz
- Voltage Ripple = 5%

Voltage Ripple:

ΔVo = 5% × 5

ΔVo = 0.25 V

Substituting values:

C = 4 / (8 × 20000 × 0.25)

C = 4 / 40000

C = 0.0001 F

C = 100 µF

Selected Value:

C ≈ 101 µF

Therefore,

**Capacitor Value = 101 µF**

---

# Open-Loop Buck Converter

Initially, the Buck Converter was simulated in open-loop mode using a fixed duty cycle.

### Observations

- Output voltage was approximately 5 V at nominal operating conditions.
- Output voltage changed when:
  - Input voltage changed.
  - Load resistance changed.

Therefore, a feedback controller was required.

---

# Closed-Loop Control Implementation

The converter was converted into a closed-loop system using the TMS320F28335 DSP.

Control Flow:

Output Voltage

↓

Voltage Sensor

↓

ADC (TMS320F28335)

↓

Error Calculation

↓

PI Controller

↓

PWM Generator

↓

MOSFET Gate Drive

↓

Buck Converter

↓

Output Voltage

---

# ADC Feedback Scaling

The ADC of TMS320F28335 accepts voltages between:

0 V to 3 V

Initially, ADC saturation warnings occurred because the sensed voltage exceeded the ADC limit.

To solve this issue, voltage scaling was introduced.

### Voltage Sensor Gain

Gain = 0.1

Therefore:

Feedback Voltage = 0.1 × Output Voltage

For:

Output Voltage = 5 V

Feedback Voltage = 0.5 V

Therefore:

Reference Voltage = 0.5 V

This successfully removed ADC saturation.

---

# PI Controller Design

The PI Controller calculates the error:

Error = Vref − Vfeedback

The controller continuously adjusts PWM duty cycle to maintain the desired output voltage.

### Controller Parameters

| Parameter | Value |
|------------|--------|
| Kp | 0.5 |
| Ki | 50 |
| Sampling Frequency | 20 kHz |
| Lower Limit | 0 |
| Upper Limit | 1 |

---

# PWM Configuration

| Parameter | Value |
|------------|--------|
| PWM Module | TMS320F28335 PWM |
| Frequency | 20 kHz |
| Output Mode | PWM-A |
| Carrier Wave | Triangular |
| Simulation Mode | Switching Mode |

---

# Simulation Results

## Steady-State Output

| Parameter | Value |
|------------|--------|
| Output Voltage | 5.004 V |
| Output Current | ≈ 10 A |
| Steady-State Error | ≈ 0 % |

The controller successfully regulated the output voltage at approximately 5 V.

---

## Load Regulation Test

Load resistance was varied from the nominal value.

Results showed that the controller maintained the output voltage close to 5 V despite load variations.

This demonstrates effective load regulation.

---

## Line Regulation Test

Input voltage was varied around the nominal value.

The controller automatically adjusted the PWM duty cycle and maintained the output voltage close to 5 V.

This demonstrates effective line regulation.

---

# Key Features

- Closed-loop voltage regulation
- PI-based control implementation
- ADC feedback using TMS320F28335 DSP
- PWM duty-cycle control
- Load regulation testing
- Line regulation testing
- PSIM simulation
- SimCoder implementation

---

# Skills Demonstrated

- Power Electronics
- Control Systems
- Digital Control
- DSP Programming Concepts
- PWM Generation
- ADC Interfacing
- PI Controller Tuning
- PSIM Simulation
- SimCoder Workflow

---

# Future Improvements

- Hardware implementation using TMS320F28335 DSP.
- Current-mode control.
- Adaptive PI tuning.
- Efficiency optimization.
- Hardware-in-the-loop testing.
- AI-assisted controller tuning.

---

# Software Used

- PSIM
- SimCoder
- TMS320F28335 DSP Library

---

# Author

**Aryan Prajapati**  
B.Tech Electrical Engineering  
Maulana Azad National Institute of Technology (MANIT), Bhopal
