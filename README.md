
---

# Analysis of MOSFET and CMOS Inverter Simulations (Sky130)

This repository contains a collection of `ngspice` simulation results for characterizing fundamental MOSFET devices and a standard CMOS inverter using the Sky130 PDK. The analyses explore the static and dynamic behavior of these devices, focusing on how key design parameters like device sizing ($W/L$), supply voltage ($V_{DD}$), and gate voltage ($V_{GS}$) impact performance.

---

## Core Concepts

Before diving into the simulations, here are the two fundamental components being analyzed.

### 1. The MOSFET

The **Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET)** is the building block of modern digital circuits. It acts as a voltage-controlled switch.
* **NMOS:** Conducts when the Gate voltage ($V_{GS}$) is **HIGH** (greater than the threshold voltage, $V_{th}$).
* **PMOS:** Conducts when the Gate voltage ($V_{GS}$) is **LOW** (more negative than its $V_{th}$).

MOSFETs have three main regions of operation:
1.  **Cut-off:** $V_{GS} < V_{th}$. The transistor is **OFF**.
2.  **Linear (Triode):** $V_{GS} > V_{th}$ and $V_{DS} < (V_{GS} - V_{th})$. The transistor acts like a voltage-controlled resistor.
3.  **Saturation:** $V_{GS} > V_{th}$ and $V_{DS} \ge (V_{GS} - V_{th})$. The current $I_D$ becomes (ideally) independent of $V_{DS}$ and is controlled by $V_{GS}$. This is the primary region for digital switching.

### 2. The CMOS Inverter

The CMOS (Complementary MOS) inverter is the simplest logic gate. It consists of one PMOS transistor (the "pull-up" network) and one NMOS transistor (the "pull-down" network).


* **Input HIGH ($V_{in} = V_{DD}$):** NMOS is **ON**, PMOS is **OFF**. $V_{out}$ is pulled to Ground ($0V$).
* **Input LOW ($V_{in} = 0V$):** NMOS is **OFF**, PMOS is **ON**. $V_{out}$ is pulled to $V_{DD}$.

In a steady state, one transistor is always off, meaning **no static current** flows from $V_{DD}$ to Ground.

---

## Simulation Analysis and Observations

Here is a breakdown of the simulation results and the key trends they demonstrate.

### 1. MOSFET I-V Characteristics ($I_D$ vs. $V_{DS}$)

This is the fundamental "fingerprint" of the transistor, plotting drain current ($I_D$) versus drain-to-source voltage ($V_{DS}$) for several different, fixed $V_{GS}$ values.

**Simulation 1:** `day1_nfet_Idvds_L2_W5.spice` (Long Channel)


<img width="1564" height="934" alt="Screenshot 2025-10-15 005221" src="https://github.com/user-attachments/assets/7558f10b-d5e9-4c05-a314-cf3b174f7ae0" />


**Simulation 2:** `day2_nfet_Idvds_L015_W039.spice` (Short Channel)


<img width="1441" height="890" alt="Screenshot 2025-10-15 104409" src="https://github.com/user-attachments/assets/f877f041-4e9b-4613-bae5-aba30988ce3b" />


**Key Observations & Trends:**
* **Operating Regions:** Both plots clearly show the **linear region** (where $I_D$ rises with $V_{DS}$) and the **saturation region** (where $I_D$ flattens).
* **Gate Control:** Each curve corresponds to a different $V_{GS}$. As $V_{GS}$ increases, the drive current $I_D$ increases, showing how the gate controls the channel.
* **Device Sizing ($W/L$):** The maximum current a transistor can source or sink is proportional to its $W/L$ ratio. The two plots show devices with similar $W/L$ ratios ($2.5$ and $2.6$, respectively) but vastly different channel lengths.
* **Channel Length Modulation (CLM):** Notice in the "Short Channel" plot (Simulation 2), the curves in the saturation region are not flat—they have a positive slope. This effect is CLM, where $I_D$ still increases slightly with $V_{DS}$ even in saturation. This is much more prominent in short-channel devices ($L=0.15\mu m$) than in long-channel devices ($L=2\mu m$).

### 2. MOSFET $I_D$ vs. $V_{GS}$ Characteristic

This simulation plots the drain current ($I_D$) as a function of the gate-to-source voltage ($V_{GS}$) while keeping $V_{DS}$ constant (typically at $V_{DD}$).

**Simulation 3:** `day2_nfet_Idvgs_L015_W039.spice`


<img width="1440" height="892" alt="Screenshot 2025-10-15 104551" src="https://github.com/user-attachments/assets/8af80c6a-ea2e-44ab-af7c-bec98330c26c" />


**Key Observations & Trends:**
* **Threshold Voltage ($V_{th}$):** This plot is the standard method for determining the $V_{th}$. The transistor is in "cut-off" (leaking a tiny $I_{off}$ current) until $V_{GS}$ reaches the threshold voltage, at which point the current begins to increase exponentially (in subthreshold) and then quadratically (in saturation).
* **Turn-On:** From the graph, we can estimate the $V_{th}$ of this NMOS device to be around **$0.5V$**.

### 3. Inverter Voltage Transfer Characteristic (VTC)

This is the static "signature" of the inverter, plotting $V_{out}$ as $V_{in}$ is swept from $0$ to $V_{DD}$.

**Simulation 4:** `day5_inv_devicevariation_wp7_wn042.spice`


<img width="1366" height="864" alt="Screenshot 2025-10-18 163647" src="https://github.com/user-attachments/assets/4ed78b28-7c1c-41b9-92fc-9760ea7fca51" />


**Key Observations & Trends:**
* **High & Low Levels:** The plot shows a high output ($V_{OH} \approx V_{DD} = 1.8V$) when $V_{in}$ is low, and a low output ($V_{OL} \approx 0V$) when $V_{in}$ is high.
* **Transition Region:** The steep drop in the center is the switching transition region. The "sharpness" (gain) of this transition is critical for noise immunity.
* **Device Sizing ($W_p / W_n$):** The filename `wp7_wn042` indicates a $W_p/W_n$ ratio of $0.7 / 0.42 \approx 1.67$. This ratio is "skewed" to favor the NMOS (since $W_p$ isn't $\approx 2-3 \times W_n$). This will shift the switching threshold $V_M$.

### 4. VTC and Noise Margin ($NM_H, NM_L$) Calculation

The VTC is used to find the inverter's **Noise Margins**, which define how much noise the circuit can tolerate.

* $V_{IL}$: Maximum input voltage recognized as a "LOW".
* $V_{IH}$: Minimum input voltage recognized as a "HIGH".
* $V_M$: Switching threshold, where $V_{in} = V_{out}$.
* **Noise Margin Low ($NM_L$)**: $NM_L = V_{IL} - V_{OL}$
* **Noise Margin High ($NM_H$)**: $NM_H = V_{OH} - V_{IH}$

**Simulation 5:** `day3_inv_vtc_Wp084_Wn036.spice` (Finding $V_M$)

<img width="1354" height="911" alt="Screenshot 2025-10-16 002503" src="https://github.com/user-attachments/assets/bedff6b9-eed5-4ba3-be1b-cb97eeb14ebb" />


**Simulation 6:** `day4_inv_noisemargin_Wp1_Wn036.spice` (Finding $V_{IL}, V_{IH}$)

<img width="1423" height="894" alt="Screenshot 2025-10-17 172506" src="https://github.com/user-attachments/assets/d1455721-b75d-471d-a51b-a8bbe5be3202" />
<img width="1431" height="896" alt="Screenshot 2025-10-17 172523" src="https://github.com/user-attachments/assets/bf066b20-f01a-44e3-b60e-14cf708d72d8" />


**Key Observations & Trends:**
* **Switching Threshold ($V_M$):** Simulation 5 shows a zoomed-in plot to find $V_M$. The value is $\approx 876.8mV$. For a $V_{DD}$ of $1.8V$, the ideal symmetric $V_M$ is $900mV$. Since $V_M < V_{DD}/2$, it confirms the **pull-down (NMOS) network is slightly stronger** than the pull-up (PMOS) network for this sizing (`Wp/Wn = 0.84/0.36 = 2.33`).
* **Noise Margins:** Simulation 6 shows the cursors being used to find $V_{IL}$ (e.g., `x0 = 0.77...`) and $V_{IH}$ (e.g., `x0 = 0.98...`). These are the points where the VTC slope $dV_{out}/dV_{in} = -1$, and they are used directly in the formulas to calculate $NM_H$ and $NM_L$.

### 5. Inverter Transient Response (Rise & Fall Times)

This simulation measures the inverter's output voltage over time in response to a changing input, showing its *speed*.

**Simulation 7:** `day3_inv_tran_Wp084_Wn036.spice`

<img width="1358" height="888" alt="Screenshot 2025-10-16 002858" src="https://github.com/user-attachments/assets/7319584c-1fb6-4f72-a223-3fde85c85b6a" />

**Key Observations & Trends:**
* **Inversion:** The plot clearly shows the output (red) is the inverse of the input (blue).
* **Rise Time ($t_r$):** This is the time for $V_{out}$ to go from LOW to HIGH (10% to 90%). This action is controlled by the **PMOS transistor** turning on to charge the output capacitance.
* **Fall Time ($t_f$):** This is the time for $V_{out}$ to go from HIGH to LOW (90% to 10%). This is controlled by the **NMOS transistor** turning on to discharge the output capacitance.
* **Sizing Impact:** The $W_p/W_n$ ratio directly controls the *relative* values of $t_r$ and $t_f$. A larger $W_p$ speeds up the rise time, and a larger $W_n$ speeds up the fall time.

### 6. Impact of Supply Voltage ($V_{DD}$) on VTC

This simulation repeats the VTC analysis for several different supply voltages.

**Simulation 8:** `day5_inv_supplyvariation_Wp1_Wn036.spice`

<img width="1360" height="893" alt="Screenshot 2025-10-18 150835" src="https://github.com/user-attachments/assets/94cab412-1b1c-400a-b903-4e4835bf224e" />

**Key Observations & Trends:**
* **Reduced Logic Swing:** As $V_{DD}$ (the $V_{OH}$) decreases, the total logic swing ($V_{OH} - V_{OL}$) shrinks.
* **Degraded Noise Margins:** The transition region becomes less steep (lower gain) as $V_{DD}$ drops. This **reduces the noise margins** ($NM_H$ and $NM_L$), making the inverter more susceptible to noise.
* **Performance vs. Power:** This plot illustrates a key trade-off. Lower $V_{DD}$ drastically reduces power consumption ($P_{dyn} \propto V_{DD}^2$), but it also degrades speed (slower $t_r/t_f$) and noise immunity, as shown by the "softer" VTC.

-----------------

## Tabulated Results and Key Extractions

This section summarizes the key numerical parameters extracted from the `ngspice` simulation plots.

### Summary of Extracted Parameters

These values are extracted from the simulations using the $V_{DD}=1.8V$ supply.

| Parameter | Symbol | Value | Simulation Source |
| :--- | :--- | :--- | :--- |
| **MOSFET** | | | |
| NMOS Threshold Voltage | $V_{th,n}$ | $\approx 0.5 \text{ V}$ | `day2_nfet_Idvgs...` |
| **Inverter (Wp=0.84, Wn=0.36)** | | | `day3_inv_...` |
| Switching Threshold | $V_M$ | $\approx 0.877 \text{ V}$ | `day3_inv_vtc...` |
| Propagation Delay (Fall) | $t_{pHL}$ | $\approx 100 \text{ ps}$ | `day3_inv_tran...` |
| Propagation Delay (Rise) | $t_{pLH}$ | $\approx 100 \text{ ps}$ | `day3_inv_tran...` |
| **Inverter (Wp=1, Wn=0.36)** | | | `day4_inv_...` |
| Input Low Voltage | $V_{IL}$ | $\approx 0.77 \text{ V}$ | `day4_inv_noisemargin...` |
| Input High Voltage | $V_{IH}$ | $\approx 0.98 \text{ V}$ | `day4_inv_noisemargin...` |
| Noise Margin Low | $NM_L$ | $\mathbf{\approx 0.77 \text{ V}}$ | $V_{IL} - V_{OL}$ |
| Noise Margin High | $NM_H$ | $\mathbf{\approx 0.82 \text{ V}}$ | $V_{OH} - V_{IH}$ |

### Summary of Parameter Variation Effects

This table summarizes the *trends* observed when changing device sizing and supply voltage.

| Variation | Parameter Changed | Observed Effect(s) |
| :--- | :--- | :--- |
| **Device Sizing** | Decrease $W_p/W_n$ ratio (e.g., from `2.77` to `2.33` or `1.67`) | **Shifts $V_M$ to the left** (switching point decreases).This occurs because the NMOS (pull-down) becomes relatively stronger than the PMOS (pull-up). |
| **Device Sizing** | Set $W_p/W_n \approx 2.33$ | Achieves **symmetric propagation delays** ($t_{pHL} \approx t_{pLH} \approx 100\text{ps}$). |
| **Supply Voltage** | Decrease $V_{DD}$ (from 1.8V down to 0.8V) | **Decreases the switching point ($V_M$)**. **Significantly degrades (reduces) $NM_H$ and $NM_L$** as the VTC gain (steepness) softens. **Increases propagation delay** (not measured, but a known effect as drive current $I_D$ is reduced). |
