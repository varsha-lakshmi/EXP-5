# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | VARSHA S| **Reg. No.:** |212225040482 |
|---|---|---|---|
| **Date:** |2/12/26 | **Batch / Section:** |26OD2200 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation



<img width="1280" height="751" alt="WhatsApp Image 2026-12-02 at 10 09 22 PM" src="https://github.com/user-attachments/assets/e1ebd37c-df01-4399-87ea-53a2b4bc47a4" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation


<img width="1280" height="756" alt="WhatsApp Image 2026-12-02 at 10 10 03 PM" src="https://github.com/user-attachments/assets/6366d135-0a23-451d-bd99-3ef8fc2e3b18" />




**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation


<img width="1600" height="899" alt="WhatsApp Image 2026-12-01 at 9 04 40 PM" src="https://github.com/user-attachments/assets/bc48a58d-e8ae-4aae-b978-5d8ed5448dc0" />




**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation



<img width="1600" height="899" alt="WhatsApp Image 2026-12-01 at 9 04 40 PM" src="https://github.com/user-attachments/assets/97c5835c-0f94-4df9-a6fd-d27f2f74b1c4" />



**Figure 4:** Proteus simulation – load regulation

## TABULATION


### A. LINE REGULATION



<img width="1280" height="677" alt="WhatsApp Image 2026-12-02 at 10 11 58 PM" src="https://github.com/user-attachments/assets/44fdeb6b-52df-42a8-8194-db574302c9db" />



### B. Load regulation



<img width="1280" height="621" alt="WhatsApp Image 2026-12-02 at 10 12 17 PM" src="https://github.com/user-attachments/assets/4f886c59-2741-4eaa-a6f3-d9c3cd49d67f" />




## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)


<img width="1280" height="648" alt="WhatsApp Image 2026-12-02 at 10 13 56 PM" src="https://github.com/user-attachments/assets/104df9d9-8c2d-4b96-8ca9-10c79a5cf918" />



**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)


<img width="1280" height="544" alt="WhatsApp Image 2026-12-02 at 10 14 13 PM" src="https://github.com/user-attachments/assets/e4b7f24d-89f8-478f-a16e-ca7843ca5984" />




**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
