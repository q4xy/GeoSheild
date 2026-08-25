# 🛡️ GEOSHIELD

### **Satellite Intelligence → Ground Intelligence → Smarter Disaster Response**

<p align="center">
  <b>GEOSHIELD by Citadel</b><br/>
  <i>An earthquake-response intelligence system designed to help NDRF identify priority zones, deploy ground sensor pods, and monitor them locally in real time.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Mission-NDRF%20Disaster%20Response-0A84FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SAR-Sentinel--1-00A8E8?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/IoT-ESP32%20%2F%20ESP8266-FF7A00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LoRa-Field%20Communication-7B61FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Local%20Network-192.168.4.1-00C853?style=for-the-badge"/>
</p>

---

## 🚨 The Problem

After an earthquake, rescue teams face a critical question:

> **Where should we look first?**

The affected area can be enormous.

Traditional response depends heavily on field teams reaching the scene first, while internet connectivity, roads, communication infrastructure and visibility may be degraded.

GEOSHIELD is built around a simple idea:

> **Use satellites to identify where to investigate, then use ground pods to understand what is happening there.**

---

# 🎯 What GEOSHIELD Does

```text
🛰️ SENTINEL-1 SAR
        ↓
PRE-EVENT vs POST-EVENT
        ↓
📡 SAR CHANGE DETECTION
        ↓
🔴 HIGH-CHANGE HOTSPOTS
        ↓
📍 GPS PRIORITY ZONES
        ↓
🚨 NDRF DEPLOYMENT DECISION
        ↓
📦 GEOSHIELD GROUND PODS
        ↓
📶 LoRa / LOCAL NETWORK
        ↓
📊 REAL-TIME FIELD MONITORING
        ↓
🧠 RISK & RESPONSE SUPPORT
```

### In one sentence:

> **GEOSHIELD converts large-area satellite observations into localized, actionable disaster-response intelligence.**

---

# 🛰️ 1. SATELLITE INTELLIGENCE — SENTINEL-1 SAR

GEOSHIELD uses **Copernicus Sentinel-1 Synthetic Aperture Radar (SAR)** to compare the affected region before and after an earthquake.

### Why SAR?

Unlike optical imagery, SAR can operate:

* 🌙 Day and night
* ☁️ Through clouds
* 🌧️ During poor weather conditions

This makes SAR especially valuable for disaster-response situations where optical imagery may be limited.

### GEOSHIELD SAR workflow

```text
PRE-EVENT SAR
     │
     ├── Same region
     ├── Same acquisition geometry
     └── Compatible polarization
     
           +
     
POST-EVENT SAR
     │
     ▼
   CHANGE
 DETECTION
     │
     ▼
HIGH-CHANGE
  REGIONS
```

> ⚠️ **Important:** A SAR change does not automatically mean "building collapse." It indicates significant radar-response change that requires further interpretation or field verification.

---

# 🔴 2. FROM SAR CHANGE → PRIORITY ZONES

GEOSHIELD groups significant SAR changes into spatial hotspots.

Instead of sending rescue teams everywhere:

```text
LOW CHANGE       🟢
MODERATE         🟡
HIGH CHANGE      🟠
VERY HIGH        🔴
```

The system converts the highest-priority regions into:

```text
ZONE ID: A17
LATITUDE: XX.XXXXXX
LONGITUDE: XX.XXXXXX

PRIORITY: VERY HIGH
```

These locations become candidates for ground verification and sensor-pod deployment.

---

# 📦 3. GEOSHIELD GROUND POD

The **GEOSHIELD Pod** is the second sensing layer.

While SAR observes the event from above, the pod provides **localized ground-level measurements**.

### Conceptual pod

```text
        ┌─────────────────────┐
        │   GEOSHIELD POD     │
        │                     │
        │ ESP32 / ESP8266     │
        │ IMU / Vibration     │
        │ Environmental Sense  │
        │ Battery Monitoring  │
        │ LoRa Communication  │
        │ Backup Power        │
        └─────────────────────┘
```

The exact sensor configuration can evolve as the prototype is validated.

---

# 📶 4. OFFLINE-FIRST FIELD NETWORK

Disaster zones cannot always depend on the internet.

GEOSHIELD therefore supports a **local network architecture**.

### Local Command Network

```text
                ┌──────────────────────┐
                │   ESP32 MASTER       │
                │                      │
                │ Local Web Server     │
                │ 192.168.4.1          │
                └──────────┬───────────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
        ┌──▼───┐         ┌─▼────┐        ┌─▼────┐
        │ POD 1│         │ POD 2│        │ POD N│
        └──────┘         └──────┘        └──────┘
           │               │               │
        Sensors          Sensors          Sensors
           │               │               │
           └────────── LoRa / Local ───────┘
```

A responder can connect to the GEOSHIELD local network and open:

```text
http://192.168.4.1
```

No cloud dependency is required for the local demonstration.

---

# 🔋 5. POD HEALTH MONITORING

Every deployed pod can report its own health status.

Example:

| Pod    | Status         | Battery | Signal |
| ------ | -------------- | ------: | ------ |
| POD-01 | 🟢 ONLINE      |     87% | Strong |
| POD-02 | 🟡 LOW BATTERY |     24% | Good   |
| POD-03 | 🔴 OFFLINE     |       — | Lost   |

### Heartbeat monitoring

Pods periodically report:

```text
POD → "I'M ALIVE"
```

If a pod stops reporting:

```text
NO HEARTBEAT
     ↓
POD OFFLINE
     ↓
LOCAL ALERT
     ↓
CHECK / REPLACE / BACKUP POD
```

### Power resilience

The prototype can support:

> **Primary battery + backup power path + optional solar-assisted charging**

The goal is to maintain operation long enough for field teams to respond without depending on continuous external power.

---

# 🧠 6. AI / ANALYTICS LAYER

GEOSHIELD is designed to turn sensor streams and SAR-derived change information into **decision support**.

Potential analytics include:

* SAR change severity
* Local vibration trends
* Structural movement trends
* Pod health
* Zone priority
* Sensor anomalies
* Response urgency

### Example

```text
SAR CHANGE
    +
POD DATA
    +
LOCATION
    +
INFRASTRUCTURE
    ↓
RISK / PRIORITY ANALYSIS
    ↓
NDRF ACTION SUPPORT
```

> GEOSHIELD is intended as a **decision-support system**, not a replacement for professional structural assessment or field command decisions.

---

# 🚨 7. NDRF RESPONSE LOOP

The complete concept:

```text
        EARTHQUAKE
             ↓
      🛰️ SENTINEL-1
             ↓
      PRE / POST SAR
             ↓
      CHANGE DETECTION
             ↓
        🔴 HOTSPOTS
             ↓
       📍 COORDINATES
             ↓
      NDRF PRIORITIZATION
             ↓
       📦 POD DEPLOYMENT
             ↓
        📡 LIVE DATA
             ↓
       LOCAL ANALYSIS
             ↓
      🚨 ACTION SUPPORT
```

### The core philosophy:

> **SAR tells us WHERE to investigate.**
> **Pods tell us WHAT is happening locally.**
> **GEOSHIELD connects both.**

---

# 📱 8. GEOSHIELD COMMAND INTERFACE

The field interface is designed to keep information simple and actionable.

### Example

```text
┌─────────────────────────────┐
│        GEOSHIELD            │
│      COMMAND VIEW            │
├─────────────────────────────┤
│ 🔴 HIGH-RISK ZONES      03  │
│                             │
│ POD STATUS                  │
│ 🟢 POD 01      ONLINE       │
│ 🟡 POD 02      LOW BATTERY  │
│ 🔴 POD 03      OFFLINE      │
│                             │
│ ACTIVE ALERTS           02  │
│                             │
│ ZONE A17                    │
│ Priority: VERY HIGH         │
│ Lat: XX.XXXXXX              │
│ Lon: XX.XXXXXX              │
│                             │
│ [ MAP ] [ PODS ] [ ALERTS ] │
└─────────────────────────────┘
```

---

# 🧪 9. REAL-WORLD VALIDATION

The GEOSHIELD SAR workflow is being developed around **real Sentinel-1 earthquake cases**.

### Example case: Assam, India

**28 April 2021 — Sonitpur Earthquake**

Example pre-event acquisition:

```text
Sentinel-1A
22 April 2021
IW GRD
VV + VH
Ascending
Relative Orbit 41
```

This real Copernicus product has been identified and verified in the Data Space catalogue.

The next stage is to pair it with a geometrically compatible post-event acquisition and process the actual data.

---

# 🛠️ 10. TECHNOLOGY STACK

### Space Layer

* Copernicus Sentinel-1
* Synthetic Aperture Radar (SAR)

### Edge / Ground Layer

* ESP32
* ESP8266
* IMU / vibration sensing
* Environmental sensing
* Battery monitoring

### Communication

* LoRa
* Local Wi-Fi
* Offline-first networking

### Local Infrastructure

* ESP32 local server
* `192.168.4.1`
* Local web interface

### Analytics

* SAR change detection
* Sensor trend analysis
* Risk/priority scoring
* Event alerts

---

# 🗺️ 11. DEVELOPMENT ROADMAP

### Phase 1 — SAR Data Validation

* [x] Identify real Indian earthquake cases
* [x] Find Sentinel-1 pre-event imagery
* [x] Validate acquisition geometry
* [ ] Complete matched post-event pairs
* [ ] Process real SAR change maps

### Phase 2 — POD Prototype

* [ ] ESP32 / ESP8266 node
* [ ] IMU / vibration sensing
* [ ] Battery monitoring
* [ ] Local heartbeat system
* [ ] Pod health alerts

### Phase 3 — Communication

* [ ] LoRa field communication
* [ ] Master / gateway architecture
* [ ] Local network
* [ ] Offline monitoring

### Phase 4 — GEOSHIELD Command Interface

* [ ] SAR hotspot map
* [ ] Pod locations
* [ ] Live sensor data
* [ ] Battery / health monitoring
* [ ] Alert engine

### Phase 5 — Integrated Demonstration

* [ ] SAR hotspot → coordinates
* [ ] Physical pod deployment
* [ ] Live sensor stream
* [ ] Pod failure simulation
* [ ] Backup / recovery demonstration

---

# 🎥 12. COMPETITION DEMO

The GEOSHIELD demonstration will follow one simple story:

```text
1. EARTHQUAKE
      ↓
2. SENTINEL-1 PRE/POST
      ↓
3. CHANGE MAP
      ↓
4. RED HOTSPOT
      ↓
5. GPS COORDINATE
      ↓
6. DEPLOY PODS
      ↓
7. LIVE LOCAL MONITORING
      ↓
8. ALERT
      ↓
9. NDRF DECISION
```

### Physical demo

We plan to demonstrate:

* 🛰️ SAR hotspot map
* 📍 Priority coordinates
* 📦 Multiple physical pods
* 📶 LoRa/local communication
* 💻 Local GEOSHIELD server
* 📱 Mobile command UI
* 🔋 Live battery monitoring
* 🔴 Pod failure simulation
* 🟢 Backup/recovery response

---

# 🧩 13. PROJECT STRUCTURE

```text
GEOSHIELD/
│
├── sar/
│   ├── raw/
│   ├── preprocessing/
│   ├── change_detection/
│   └── validation/
│
├── pods/
│   ├── esp32/
│   ├── esp8266/
│   ├── sensors/
│   └── power/
│
├── communication/
│   ├── lora/
│   ├── local_network/
│   └── gateway/
│
├── server/
│   ├── api/
│   ├── dashboard/
│   └── alerts/
│
├── app/
│   ├── mobile/
│   └── ui/
│
├── docs/
│   ├── architecture/
│   ├── datasets/
│   └── demo/
│
└── README.md
```

---

# 🌍 14. Why GEOSHIELD?

| Traditional Response       | GEOSHIELD                      |
| -------------------------- | ------------------------------ |
| Large area to inspect      | Priority zones                 |
| Satellite imagery alone    | SAR + ground sensing           |
| Field deployment first     | Intelligence before deployment |
| Internet dependent systems | Offline-first local network    |
| Individual sensor nodes    | Networked pod system           |
| Raw data                   | Action-oriented information    |

---

# 💡 The Core Innovation

### **GEOSHIELD is not just a satellite system.**

### **It is not just an IoT system.**

### **It connects both.**

```text
                    SPACE
                      🛰️
               SENTINEL-1 SAR
                      │
                      ▼
                CHANGE MAP
                      │
                      ▼
                 PRIORITY
                   ZONES
                      │
                ──────┼──────
                      │
                    GROUND
                      │
          ┌───────────┴───────────┐
          ▼           ▼           ▼
        POD 01      POD 02      POD 03
          │           │           │
          └───────────┼───────────┘
                      ▼
                    LoRa
                      ▼
               LOCAL SERVER
                192.168.4.1
                      ▼
              GEOSHIELD COMMAND
                      ▼
                 NDRF ACTION
```

---

# 🛡️ GEOSHIELD BY CITADEL

### **See the Change.**

### **Locate the Priority.**

### **Sense the Ground.**

### **Support the Rescue.**

> **Smarter Intelligence. Safer Response. Stronger India.**

---

## ⚠️ Disclaimer

GEOSHIELD is a prototype research and disaster-response decision-support concept.

SAR-derived change indicates potential physical or environmental change and **does not by itself prove structural collapse, survivor presence, or casualty status**. Final rescue, safety, structural and deployment decisions must remain with trained emergency-response personnel and appropriate authorities.

---

## 👥 Citadel

Built for disaster-response innovation with a focus on:

**SAR • Edge IoT • LoRa • Offline Systems • AI-Assisted Decision Support • NDRF Operations**

---
