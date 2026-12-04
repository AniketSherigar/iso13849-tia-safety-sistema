# Safety in Industrial Automation (EN ISO 13849, PROFIsafe & SISTEMA)

![Siemens](https://img.shields.io/badge/Safety%20PLC-SIMATIC%20S7--1516F%20%7C%20ET%20200SP-009999) ![PROFIsafe](https://img.shields.io/badge/Protocol-PROFINET%20%7C%20PROFIsafe-blue) ![Standard](https://img.shields.io/badge/Standard-EN%20ISO%2013849--1%2F2-orange) ![SISTEMA](https://img.shields.io/badge/Tool-IFA%20SISTEMA%20%7C%20TIA%20Safety-green)

> Comprehensive engineering documentation of three **Safety in Industrial Automation** laboratory modules completed at **Hochschule Darmstadt (M.Sc. Electrical Engineering)**. The labs cover **fail-safe PLC hardware configuration & custom safety logic** on a **SIMATIC S7-1516F + ET 200SP (PROFIsafe)** rack, **certified TIA Portal Safety Function Blocks** (`TWO_H_EN`, `SFDOOR`, `FDBACK`, `ACK_GL`) on a **two-hand control station** and **mechanical press model**, and **quantitative EN ISO 13849-1 Performance Level (PL / PFH) verification** across four industrial safety circuits using **IFA SISTEMA**.

*(Note: All PLC programs, fault-injection tests, and SISTEMA evaluations were executed on licensed university laboratory stations. This repository documents the complete hardware/PROFIsafe configurations, safety architectures, testing methodologies, and EN ISO 13849 reliability analyses.)*

---

## Lab Overview

| Module | Hardware / Tooling | Core Engineering Scope |
| :--- | :--- | :--- |
| **Lab 1: Programming a Safety System** | SIMATIC S7-1516F, ET 200SP (`IM 155-6 PN/2 HF`), `F-DI 8x24VDC HF`, `F-DQ 4x24VDC/2A PM HF`, `F-AI 4xU 0..10V HF`, S7-PLCSIM | Hardware & PROFIsafe setup, 1oo1 vs. 1oo2 hardware discrepancy analysis (120 ms), custom reusable Type III two-hand control (250 ms) without TIA safety FBs, manual passivation reintegration, and safe analog motor-speed monitoring |
| **Lab 2: TIA Portal Safety Functions** | SIMATIC S7-1516F, ET 200SP, Two-Hand Control + Redundant Contactors, Köster Mechanical Press Model (`SI-SP 25.001`) | Certified safety FBs (`TWO_H_EN`, `FDBACK`, `SFDOOR`, `ACK_GL`), empirical contactor feedback-time measurement, standard (`OB1`) ↔ safety (`OB123`) interfacing, and press guard interlocking |
| **Lab 3: EN ISO 13849 Evaluation** | IFA SISTEMA, Manufacturer Libraries (Siemens, Pilz, Eaton, SICK) | Quantitative risk-graph `PLr` derivation, safety block diagrams, `MTTFd` / `B10d` / `DCavg` / CCF modeling, and `PL ≥ PLr` verification across Categories 1, 2, 3, and 4 |

---

## Lab 1: Fail-Safe Hardware Configuration & Custom Safety Logic

### Hardware & PROFIsafe Architecture
Configured a distributed fail-safe automation rack linking a **SIMATIC S7-1516F-3 PN/DP** (`SIA_PLC_1`) over PROFINET / PROFIsafe to an **ET 200SP** Distributed I/O station (`SIA_IO_device_1`) driving a two-hand control panel (with integrated dual-NC E-stop), a foot switch, and two parallel redundant contactors.

```mermaid
flowchart LR
    Sensors["Safety Inputs<br/>Two-Hand (2× NO/NC)<br/>E-Stop (2× NC)<br/>Foot Switch (NO/NC)"] -->|24V Internal VSx<br/>Short-Circuit Test| FDI["ET 200SP F-DI<br/>8x24VDC HF<br/>F-Dest: 65534"]
    FDI <-->|PROFINET / PROFIsafe<br/>192.168.1.25 ↔ 192.168.1.24| PLC["SIMATIC S7-1516F<br/>SIA_PLC_1<br/>F-Source: 2500<br/>FOB_RTG1: 50 ms"]
    PLC <-->|PROFIsafe| FDQ["ET 200SP F-DQ<br/>4x24VDC/2A PM HF<br/>F-Dest: 65533"]
    FDQ -->|Ch 0 P0 / M0<br/>Dark & Light Test| Act["Redundant Contactors<br/>K1 & K2 in Parallel"]
```

### Hardware & PROFIsafe Parameterization

| Device / Module | Configuration Details |
| :--- | :--- |
| **SIA_PLC_1 (CPU 1516F-3 PN/DP)** | Detected online via PN/IE; `[X1]` `192.168.1.24`, `[X2]` moved to separate subnet; F-activation enabled; Central F-source address = `2500`; F-runtime group cycle = `50 ms` (Warn `60 ms`, Max `70 ms`) |
| **SIA_IO_device_1 (IM 155-6 PN/2 HF)** | PROFINET IP `192.168.1.25`, Firmware `V4.2`, assigned to `SIA_PLC_1`; each I/O module configured on its own light BaseUnit (`6ES7 193-6BP00-0DA0`) potential group |
| **F-DI 8x24VDC HF (V2.0)** | PROFIsafe F-dest = `65534`; channel-wise passivation & manual reintegration; internal sensor supplies (`VS0–VS7`) with short-circuit test enabled on active channels; unused channels deactivated |
| **F-DQ 4x24VDC/2A PM HF (V2.0)** | PROFIsafe F-dest = `65533`; channel-wise passivation; Ch 0 (`P0`/`M0`) driving both contactor coils in parallel; light test & wire-break diagnostics enabled |

### Implemented Safety Programs & Verification
All user blocks were designed as **library-conformant, reusable Function Blocks** (no global addressing or hardcoded literals inside FBs) called from `Main_Safety_RTG1`, without using TIA Portal's built-in Safety Functions library:

1. **1oo1 Baseline Logic & Passivation Reintegration:** Evaluated all 8 F-DI channels individually (`1oo1`) to energize the contactors only when both two-hand buttons and the foot switch are pressed and the E-stop is unactuated. Implemented manual reintegration via the last standard DI mapped to `ACK_REI` in both F-I/O DBs.
2. **Hardware 1oo2 Discrepancy Analysis (`120 ms`):** Reconfigured the two-hand button channel pairs (`0/4`, `1/5`) to `1oo2 non-equivalent` and the E-stop pair (`2/6`) to `1oo2 equivalent` with `120 ms` discrepancy time, `Supply value 0` on error, and reintegration without Test-0 requirement. Verified that the F-DI delivers consolidated safe values on the lower channel addresses.
3. **Custom Type III Two-Hand Synchronous Logic (`250 ms`):** Built a reusable FB enforcing synchronous actuation of both two-hand buttons within `250 ms` (stricter than the `500 ms` EN 574 Type III limit) together with the foot switch and E-stop release, preventing defeat by pre-holding one button.
4. **Safe Analog Motor Speed Monitoring (S7-PLCSIM):** Added an `F-AI 4xU 0..10V HF` (`6ES7 136-6AB00-0CA1`) configured to `1oo2` on channels `0,2` simulating a `0–10 V` resolver (`0–1500 rpm`) with a `0–1300 rpm` safe operating window:
   * **Increment-based monitoring:** Evaluated raw `INT` A/D increments directly (avoiding `WORD` IEC-check issues) to trip the contactor outside `0–1300 rpm`.
   * **Physical RPM scaling (`SCALE`):** Converted positive increments (`0–27648`) to RPM via the safety `SCALE` block, tripped outside `0–1300 rpm`, and exported the live RPM value to a standard global DB for HMI display.
5. **Black-Box, White-Box & Fault-Injection Testing:** Executed structured test plans covering normal sequences, wire-break simulation (unplugging sensor cables), short-circuit faults, F-module diagnostics (`Online & Diagnostics -> Channel diagnostics`), and manual reintegration.

---

## Lab 2: Certified TIA Portal Safety Functions & Mechanical Press Control

### Part 1 — Two-Hand Control with Certified Safety FBs & Contactor Feedback
Re-implemented the two-hand + foot-switch + redundant contactor station using TIA Portal's certified **STEP 7 Safety** function blocks (called from `OB34` / `OB123`):

* **`TWO_H_EN` (EN 574):** Monitored synchronous actuation of both pushbuttons (`DISCTIME = T#500ms`) gated by the acknowledged E-stop status connected to `ENABLE` (not `EN`).
* **`FDBACK` (Contactor Readback):** Wired the positively driven NC mirror contacts of both contactors in series to a standard DI (since readback is diagnostic, not fail-safe) and connected it to `FEEDBACK` alongside `QBAD_O_00` on `QBAD_FIO`, ensuring both main NO contacts are open before startup and close within the feedback window.
* **`ACK_GL`:** Replaced manual per-DB `ACK_REI` assignments with global reintegration of all passivated F-I/O modules.
* **Empirical Contactor Feedback-Time Measurement:** Reduced both the `OB123` F-runtime cycle time and the `FDB_TIME` constant iteratively until feedback errors triggered, determining the real mechanical switching delay of the lab contactors.

### Part 2 — Mechanical Press Safety System (`Köster SI-SP 25.001`)
Wired and programmed a full safety system for a physical press model featuring a dual-NC E-stop (`S1`), dual-NC protective guard door switches (`B2`, `B3`), an `OFF/ON` operating selector (`S4`), an `Acknowledge` pushbutton, and dual parallel contactors (`Q1`) with series NC mirror-contact feedback.

```mermaid
flowchart LR
    OB1["Standard OB1<br/>Selector S4 (OFF/ON)"] -->|Global DB: switch_on| FDB["FDBACK<br/>FDB_TIME = 1 s<br/>Mirror Contact FB"]
    Door["Door Switches B2 & B3<br/>(F-DI + QBAD_IN1/2)"] --> SFDOOR["SFDOOR<br/>OPEN_NEC = 1<br/>ACK_NEC = 1"]
    EStop["E-Stop S1<br/>(F-DI 1oo2 Equiv)"] --> SafetyAND["Safety Circuit<br/>Interlock + Latch"]
    SFDOOR --> SafetyAND
    SafetyAND --> FDB
    Ack["Acknowledge Button<br/>(Standard DI)"] --> SFDOOR
    Ack --> SafetyAND
    Ack --> FDB
    Ack --> ACKGL["ACK_GL<br/>F-I/O Reintegration"]
    FDB -->|Q| Press["F-DQ Ch 0 → Q1<br/>Redundant Press Contactors"]
```

* **Standard ↔ Safety Coexistence:** Implemented `OB1` to copy the `OFF/ON` switch state into a non-safety global DB (`switch_on`), consumed inside the `40 ms` cyclic `OB123` safety program.
* **Protective Door Interlocking (`SFDOOR`):** Configured `OPEN_NEC = 1` and `ACK_NEC = 1` with channel value-status signals (`QBAD_IN1`, `QBAD_IN2`). On PLC startup, after a fault, or after cycling `OFF → ON`, the guard door must be **fully opened and closed** before `Acknowledge` enables the press—verifying both door switches are functional and preventing automatic restart.
* **Contactor Monitoring (`FDBACK`, `FDB_TIME = T#1s`):** Verified immediate shutdown and latched fault (`ERROR = 1`) on simulated contactor welding or feedback failure, requiring explicit `Acknowledge` recovery.

---

## Lab 3: EN ISO 13849-1 Safety Evaluation Using IFA SISTEMA

Evaluated four industrial safety circuits by deriving **Required Performance Levels (`PLr`)** from the EN ISO 13849-1 risk graph (`S`, `F`, `P`), constructing safety-related block diagrams, extracting `B10d` / `MTTFd` / `PFH` values from manufacturer datasheets (Siemens, Pilz, Eaton, SICK) and Table C.1, and computing overall **PL** and **PFH** in **IFA SISTEMA**.

| Circuit / Safety Function | Risk Graph → `PLr` | Architecture & Subsystems | Key Components & Reliability Modeling |
| :--- | :---: | :--- | :--- |
| **1. Start/Stop with E-Stop** (STO, Stop Cat. 0) | `PLr c` (given) | **Category 1** (single channel, well-tried components) | E-Stop `S1` (IEC 60947-5-1 direct opening → fault exclusion) + Contactor `Q1` (nominal load `B10d = 1.3M`, `2/day × 365 d`). `DCavg` and CCF not applicable in Cat. 1. |
| **2. Tested Light Barriers** (STO via cascading beams) | `S1, F1, P2` → **`PLr b`** | **Category 2** (Light barriers `F1–F3` + `K2` functional path; Standard PLC `K3` + diode `R2` test path) + **Category 1** (`Q1`) | `F1–F3` (`MTTFd` 176 yr Tx / 231 yr Rx, `DC = 60%`), `K2` (small-load `B10d = 20M`, doubled `nop` from pre-start testing, `DC = 99%`), `K3` (`50 yr`), `Q1` (`240 d × 16 h`, `180 s` cycle). Evaluated SRASW V-model compliance & test-to-demand ratio (`100:1`). |
| **3. Safely Limited Speed (SLS)** (Inching Mode, guard open) | `S2, F1, P2` → **`PLr d`** | **Category 3 / 4** (4 subsystems: Sensor/Actuator + `EM138 F-DI` + `IM151-7 F-CPU` + `EM138 F-DO`) | Guard switches `B1` (typical `B10d`) & `B2` (SICK `i10-RA213`), dual encoders `G1`/`G2` (`MTTFd = 50 yr`, shaft-break fault exclusion), Inverter `T1` (`100 yr`), Eaton `DILM15` contactor `Q1` (`1/day`). Cross-checking yields `DCavg = 99%` (High) + CCF measures (separation, FMEA, EMC, overvoltage). |
| **4. Two-Hand Control Type III C** (Mechanical Press, EN 574) | Very high risk (`S2, F2, P2`) → **`PLr e`** | **Category 4** (2 subsystems: Pilz `PNOZ s6` logic unit + dual-channel `S1`/`S2` + `K2`/`K3` actuator path) | Eaton `M22-DP-Y` / `M22-AK11` pushbuttons (NO+NC plausibility check, `DC = 99%`), Pilz `PNOZ s6` (manufacturer `PFH`), Siemens Sirius `3RT10` contactors `K2`/`K3` (`B10d = B10 / %dangerous`, series mirror-contact readback, `240 d × 8 h`, `120 s` cycle). |

---

## Results & Key Learnings

* **Hardware vs. Software Diagnostics in Fail-Safe PLCs:** Offloading `1oo2` switch comparison to the `ET 200SP F-DI` module (`120 ms` discrepancy window + internal `VSx` short-circuit pulse tests) detects cross-circuits and stuck contacts directly at the I/O layer, while software blocks (`TWO_H_EN`, `SFDOOR`, `FDBACK`) enforce process-level timing, startup door-check sequences, and mechanical contactor health.
* **Passivation, Value Status (`QBAD`), & Safe Reintegration:** Connecting channel `QBAD` signals into `SFDOOR` and `FDBACK` prevents false feedback errors or unnecessary full-door cycles during F-I/O passivation, while `ACK_GL` cleanly restores passivated channels only after the physical fault is cleared.
* **Positive-Driven Mirror Contacts & Redundancy:** Driving two contactors in parallel from one fail-safe `P/M` output while reading back their series-wired NC mirror contacts on a *standard* DI achieves Category 3/4 actuator fault detection (welded contact detection) without needing a fail-safe feedback input.
* **EN ISO 13849-1 / SISTEMA Architecture Trade-Offs:** Quantifying `PFH` across Categories 1–4 demonstrated why single-channel Cat. 1 caps at `PL c`, how Cat. 2 relies strictly on test rate exceeding demand rate (`≥ 100:1`) plus standard-PLC SRASW discipline, and why achieving `PL d`/`PL e` requires dual-channel redundancy, high `DCavg` (`99%`), verified CCF score (`≥ 65` points), and documented fault exclusions.

---

## Repository Structure

```text
├── LICENSE
└── README.md      # Complete PROFIsafe hardware setup, TIA Safety architectures & EN ISO 13849 SISTEMA analyses
```

---

## Reference Tools & Standards
* **Hardware & PLC Engineering:** Siemens SIMATIC S7-1516F-3 PN/DP, ET 200SP (`IM 155-6 PN/2 HF`, `F-DI 8x24VDC HF`, `F-DQ 4x24VDC/2A PM HF`, `F-AI 4xU 0..10V HF`), TIA Portal STEP 7 Safety Advanced, S7-PLCSIM, Köster Press Model (`SI-SP 25.001`).
* **Functional Safety Evaluation:** IFA SISTEMA, EN ISO 13849-1 / 13849-2, EN 574 (Two-Hand Control), IEC 61800-5-2 (STO / SLS), IEC 60947-4-1 / 60947-5-1 (Direct Opening & Mirror Contacts).

```bash
git clone [https://github.com/](https://github.com/)AniketSherigar/iso13849-tia-safety-sistema.git
```
