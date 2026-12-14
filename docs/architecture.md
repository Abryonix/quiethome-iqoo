# QuietHome System Architecture

QuietHome is designed around a **mobile-first, hybrid AI architecture** that turns an everyday smartphone into an ambient home comfort and utility copilot without requiring dedicated IoT hub hardware.

## High-Level Data Flow

```text
[Phone Hardware & Inputs]
  ├── Ambient Light Sensor (lux / glare shifts)
  ├── Accelerometer & Motion (room occupancy / idle desk vs. sleep state)
  ├── Microphone (periodic local decibel/noise-floor sampling — no raw audio stored)
  └── Camera (on-demand scan of AC/thermostat displays or room airflow)
          │
          ▼
[On-Device Edge Layer (Privacy & Low Latency)]
  ├── Signal smoothing & threshold rules
  ├── Lightweight local classification (room state: Focus / Rest / Stuffy-Warm / Idle)
  └── Immediate phone-level actions (DND, screen warmth, local comfort notification)
          │
          ▼ (Structured, anonymized state summary only)
[Cloud AI Reasoning Layer]
  ├── Daily comfort & energy habit synthesis
  ├── Personalized routine suggestions (e.g., ventilation windows, AC temp nudges)
  └── Vision-language parsing for optional camera appliance/meter scans
