### 2. `docs/prototype-plan.md`


# Prototype Plan (Round 2: Dec 16 – Dec 20, 2026)

This plan outlines a focused 5-day solo build schedule to deliver a working, testable mobile prototype for Round 2 evaluation.

## Day-by-Day Build Schedule

| Day | Focus Area | Deliverable |
| :--- | :--- | :--- |
| **Day 1 (Dec 16)** | App Scaffold & Sensor Telemetry | Mobile UI skeleton + live readout screen for ambient light, motion state, and local microphone dB level. |
| **Day 2 (Dec 17)** | On-Device State Classifier | Local context engine mapping sensor readings + time of day into room states (`Focus`, `Rest`, `Needs Ventilation`, `High Glare/Noise`) with battery-safe sampling intervals. |
| **Day 3 (Dec 18)** | Actionable Nudges & Phone Routines | Smart notification cards with one-tap actions (toggle Focus/DND, log comfort feedback, trigger simulated appliance/AC setpoint adjustments). |
| **Day 4 (Dec 19)** | Camera Scan & AI Copilot Summary | On-demand camera capture flow for reading an AC/thermostat display + cloud AI daily comfort and energy summary card. |
| **Day 5 (Dec 20)** | Demo Mode, Testing & Video Walkthrough | Built-in demo simulation toggle (for instant live evaluation across room scenarios), bug fixes, APK build, and recorded demo video. |

## Scope Guardrails for Solo Execution

- **Zero Custom Hardware Dependency:** Every core feature runs natively on a standard Android smartphone, with a built-in scenario simulator so evaluators can test daytime glare, stuffy evening, and sleep states in seconds.
- **Privacy by Design:** Audio is analyzed strictly as local decibel levels on-device; only high-level comfort states are sent to the cloud AI layer.
- **Measurable Demo Metrics:** The prototype tracks simulated kWh/comfort score improvements and nudge response rates so real-world impact is visible during demos.
