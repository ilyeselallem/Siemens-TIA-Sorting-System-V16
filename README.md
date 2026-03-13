# 🏗️ Automated Industrial Sorting System (Digital Twin)
**Platform:** Siemens TIA Portal V16 | **Language:** SCL (Structured Text) | **Simulation:** Factory I/O

## Project Overview
This project is a professional-grade industrial automation solution for a 3-way sorting station. It utilizes a **Digital Twin** approach to validate PLC logic and HMI functionality before physical commissioning.

### Key Features
*   **Modular Software Architecture:** Separated logic into Master Control (Safety/Operator), Sorter Logic (Process), and Output Mapping (Hardware).
*   **SCL State Machine:** Advanced sorting logic using Structured Control Language for high/low box detection and routing.
*   **Safety & Error Handling:** 
    *   **NC Emergency Stop:** Hard-wired safety logic for immediate machine shutdown.
    *   **Controlled Cycle Stop:** Graceful process termination that finishes the current task before idling.
*   **Integrated HMI (WinCC):** Real-time monitoring of machine states (Idle, Evaluating, Routing), digital piece counting.

##  Tech Stack
*   **PLC:** Siemens S7-1200 (CPU 1214C)
*   **HMI:** KTP700 Basic Panel (WinCC)
*   **Programming:** TIA Portal V16 (SCL, LAD)
*   **Simulation:** S7-PLCSIM & Factory I/O (Sorting Station)


## 💡 Engineering Highlights
The core of this project is the **Decoupled Control System**. By separating the Master Control from the Sorter Logic, the system remains robust. If a "Stop" is requested, the `Siemens-TIA-Sorting-System-V16_Local/Src/FB_Sorter_Auto.scl` completes its current cycle (routing the box) before returning to a safe IDLE state, preventing mechanical jams and product damage.

