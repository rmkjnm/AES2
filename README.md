# AES2 - LTspice Circuit Design & Simulations

This repository contains a collection of LTspice schematics, custom symbols, 
and component libraries for the AES2 course/project.

## 🚀 Featured Project
**Project LED Driver and Photodiode with AGC**
* File: `project-leddriverandphotodiode_with_agc.asc`
* Description: Implementation of an LED driver paired with a photodiode 
receiver featuring Automatic Gain Control.

---

## 🔬 Experiments List

| Experiment | Filename | Description |
| :--- | :--- | :--- |
| **Exp 1** | `Experiment1.asc` / `Exp1.asc` | Initial introductory circuits 
and setups. |
| **Exp 2** | `Exp2.1.asc` | Bridge and secondary stage simulations. |
| **Exp 3** | `Exp3.asc` / `EXP3 HALLSENSOR.asc` | Hall Effect sensor 
integration and testing. |
| **Exp 4** | `Exp4.asc` | Signal conditioning circuits. |
| **Exp 5** | `Exp5 actual values.asc` | Finalized component value testing. |
| **Week 2** | `24F1100140_Week 2.asc` | Weekly lab submission for Week 2. |
| **Week 6** | `AESLABWEEK6.asc` | Lab simulations for Week 6. |

---

## 🛰️ Sensor & Specialized Simulations
* **IR PWM Transmitter:** `IR_PWM_Transmitter.asc`
* **Class D LED Amplifier:** `ClassD_LED_Amplifier_Design.asc`
* **Sensors with AD8031:** `SENSORS1WITHAD8031.asc` (Low-power Op-Amp 
simulation)
* **SR Latch:** `SR_Latch.asc` (Digital logic implementation)

---

## 📦 Required Libraries & Models
To run these simulations, the following Vishay and manufacturer libraries are 
included in this repository:
* `VISHAY_LTSPICE_RTD_PTS_MC.lib`
* `VISHAY_LTSPICE_Therm_MC.lib`
* `Vishay_LTspice_tfpt_MC.lib`
* `UniversalOpamps2.sub`

> **Note:** Ensure all `.lib` and `.asy` files remain in the same directory 
as the `.asc` files for the simulations to run correctly without path errors.

---
*Created by mnjkmr - 2026*
