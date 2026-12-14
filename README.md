# Design of a Two-Stage CMOS Operational Amplifier

## Overview

This repository contains the design, simulation, and verification of a **Miller-compensated two-stage CMOS operational amplifier** with a **PMOS input differential pair**, designed and simulated in **Cadence Virtuoso**. 

The amplifier meets every target specification at a 1.8 V supply driving a 10 pF load, using only **197 µW** of power. The repository covers hand-calculated sizing, DC operating point, AC response, slew rate, pole-zero locations, and input-referred noise, with simulated results compared against the analytical predictions.

## Target Specifications

| Parameter | Specification |
| --- | --- |
| DC open-loop gain (A<sub>DC</sub>) | ≥ 60 dB |
| Gain-bandwidth product (GBW) | ≤ 1 MHz |
| Phase margin (PM) | ≥ 60° |
| Slew rate (SR) | ≈ 5 V/µs |
| Load capacitance (C<sub>L</sub>) | 10 pF |
| Supply voltage (V<sub>DD</sub>) | 1.8 V |

## Results at a Glance

| Parameter | Target | Simulated | Met? |
| --- | --- | --- | --- |
| DC open-loop gain | ≥ 60 dB | **69.55 dB** | ✅ |
| GBW | ≤ 1 MHz | **0.974 MHz** | ✅ |
| Phase margin | ≥ 60° | **85.6°** | ✅ |
| Slew rate | ≈ 5 V/µs | **4.92 V/µs** (rise), **5.04 V/µs** (fall) | ✅ |
| Load capacitance | 10 pF | 10 pF | ✅ |
| Supply voltage | 1.8 V | 1.8 V | ✅ |
| Power consumption | (report) | **197.2 µW** (I<sub>DD</sub> = 109.6 µA) | Reported |

## Architecture

* **Stage 1:** PMOS differential pair (M1, M2) with an NMOS current-mirror load (M3, M4) and a PMOS tail current source (M5).
* **Stage 2:** NMOS common-source amplifier (M6) with a PMOS current-source load (M7).
* **Compensation:** Miller capacitor C<sub>c</sub> in series with a nulling resistor R<sub>z</sub>, connected from the stage-1 output to the amplifier output.
* **Biasing:** A reference current I<sub>ref</sub> = 8 µA flows in a diode-connected PMOS (M<sub>bias</sub>) and is mirrored to M5 (tail) and M7 (second-stage load).

**Why a PMOS input pair?** The very small g<sub>m1</sub> needed for GBW ≤ 1 MHz gives an input-pair W/L of only about 0.3, which is close to minimum size for a PMOS pair. An NMOS pair would need W/L below 0.15.

**Model parameters:** µ<sub>n</sub>C<sub>ox</sub> = 170 µA/V², µ<sub>p</sub>C<sub>ox</sub> = 60 µA/V², |V<sub>TH</sub>| = 0.45 V, λ<sub>n</sub> = 0.04 V⁻¹, λ<sub>p</sub> = 0.05 V⁻¹, all L = 1 µm.

![Schematic](images/fig1_schematic.png)

*Schematic of the two-stage opamp with W/L, C<sub>c</sub>, R<sub>z</sub>, I<sub>ref</sub> and C<sub>L</sub> labelled.*

![Test bench](images/fig2_testbench.png)

*Test benches used for DC/AC (a) and transient slew-rate (b) analysis.*

## Design Methodology

### Design equations

| Quantity | Equation |
| --- | --- |
| Slew rate | SR = I<sub>5</sub> / C<sub>c</sub> |
| Gain-bandwidth | GBW = g<sub>m1</sub> / (2π C<sub>c</sub>) |
| Phase margin | C<sub>c</sub> ≥ 0.22 C<sub>L</sub>; p<sub>2</sub> ≈ g<sub>m6</sub> / C<sub>L</sub> ≥ 2.2 × GBW |
| RHP zero | z = g<sub>m6</sub> / C<sub>c</sub>; nulling resistor R<sub>z</sub> = 1 / g<sub>m6</sub> |
| DC gain | A<sub>DC</sub> = [g<sub>m1</sub> / (g<sub>ds2</sub> + g<sub>ds4</sub>)] · [g<sub>m6</sub> / (g<sub>ds6</sub> + g<sub>ds7</sub>)] |
| Sizing | W/L = g<sub>m</sub>² / (2 µC<sub>ox</sub> I<sub>D</sub>) = 2 I<sub>D</sub> / (µC<sub>ox</sub> V<sub>OV</sub>²) |

### Step-by-step calculations

**1. Compensation capacitor.**
For about 60° of phase margin, Cc should be at least 0.22·CL = 2.2 pF. I took a bit more margin, Cc = 0.29·CL = **2.9 pF**.

**2. Tail current from slew rate.**
I5 = SR × Cc = 5 V/µs × 2.9 pF = 14.5 µA.
When the input pair is driven hard, M5 starts drifting toward triode and the tail current drops, so I made the tail about 13% bigger. Mirror ratio gives I5 = 8 µA × 25/12, which came out at about **16.3 µA** in simulation.

**3. Input transconductance from GBW.**
gm1 = 2π × 1 MHz × 2.9 pF = **18.2 µS**

**4. Input pair M1, M2.**
Each side carries ID1 = I5/2 ≈ 8.2 µA.
(W/L)1 = gm1² / (2·µpCox·ID1) = (18.2 µ)² / (2 × 60 µ × 8.2 µ) = 0.337
So M1, M2 = **0.32 µm / 1 µm**, with VOV1 = 2·ID1/gm1 ≈ 0.9 V.

**5. Mirror load M3, M4.**
Chose VOV3 = 0.2 V (VGS3 = 0.65 V).
(W/L)3 = 2·ID / (µnCox·VOV²) = (2 × 8.2 µ) / (170 µ × 0.04) = 2.41
So M3, M4 = **2.5 µm / 1 µm**.

**6. Second stage M6, M7 and bias.**
Slew limit of stage 2: I7 ≥ SR·(Cc + CL) = 5 V/µs × 12.9 pF = 64.5 µA.
For systematic offset cancellation, M6 must mirror M4, so I6 = I7 = 10 × ID4 ≈ 82 µA and (W/L)6 = 10 × (W/L)4 = **25/1**.
gm6 = 2·I6/VOV6 = 2 × 82 µ / 0.2 = 820 µS, which is about 45× gm1 and pushes p2 well past GBW.
For M5, M7 and Mbias I used VOV = 0.15 V. Mbias: (W/L) = 2 × 8 µ / (60 µ × 0.15²) = 11.9, so **12/1**. M5 = **25/1**, M7 = **126/1**.

**7. Nulling resistor.**
Rz = 1/gm6 = 1 / 820 µS = **1.2 kΩ**

**8. Checking the hand numbers.**
- Gain: A1 = 18.2 µ / ((0.05 + 0.04) × 8.2 µ) = 24.7 and A2 = 820 µ / ((0.04 + 0.05) × 82 µ) = 111, so ADC = 24.7 × 111 ≈ 2740, about **68.8 dB**
- GBW = gm1/(2π·Cc) = **1.0 MHz**
- p2 = gm6/(2π·CL) = 13.05 MHz, so PM ≈ 90° − tan⁻¹(1.0/13.05) ≈ **85.6°**
- Power = 1.8 V × (8 + 16.4 + 82) µA ≈ **192 µW**

> **Key design constraint:** With SR and GBW fixed, the input-pair overdrive is forced to V<sub>OV1</sub> = SR / (2π · GBW) ≈ 0.8 V or more. That leaves only about 0.1 V of headroom for the tail source and mirror at V<sub>DD</sub> = 1.8 V, and limits the input common-mode range to roughly 0 to 0.3 V.

## Transistor Sizing and Bias Currents

Values below are the simulated DC operating-point results (r<sub>o</sub> = 1/g<sub>ds</sub>).

| Device | Function | W / L | I<sub>D</sub> | V<sub>OV</sub> | g<sub>m</sub> | r<sub>o</sub> |
| --- | --- | --- | --- | --- | --- | --- |
| M1, M2 | Input differential pair (PMOS) | 0.32 µm / 1 µm | 8.17 µA | 0.901 V | 18.1 µS | 2.56 MΩ |
| M3, M4 | Mirror load (NMOS) | 2.5 µm / 1 µm | 8.17 µA | 0.194 V | 84.4 µS | 3.14 MΩ |
| M5 | Tail current source (PMOS) | 25 µm / 1 µm | 16.34 µA | 0.147 V | 222.5 µS | 1.24 MΩ |
| M6 | Second-stage CS amplifier (NMOS) | 25 µm / 1 µm | 85.2 µA | 0.197 V | 866.4 µS | 304 kΩ |
| M7 | Second-stage current source (PMOS) | 126 µm / 1 µm | 85.2 µA | 0.147 V | 1160 µS | 245 kΩ |
| M<sub>bias</sub> | Bias generation (PMOS diode) | 12 µm / 1 µm | 8.00 µA | 0.147 V | 108.9 µS | 2.57 MΩ |

| Passive / Bias | Value |
| --- | --- |
| C<sub>c</sub> | 2.9 pF |
| R<sub>z</sub> | 1.2 kΩ |
| I<sub>ref</sub> | 8 µA |
| C<sub>L</sub> | 10 pF |

## DC Operating Point and Power

| Device | \|V<sub>GS</sub>\| (V) | \|V<sub>DS</sub>\| (V) | \|V<sub>OV</sub>\| (V) | I<sub>D</sub> (µA) | Region |
| --- | --- | --- | --- | --- | --- |
| M1 | 1.351 | 0.958 | 0.901 | 8.17 | Saturation |
| M2 | 1.351 | 0.955 | 0.901 | 8.17 | Saturation |
| M3 | 0.644 | 0.644 | 0.194 | 8.17 | Saturation |
| M4 | 0.644 | 0.647 | 0.194 | 8.17 | Saturation |
| M5 | 0.597 | 0.199 | 0.147 | 16.34 | Saturation |
| M6 | 0.647 | 0.900 | 0.197 | 85.24 | Saturation |
| M7 | 0.597 | 0.900 | 0.147 | 85.24 | Saturation |

<img width="840" height="611" alt="two_op_amp_vtc" src="https://github.com/user-attachments/assets/32edd35c-5e39-4c59-b4dd-babf976ced04" />


All devices operate in saturation (|V<sub>DS</sub>| > |V<sub>OV</sub>|); M5 has the smallest margin (0.199 V vs 0.147 V). Node n1 (0.647 V) sits within 3 mV of V<sub>GS3</sub> and I<sub>6</sub> = I<sub>7</sub>, so the systematic input-referred offset is only about 0.12 mV.

**Total supply current:** I<sub>DD</sub> = 8.0 µA (I<sub>ref</sub>) + 16.3 µA (tail) + 85.2 µA (second stage) = **109.6 µA**

**Power:** P = V<sub>DD</sub> × I<sub>DD</sub> = 1.8 V × 109.6 µA = **197.2 µW**

## AC Analysis

The test bench closes a DC-only feedback loop (1 GH inductor plus a 0.65 V level shift) so the output settles at 0.9 V, while a 1 F capacitor holds the inverting input at AC ground. This gives the true open-loop response around a correctly biased operating point.

<img width="840" height="611" alt="two_op_amp_db vs frequency" src="https://github.com/user-attachments/assets/d217854c-346c-4752-88aa-b9cd1458152c" />




| Parameter | Calculated | Simulated |
| --- | --- | --- |
| DC gain | 2740 V/V = 68.8 dB | 3000 V/V = **69.55 dB** |
| GBW | 1.00 MHz | **0.974 MHz** |
| Phase margin | ≈ 85.6° | **85.6°** (gain margin 45.2 dB at 49.6 MHz) |
| Dominant pole p<sub>1</sub> | ≈ 365 Hz | 324 Hz (−3 dB); 325 Hz from pole-zero analysis |

Simulation agrees with hand calculation to within about 1 dB (gain), 3% (GBW) and 12% (p<sub>1</sub>). The gain difference arises because the hand estimate uses g<sub>ds</sub> = λ·I<sub>D</sub>, while the simulator uses the operating-point g<sub>ds</sub>.

**Effect of R<sub>z</sub>:** Setting R<sub>z</sub> → 0 leaves GBW unchanged but drops phase margin to 84.3° and gain margin to 32.4 dB, confirming that R<sub>z</sub> moves the zero out of the right half-plane.

## Transient Analysis (Slew Rate)

The test bench is open-loop with C<sub>L</sub> = 10 pF and a differential pulse of ±1.2 V (10 ns rise/fall). A unity-gain buffer cannot be overdriven enough, since the PMOS input range is only about 0 to 0.3 V.



| Parameter | Calculation | Value |
| --- | --- | --- |
| SR+ | (1.614 V − 1.082 V) / (1.165 µs − 1.057 µs) | **4.92 V/µs** |
| SR− | (0.200 V − 0.714 V) / (1.153 µs − 1.051 µs) | **−5.04 V/µs** |
| Theoretical I<sub>5</sub> / C<sub>c</sub> | 16.34 µA / 2.9 pF | 5.6 V/µs |

Slopes are measured between 20% and 80% of the output swing. The measured SR sits about 10% below I<sub>5</sub>/C<sub>c</sub> because M5 is pushed toward triode under full input overdrive, reducing the delivered tail current. The second-stage limit, I<sub>7</sub> / (C<sub>c</sub> + C<sub>L</sub>) = 6.6 V/µs, is higher, so the first stage limits slew rate.

## Pole-Zero Locations and Input-Referred Noise

| Parameter | Value |
| --- | --- |
| Dominant pole p<sub>1</sub> | −2.04 × 10³ rad/s (325 Hz) |
| Second pole p<sub>2</sub> | −7.32 × 10⁷ rad/s (11.6 MHz); third pole p<sub>3</sub> at 18.7 MHz |
| Zero | LHP zero at −9.65 × 10⁷ rad/s (15.4 MHz); nearest RHP zero at 218 MHz, far above GBW |
| Input-referred noise at 1 kHz | 285 nV/√Hz (thermal floor ≈ 83 nV/√Hz) |
| Integrated noise (1 Hz to 1 MHz) | 91.4 µV<sub>rms</sub> |

Without device capacitances, the analysis gives p<sub>2</sub> = 13.9 MHz and an LHP zero near 1.2 GHz, matching the hand formulas. Gate and overlap capacitances pull p<sub>2</sub> down to 11.6 MHz and the zero down to 15.4 MHz. The flicker-noise coefficient is a model parameter set for a ~10 kHz 1/f corner, so the 1/f portion is indicative only.

<img width="840" height="626" alt="two_op_amp_phase vs frequency" src="https://github.com/user-attachments/assets/25d8f840-2eac-40b9-823d-8555c147d6dd" />




## Conclusion

The two-stage Miller-compensated opamp meets all specifications in simulation: 69.55 dB gain, 0.974 MHz GBW, 85.6° phase margin, and about 5 V/µs slew rate into 10 pF at 1.8 V, for 197 µW.

Gain, GBW and slew rate trade directly against power and phase margin. GBW = g<sub>m1</sub>/(2πC<sub>c</sub>) and SR = I<sub>5</sub>/C<sub>c</sub> fix the input-pair overdrive near 0.9 V, which costs input common-mode range and headroom. The large second-stage current (85 µA, about 45 × g<sub>m1</sub>) pushes p<sub>2</sub> beyond ten times GBW and accounts for most of the power.

## Tools and Technology

* Cadence Virtuoso (schematic entry and simulation)

## Repository Structure

```
├── README.md
├── images/          # Schematic, test benches, and simulation plots
└── report/          # Full project report (PDF)
```

## Author

**Rohith**, B.Tech ECE, VIT-AP University
