# Industrial-Diagnostic-Model-DEMO

This project is a preliminary demonstration platform for **self-evolving, edge-deployed multi-agent intelligence** in Prognostics and Health Management (PHM) of **Unmanned Surface Vehicle (USV) power and propulsion systems**, jointly developed by the _Intelligent Manufacturing & Quality Engineering Laboratory @ CityUHK_ and the _State Key Laboratory of Mechanical System and Vibration @ SJTU_[cite: 1, 3].

> **A Self-Evolving, Edge-Deployed Multi-Agent Intelligence Framework combining Large Language Models (LLMs) with Domain-Specific Expert Models for Autonomous Maritime Power & Propulsion PHM.**[cite: 1]

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python](https://img.shields.io/badge/Python-3.10%2B-green)](https://www.python.org/)
[![Model](https://img.shields.io/badge/LLM-Qwen2.5--14B--Int4-purple)](https://huggingface.co/Qwen)
[![Device](https://img.shields.io/badge/Edge-RTX%204090-orange)](https://www.nvidia.com/)

---

## Overview

**Roto-LLM-Agent** serves as the preliminary sensing and reasoning prototype for an onboard **USV Power & Propulsion PHM Multi-Agent Framework**, designed for **communication-denied, isolated maritime environments** (e.g., long-duration USV missions in ocean surveillance, hydrographic surveying, offshore infrastructure inspection, environmental monitoring, and coastal logistics)[cite: 1, 3].

By leveraging the **Function Calling** capabilities of quantized Large Language Models (Qwen 2.5-14B-Int4) alongside domain-specific signal processing and deep-learning expert models, this system acts as an onboard "Virtual Marine & Mechanical Engineer." It autonomously orchestrates specialized Python tools to extract noise-resilient features from non-stationary vibration signals—such as those from propulsion powertrains, gearboxes, pumps, and generators operating under variable speeds, variable loads, and strong fluid excitation—delivering traceable root-cause analysis and maintenance planning without relying on cloud resources[cite: 1, 2].

<img width="7384" height="3548" alt="封面" src="https://github.com/user-attachments/assets/ce22f967-dcad-402d-907f-e50530cf4dd1" />


---
## 🎥 Video Demonstration

Watch the preliminary prototype demonstration to see the Roto-LLM-Agent in action, featuring real-time signal monitoring, automated fault alerts, and conversational root-cause diagnostics[cite: 3].

[![Watch the video](https://img.youtube.com/vi/lgy9NbdRlBE/maxresdefault.jpg)](https://youtu.be/lgy9NbdRlBE)
*(Click the image above to view the demonstration on YouTube)*

## Key Features

The framework integrates collaborative cognitive and meta-orchestration agents (powered by the LLM) with specialized perception engines (a Multi-Task CNN/Transformer hybrid model and adaptive signal decomposition operators)[cite: 1, 2]. This architecture offers a comprehensive suite of diagnostic and prognostic capabilities through both graphical UI interactions and flexible natural language prompts[cite: 1, 3].

### 1. Active Signal Monitoring & Non-Stationary Data Inspection
Autonomous subsystem-level sensing agents continuously ingest and inspect high-frequency vibration streams in real time[cite: 2, 3]. In this mode, the agent autonomously navigates raw onboard sensor data files—such as sensor metadata and compressed signal formats (`.npz`)—to establish a noise-resilient operational baseline under variable speed and load regimes[cite: 2]. Furthermore, the active sensing strategy can dynamically adapt sampling rates to sea states, select optimal time-frequency decomposition operators, and trigger high-cost thermal or optical capture only when low-cost vibration anomalies emerge[cite: 2].

<img width="1230" height="640" alt="1 持续检测-1" src="https://github.com/user-attachments/assets/c2b4736c-7000-4158-9ab0-0e0d20955cd8" />


### 2. Automated Anomaly Detection & Detailed Fault Analysis
Upon detecting an incipient mechanical deviation, the system triggers an immediate visual alert on the monitoring interface and isolates the specific fault signature[cite: 1, 3]. The backend **Multi-Task CNN-Transformer Hybrid Model**, optimized to separate fault-sensitive components from strong background excitation, takes over to classify the anomaly[cite: 2]. In the current rotating machinery testbed, it simultaneously diagnoses faults across **Rotor (6 distinct classes)** and **Bearing (8 distinct classes)** components. The LLM then synthesizes these deep-learning predictions and uncertainty indicators into a highly detailed, readable diagnostic report, bridging the gap between raw numerical outputs and actionable engineering insights[cite: 2, 3].

<img width="1230" height="640" alt="2 故障细节展示-1" src="https://github.com/user-attachments/assets/461850ba-2dd5-49e2-97cd-f5691ff831dc" />


### 3. Interactive Cross-Subsystem Status Evaluation
Through the integrated left-panel UI, operators can request an immediate, high-level assessment of the propulsion and power machinery's current operating condition[cite: 1, 3]. Instead of manually reviewing sensor logs, clicking the "Fault Analysis" equivalent button prompts the reasoning agent to synthesize recent sensor configurations, working conditions, degradation trajectories, and expert model outputs[cite: 2]. The result is a concise, holistic evaluation of the system's overall health, effectively summarizing complex multimodal dataset structures into an intuitive status report[cite: 1, 2].

<img width="1230" height="640" alt="3 现状分析-1" src="https://github.com/user-attachments/assets/2f2a7e16-8a88-4d48-8d33-f1c2ca9bd8f1" />


### 4. Physics-Constrained Causal Root Cause Traceability
Going far beyond black-box classification labels, the cross-subsystem causal reasoning agent performs traceable, hallucination-free root-cause inference grounded in physical coupling mechanisms (electrical–thermal–mechanical interactions)[cite: 1, 2]. By clicking the traceability button, the agent fuses fault indicators and uncertainty estimates over a physics-constrained evidence graph to compute the highest-support causal path for co-occurring states (e.g., an *Inner Race Fault* combined with *Rotor Unbalance*)[cite: 2]. It infers the underlying physical mechanisms on a high-speed shaft—such as lubrication degradation, fatigue spalling, or installation misalignment—turning neural predictions into transparent, evidence-backed engineering explanations[cite: 2, 3].

<img width="1230" height="640" alt="4 现状溯源-1" src="https://github.com/user-attachments/assets/eed5a95c-8a88-49e2-88da-e8eefc65ac20" />


### 5. Conversational Fault Analysis & Evidence Provenance
Users are not restricted to predefined UI buttons; they can utilize the chat interface to query the system regarding specific historical anomalies and verify evidence provenance[cite: 2, 3]. By utilizing natural language prompts (e.g., *"Check what is inside the test metadata file for the most recent fault"*), the LLM utilizes Function Calling to dynamically invoke the required Python analysis tools. It retrieves the exact event logs and renders customized diagnostic analyses on the fly, allowing for deep-dive investigations into specific timestamps[cite: 3].

<img width="1230" height="640" alt="5 近况故障分析-1" src="https://github.com/user-attachments/assets/829894a0-3d27-4cdb-8706-bf7b28ca94e2" />


### 6. Conversational Maintenance Planning & Closed-Loop Self-Evolution
The capabilities of the "Virtual Marine & Mechanical Engineer" extend to formulating mission-dependent, physically viable maintenance plans[cite: 2]. Through the conversational interface, operators can ask the planning agent to propose multi-horizon maintenance strategies based on verified root causes—combining immediate **tactical at-sea operational adjustments** (e.g., load derating or speed redistribution) with prioritized **dockside inspection and replacement schedules**[cite: 2]. Furthermore, post-maintenance outcomes and scarce fault observations feed back into a closed-loop **meta-orchestration replay memory**, enabling few-shot adaptation and continual self-evolution of expert models across new operating conditions[cite: 2].

<img width="1230" height="640" alt="6 近况故障溯源-1" src="https://github.com/user-attachments/assets/46147954-14d6-4e34-a0b6-9fa364824442" />



*> **Note:** Features 5 and 6 illustrate the immense flexibility of the multi-agent LLM core. Because it operates via natural language orchestration and closed-loop meta-adaptation rather than hardcoded logic, users can freely prompt the system to execute custom engineering analyses while the framework continually adapts its sensing operators and expert backbones to evolving maritime conditions[cite: 1, 2].*
