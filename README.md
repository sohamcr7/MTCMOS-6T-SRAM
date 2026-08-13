# MTCMOS-Based 6T SRAM

## An Energy-Efficient MTCMOS-Based 6T SRAM Design for Leakage Power Reduction Under Supply Voltage Scaling

### 📌 Overview

This project presents the design and simulation of an MTCMOS-based 6T SRAM cell for reducing standby leakage power.

A conventional 6T SRAM cell is compared with the proposed MTCMOS-based SRAM design under different supply voltages.

The proposed design uses high-threshold voltage PMOS and NMOS sleep transistors to implement power gating and reduce leakage current during standby operation.

---

## 🎯 Objectives

- Design a conventional 6T SRAM cell.
- Implement MTCMOS-based power gating.
- Reduce standby leakage power.
- Verify Hold, Read, and Write operations.
- Analyze the effect of supply-voltage scaling.
- Compare conventional CMOS and MTCMOS SRAM in terms of:
  - Read Power
  - Write Power
  - Read Delay
  - Write Delay
  - Power Delay Product (PDP)

---

## 🧠 Technology and Tools

| Category | Details |
|---|---|
| Technology | 250 nm CMOS |
| EDA Tool | Tanner EDA |
| Schematic Design | S-Edit |
| Circuit Simulation | T-Spice |
| Waveform Analysis | W-Edit |
| Memory Cell | 6T SRAM |
| Low-Power Technique | MTCMOS |
| Supply Voltages | 3 V, 2 V, 1 V |

---

## 🏗️ SRAM Architecture

### Conventional 6T SRAM

The conventional SRAM cell consists of six MOS transistors:

- 2 PMOS pull-up transistors
- 2 NMOS pull-down transistors
- 2 NMOS access transistors

The cell stores one bit using two cross-coupled CMOS inverters.

### Proposed MTCMOS 6T SRAM

The proposed design retains the conventional 6T SRAM storage core and adds:

- High-Vth PMOS header sleep transistor
- High-Vth NMOS footer sleep transistor

These sleep transistors provide power gating to reduce standby leakage.

---

## ⚡ MTCMOS Working Principle

### Active Mode

During active operation, the PMOS header and NMOS footer are ON.

The SRAM receives the required supply and ground connections and performs normal Hold, Read, and Write operations.

### Sleep Mode

During standby operation, the sleep transistors are turned OFF.

This cuts the power path and significantly reduces leakage current.

---

## 🔬 Experimental Methodology

The experimental procedure consists of the following steps:

1. Design the conventional 6T SRAM using Tanner S-Edit.
2. Verify Hold, Read, and Write operations.
3. Add high-Vth PMOS header and NMOS footer sleep transistors.
4. Simulate the proposed MTCMOS SRAM using T-Spice.
5. Verify functional operation.
6. Perform simulations at 3 V, 2 V, and 1 V.
7. Measure power and delay from the simulated waveforms.
8. Calculate the Power Delay Product (PDP).
9. Compare conventional CMOS and MTCMOS results.

---

## 📊 Performance Parameters

The following parameters are analyzed:

- Read Power
- Write Power
- Read Delay
- Write Delay
- Power Delay Product (PDP)

### Leakage Power

\[
P_{leakage} = I_{leak} \times V_{DD}
\]

### Dynamic Power

\[
P_{dynamic} = \alpha C_L V_{DD}^{2} f
\]

### Power Delay Product

\[
PDP = P_{avg} \times t_{delay}
\]

---

## 🖥️ Simulation

### Conventional 6T SRAM

![Conventional 6T SRAM](Conventional_6T%20SRAM.png)

### Proposed MTCMOS 6T SRAM

![MTCMOS 6T SRAM](MTCMOS_6TSRAM.png)

### Simulation Waveform

![Simulation Waveform](WAVEFORM.png)

---

## 📈 Results

The proposed MTCMOS design was compared with conventional CMOS SRAM at supply voltages of 3 V, 2 V, and 1 V.

The simulation results demonstrated significant power reduction in the MTCMOS-based design while maintaining correct SRAM functionality.

The proposed design also showed improved overall energy efficiency, although the addition of sleep transistors introduces some delay overhead.

Detailed results are provided in the project documentation.

---

## 💡 Key Contribution

The project demonstrates the application of MTCMOS power gating to a conventional 6T SRAM without modifying the basic SRAM storage core.

The work compares conventional CMOS and MTCMOS SRAM across multiple supply voltages and evaluates power, delay, and Power Delay Product.

---

## 🔮 Future Scope

Possible future improvements include:

- Migration to smaller technology nodes.
- FinFET-based SRAM implementation.
- Larger SRAM arrays.
- Optimization of sleep transistor sizing.
- Further reduction of delay overhead.
- Investigation of advanced SRAM architectures.

---

## 📚 Project Documents

- [Project Presentation](Project_Presentation.pptx)
- [Project Report](final_project_ECE_G21.docx)
- [Research Paper](ICCE2026-paper_G21_Final.docx)

---

## 👥 Project Information

**Project Type:** Final Year B.tech Project  
**Domain:** VLSI / Low-Power CMOS Design  
**Team Size:** 4  
**Technology:** 250 nm CMOS  
**Tools:** Tanner EDA, S-Edit, T-Spice, W-Edit

---

## 👨‍💻 Team

This project was developed as a Final Year B.tech project by a team of four students from the Electronics and Communication Engineering department.

---

## 📖 References

Research papers and technical references used in the project are documented in the project report and research paper included in this repository.
