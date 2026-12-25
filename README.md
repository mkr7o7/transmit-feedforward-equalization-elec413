# Transmit-Side Feedforward Equalization: ELEC 413/6071 Lab 3

![Simulator](https://img.shields.io/badge/simulator-Cadence%20Spectre-blue)
![Process](https://img.shields.io/badge/process-TSMC%2045%20nm-green)
![Data rate](https://img.shields.io/badge/data%20rate-2%20Gb%2Fs-lightgrey)
![Equalizer](https://img.shields.io/badge/equalizer-1--tap%20TX%20FFE-lightgrey)
![Eye improvement](https://img.shields.io/badge/eye%20opening-%2B52%25-brightgreen)

Lab 3 for **ELEC 413/6071, Mixed-Signal VLSI for Wireline Communication Systems**, Concordia University, Montréal, QC, Canada, November 2026. Author: **Mohit Kumar**.

A complete 2 Gb/s transmitter with one-tap transmit-side feedforward equalization (FFE) drives a measured four-port backplane channel. Everything is designed in Cadence Virtuoso with the TSMC 45 nm kit (VDD = 1 V) and simulated with Spectre.

Headline: the channel loses 11.5 dB at the 1 GHz Nyquist frequency. The un-equalized transmitter leaves a **109.7 mV** vertical eye opening. With the FFE tap at **α = 0.30**, the vertical eye opening rises to **166.6 mV**, a **52%** improvement at unchanged peak-to-peak output amplitude. The tap weight extracted from the measured pulse response is **α₀ = 0.35–0.37**, so the sweep optimum lands where the pulse measurement predicts. All results are simulation.

- Full 18-page lab report: [`report/Lab_3_Transmit_Side_Feedforward_Equalization_Mohit_Kumar.pdf`](report/Lab_3_Transmit_Side_Feedforward_Equalization_Mohit_Kumar.pdf)

![FFE architecture](figures/fig18_ffe_architecture.jpg)

*Fig. 18 from the report: both CML drivers share one 50 Ω load pair. The tap path is crossed before the tap driver, which gives the subtraction in y[n] = d[n] − α d[n−1].*

## Result

| Case | Vertical eye opening (VEO) | Eye width | Full swing / open fraction |
|---|---|---|---|
| Ideal 500 mVpp source, channel only (baseline) | 110.4 mV | 328 ps | 410 mVpp / 27% |
| CML driver, eye at line input | 430.7 mV | ≈ 490 ps | 500 mVpp / 86% |
| CML driver, eye at line output | 101.7 mV | 310 ps | ≈ 380 mVpp / 27% |
| Full un-equalized chain (PRBS → DFF → pre-driver → driver) | 109.7 mV | 342.1 ps | not reported |
| Full chain with FFE, α = 0.30 | **166.6 mV** | not reported | same output amplitude |

- At α = 0.30 the eye markers are +92.17 mV and −74.39 mV, giving VEO = 92.17 + 74.39 = **166.6 mV**, up from 109.7 mV (+52%).
- The un-equalized baseline keeps only 27% of its full swing open. A long run of identical bits settles to ±205 mV, while an isolated bit barely clears ±50 mV. That dependence on the previous pattern is the intersymbol interference the FFE removes.
- The report gives numerical VEO only for the un-equalized reference and the optimum. For α = 0.20, 0.36 and 0.45 it reports the shape of the eye, not a measured number; the table below keeps that distinction.
- All eye heights and widths come from Cadence Spectre transient simulations. No hardware was built or measured; the channel itself is a measured S-parameter model.

![Channel insertion loss](figures/fig3_channel_insertion_loss.jpg)

*Fig. 3 from the report: differential insertion loss of the three cascaded channel segments. Nyquist for 2 Gb/s is 1 GHz, where the loss is 11.5 dB. The ripple above 2 GHz comes from reflections between the three segments and sits above the Nyquist band.*

![Un-equalized eye at the receiver](figures/fig17_unequalized_eye.jpg)

*Fig. 17 from the report: eye at the receiver for the complete un-equalized chain. The markers give VEO = 109.7 mV and an eye width of 342.1 ps out of a 500 ps unit interval.*

![Equalized eye at alpha = 0.30](figures/fig22_equalized_eye_alpha030.jpg)

*Fig. 22 from the report: eye at α = 0.30, the sweep optimum. Markers at +92.17 mV and −74.39 mV give VEO = 166.6 mV, a 52% improvement over the un-equalized chain at the same output amplitude.*

### Channel and baseline eye

- **Channel model:** a four-port S-parameter file with 1,496 points from 50 MHz to 15 GHz and 50 Ω reference. A single nport instance carries one differential segment, so three instances make the three cascaded segments.
- **Port order:** at the lowest measured frequency, |S21| = 0.936 and |S43| = 0.939 while the other off-diagonal terms stay below 0.071. Near-end coupling |S31| = 0.070 is an order of magnitude above far-end |S41| = 0.006, which puts ports 1 and 3 at the transmit end and 2 and 4 at the receive end. The cascade is wired p2 → p1 and p4 → p3.
- **Baseline:** an ideal 500 mVpp differential source drives the channel. The receiver sees a full swing of ±205 mV (410 mVpp), VEO = 110.4 mV (55.393 + 55.0 mV), eye width = 328 ps (540 − 212 ps), and 172 ps of data-dependent jitter.

### CML driver

- The driver sees the 50 Ω load resistor in parallel with the 50 Ω terminated line, so Reff = 25 Ω. A 500 mVpp differential output means ±250 mV single-ended and an ideal tail current of 10 mA. The output swings between 750 mV and 1000 mV around an 875 mV common mode.
- Full current steering in the square-law model requires A = gm·Reff ≥ √2. The Lab 1 current density (4.4 µA/µm, weak inversion) would need about 1140 µm per side and roughly 710 fF of gate capacitance, so the driver runs at higher current density instead.
- At 12 fingers × 10 µm (120 µm total), the operating point gives gm/ID = 12.37 V⁻¹, gm = 61.9 mS, vdsat = 81.77 mV and cgg = 92.94 fF.
- Finite output resistance showed up as 232.7 mV single-ended swing instead of 250 mV at 10 mA, which implies Reff,meas = 23.27 Ω and ro ≈ 336 Ω. The tail current was raised to 10.75 mA to restore 500 mVpp. With the real channel connected the differential output is 502 mVpp.
- Both receiver 50 Ω terminations return to VDD rather than ground, so at DC the common mode settles at 1.0 V − 5.375 mA × 25 Ω = 875 mV at both ends. Returning them to ground would collapse the common mode and push the driver devices toward triode.

### Pre-driver and delay line

- **Pre-driver:** 1 mA tail, 250 Ω loads, input pair 2 × 6 µm. It delivers 490 mVpp around an 875 mV output common mode (997.56 mV high, 752.44 mV low). The driver presents 93 fF, giving τ = 24 ps and f3dB ≈ 6.6 GHz, and the pre-driver presents only 6.4 fF to the DFF.
- **Delay line:** two DFFs clocked at 2 GHz with 230 ps pulse widths and 20 ps edges, with the data delayed 250 ps so each clock edge lands mid-bit. Both DFFs reach the full ±310 mV even on isolated bits; transitions occur only at clock edges. The settled chain levels are PRBS 150.0 mV, DFF1 303.2 mV, DFF2 299.7 mV, pre-driver 243.9 mV and driver 251.3 mV, against targets of 150, 310, 310, 245 and 250 mV.

### FFE tap and sweep

The equalizer realizes y[n] = d[n] − α d[n−1]. A second pre-driver and a scaled copy of the CML driver (`cml_driver_tap`) take DFF2's output. Their drains join the main driver at the same 50 Ω load pair, so the two differential pairs add currents into the load. Crossing the tap inputs gives the minus sign.

The pulse response was measured on the un-equalized chain with a single 500 ps bit every 20 ns:

- Steady level M1 = −205.46 mV
- Cursor M2 = +37.87 mV, so h0 = 243.3 mV
- First post-cursor M3 = −116.07 mV, so h1 = 89.4 mV
- Raw α₀ = h1 / h0 = 0.367. The M3 marker sits at 484 ps rather than 500 ps; correcting to one full bit gives α₀ ≈ 0.35. The report quotes **α₀ = 0.35–0.37**.

To keep peak-to-peak output amplitude fixed, both tail currents scale by 1/(1 + α) and the tap fingers scale by α, rounded to integers.

| α | idrv | itap | nfdrv | nftap | VEO | Observation |
|---|---|---|---|---|---|---|
| 0 | 10.75 mA | none | 12 | none | 109.7 mV | un-equalized reference |
| 0.20 | 8.96 mA | 1.79 mA | 10 | 2 | smaller than 0.30 (not reported) | under-equalized, levels still smeared |
| 0.30 | 8.27 mA | 2.48 mA | 9 | 3 | **166.6 mV** | optimum, rails tight and single-valued |
| 0.36 | 7.90 mA | 2.85 mA | 9 | 3 | slightly below 0.30 (not reported) | slightly past the optimum |
| 0.45 | 7.41 mA | 3.34 mA | 8 | 4 | clearly below 0.30 (not reported) | over-equalized, rails split |

Note on the α = 0.45 row: the report's Table 10 prints `3.34 mA` for itap while α × idrv is 3.33 mA; the table above follows the report as printed. The optimum at α = 0.30 is the only equalized point with a reported VEO.

## Limitations

- The transmitter is a Cadence Virtuoso/Spectre simulation in the TSMC 45 nm kit. There is no layout, no extracted parasitic netlist, no fabricated chip and no hardware measurement of the transmitter.
- The channel is a measured four-port backplane S-parameter model. It captures the measured channel, not the package or test board of a built transmitter.
- The α sweep optimizes one tap weight at 2 Gb/s. The report does not show corners, temperature sweeps, supply variation or sensitivity to tap-weight error.
- The baseline eye in Section 1.3 uses an ideal source. The 101.7 mV and 109.7 mV numbers come from the transistor-level driver and full chain.
- The full report is the submitted lab report, unchanged. It includes the course cover page and student ID.

This repository holds the full report and four figures extracted from it. Cadence, Spectre, SKILL and Verilog-A sources are not included, and no licensed PDK or model files are redistributed here.

## Citation

```text
M. Kumar, "Lab 3: Transmit-Side Feedforward Equalization,"
ELEC 413/6071 Mixed-Signal VLSI for Wireline Communication Systems,
Concordia University, Montréal, QC, Canada, November 2026.
```
