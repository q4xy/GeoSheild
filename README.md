# GEOSHIELD

**Predictive AI for structural collapse risk and victim detection in NDRF rescue operations**

Built by Team CITADEL for Tech Sangamam 2026 (Open Innovation Track — AI & Machine Learning)

Status: concept and architecture defined, prototype build in progress

---

## The problem

During earthquake rescue operations, NDRF responders enter collapsed structures with no way to know whether the debris above them is stable or actively failing — a judgment call currently made on instinct, in exactly the conditions where instinct is least reliable. Cellular and internet infrastructure typically fails at the same moment, and heavy rescue machinery masks the faint vibration signatures of an incipient secondary collapse. Existing structural sensors report only a static state (stable / unstable). None forecast when a shift will become critical.

## The idea

GEOSHIELD replaces that static alarm with a **live Time-to-Failure estimate**. Instead of waiting for a tilt sensor to cross a fixed threshold, an edge-side trend model watches the *rate* of structural change and extrapolates forward — giving NDRF command a predictive window instead of a binary alert, entirely offline.

## How it works

| Stage | What happens |
|---|---|
| 1. Seismic trigger | A national seismic-network alert fires the response within minutes of the event |
| 2. Orbital confirmation | NISAR and Sentinel-1 SAR imagery builds a macro damage map over the following hours, prioritizing which structures get sensor pods first |
| 3. Ground pod deployment | Rugged ESP32 pods are hand-placed into structural cavities, each carrying a 6-axis IMU (tilt) and a ToF sensor (gap compression) |
| 4. Mesh communication | Pods report over a self-healing LoRa mesh with zero cellular dependency; a dropped pod is flagged by its neighbors as a "dark zone," not assumed safe |
| 5. Edge prediction | A lightweight regression model on the tilt-rate stream computes a live Time-to-Failure index per zone, filtered against machinery noise |
| 6. Command core | All data reaches a single dashboard for real-time Go / No-Go decisions, with automated evacuation alerts on critical zones |

## Why this, not existing systems

Structural health monitoring (SHM) using an IMU on a microcontroller is a well-established pattern. What's missing from that pattern — and what GEOSHIELD targets — is prediction instead of detection: a forecast of *when* a zone will fail, not just a report that it already has. Target: a 10–15 minute earlier warning than static-threshold systems, validated against simulated collapse-progression data ahead of live field testing.

## Tech stack

- **Edge hardware:** ESP32, MPU6050 (IMU), time-of-flight distance sensor
- **Comms:** LoRa point-to-point mesh
- **Backend:** Python for sensor fusion and predictive modeling
- **Remote sensing:** NISAR / Sentinel-1 SAR ingestion for macro damage mapping
- **Frontend:** Command dashboard, TailwindCSS

## Repository status

This repository currently holds the architecture and problem framing developed ahead of Tech Sangamam 2026. Sensor firmware, the fusion backend, and the command dashboard are being built out during the event — check commit history for build progress.

## Roadmap

- [ ] ESP32 firmware: IMU + ToF sampling and LoRa transmission
- [ ] Edge trend model for Time-to-Failure estimation
- [ ] Noise-filtering pass to separate machinery vibration from structural displacement
- [ ] Command dashboard: live zone map, Go/No-Go view
- [ ] Simulated collapse-progression dataset for model validation

## Team CITADEL

   -Saravanan L. — Team Leader & Lead Coder
   
   -Yeshwant S. — Presenter, Team Support & Idea Brainstormer
## Links

- Portfolio: [q4xy7.vercel.app](https://q4xy7.vercel.app) [My-Portfolio]
