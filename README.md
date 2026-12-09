# 🏙️ Smart Urban Community Microgrid for 200 Homes — Zénata Eco City

[![AutoCAD Electrical](https://img.shields.io/badge/AutoCAD%20Electrical-E51050?style=flat-square&logo=autodesk&logoColor=white)](#)
[![PVsyst](https://img.shields.io/badge/PVsyst-F59E0B?style=flat-square)](#)
[![HOMER Pro](https://img.shields.io/badge/HOMER%20Pro-2563EB?style=flat-square)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](#)

> **ENSET Mohammedia – Université Hassan II de Casablanca | Innovation Project**  
> **Defended:** June 15, 2026 · **Collaborator:** Ayoub JABRANE · **Supervisor:** Prof. Mohammed Kissaoui  
> **LinkedIn Showcase:** [View Project Post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7474218089987948544/)

---

## 📌 Context & Objectives

Developed as part of the **Electrical Engineering & Renewable Energy** engineering curriculum at **ENSET Mohammedia**, this innovation project addresses the design, sizing, simulation, and intelligent energy management of a **smart urban community microgrid** serving **200 residential homes** in **Zénata Eco City**.

**Core Objectives:**
- Foster **collective self-consumption** through a shared community photovoltaic power plant.
- Integrate **electric vehicles (EVs)** as flexible energy assets via **V2G (Vehicle-to-Grid)** and **G2V (Grid-to-Vehicle)** strategies.
- Develop an **Energy Management System (EMS)** to coordinate generation, loads, EVs, and grid exchange.
- Model a **Blockchain-based Peer-to-Peer (P2P) energy trading platform** enabling local energy exchange among community participants.
- Evaluate overall **energy performance and techno-economic viability**.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    PV["☀️ Community PV Plant<br/>(Sized in PVsyst & AutoCAD Electrical)"]
    EV["🚗 Electric Vehicles<br/>(V2G / G2V Bidirectional Charging)"]
    LOAD["🏘️ 200 Residential Homes<br/>(Community Electrical Load)"]
    GRID["⚡ Utility Distribution Grid<br/>(Backup & Import/Export)"]
    EMS["🧠 Energy Management System (EMS)<br/>(Python Simulation & Flow Dispatch)"]
    P2P["🔗 Blockchain P2P Trading Layer<br/>(Local Energy Market)"]

    PV --> EMS
    EV <--> EMS
    GRID <--> EMS
    EMS --> LOAD
    EMS <--> P2P
```

---

## 🛠️ Engineering Workflow & Technologies

| Tool / Technology | Role in the Project |
| :--- | :--- |
| **AutoCAD Electrical** | Electrical schematic design of the hybrid photovoltaic system and the AC/DC microgrid architecture (cabling, inverters, AC/DC protections, grounding system) |
| **PVsyst** | Solar resource assessment, modeling, and simulation of community photovoltaic energy production |
| **HOMER Pro** | Techno-economic optimization, system sizing, and profitability analysis of the microgrid |
| **Python** | Development of the **EMS simulator**, energy flow management algorithms, and **P2P energy market** modeling |

---

## ⚙️ Key Engineering Tasks Completed

1. **Smart Grid & Microgrid Study:** Architecture definition for urban residential energy communities.
2. **Solar Potential & Load Analysis:** Energy demand assessment for 200 residential units and local solar irradiation analysis.
3. **Community PV Plant Sizing & Electrical Design:** Sizing of PV arrays, inverters, power cables, AC/DC protection devices, and earthing/grounding systems.
4. **EV Integration (V2G & G2V):** Bidirectional charging/discharging strategies to support peak shaving and self-consumption.
5. **EMS & Blockchain P2P Simulation:** Software simulation of real-time power dispatch and peer-to-peer energy trading mechanisms.
6. **Techno-Economic Assessment:** Evaluation of grid dependence reduction and energy/economic performance.

---

## 🌱 Outcomes & Value

- Optimized **collective self-consumption** across the 200-home community.
- Reduced **dependency on the main utility grid**.
- Leveraged **electric vehicles (V2G/G2V)** as distributed storage/flexibility resources.
- Demonstrated a complete, multi-tool workflow combining **electrical CAD**, **PV/microgrid simulation**, and **Python-based EMS & P2P market modeling**.

---

## 📄 Repository Scope

This repository serves as the **technical documentation and portfolio case study** for the defended ENSET Mohammedia innovation project. Detailed project visuals and presentation slides are available on the [official LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7474218089987948544/).

---

## Author

**Hamza El-AOULA**  
Electrical Engineering & Renewable Energy Student — **ENSET Mohammedia, Université Hassan II de Casablanca**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hamza%20El--AOULA-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/hamza-el-aoula-b80025253/)
