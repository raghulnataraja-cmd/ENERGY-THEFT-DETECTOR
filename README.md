# Smart Energy Theft & Physical Tamper Detection System

> **Project Report (GitHub Submission)**  
> **System:** ESP32-Based Dual-Sensor Current Differential, Magnetic Tamper, and GPS-Tagged IoT Monitoring Platform

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [The Hidden Problem Behind Electricity Consumption](#3-the-hidden-problem-behind-electricity-consumption)
4. [The Real Cost of Electricity Theft](#4-the-real-cost-of-electricity-theft)
5. [Our Solution — Smart Monitoring with IoT](#5-our-solution--smart-monitoring-with-iot)
6. [Problem Statement Alignment Matrix](#6-problem-statement-alignment-matrix)
7. [How Our System Is Connected](#7-how-our-system-is-connected)
8. [How Our System Detects (Flowchart & Logic)](#8-how-our-system-detects-flowchart--logic)
9. [Software Architecture & Code Quality](#9-software-architecture--code-quality)
10. [Security Architecture & Threat Mitigation](#10-security-architecture--threat-mitigation)
11. [System Efficiency & Resource Optimization](#11-system-efficiency--resource-optimization)
12. [Accessibility & Inclusive UI Design (WCAG 2.1 AA)](#12-accessibility--inclusive-ui-design-wcag-21-aa)
13. [Testing, Calibration & CI Validation](#13-testing-calibration--ci-validation)
14. [Hardware & Software Stack](#14-hardware--software-stack)
15. [Why Does This Project Matter](#15-why-does-this-project-matter)
16. [Limitations & Future Scope](#16-limitations--future-scope)
17. [Conclusion](#17-conclusion)

---

## 1. Abstract

Electricity theft and unauthorized meter tampering remain among the most persistent non-technical challenges facing power distribution networks. Conventional electromechanical and standalone digital meters measure only what passes through the consumer load terminal, leaving utilities blind to upstream line tapping, meter bypassing, and physical enclosure intrusion.

**GridGuard** is a low-cost, real-time IoT energy theft and tamper detection system built around the **ESP32 DEVKIT V1** microcontroller. It continuously compares supply-side current (`ACS712 #1`) against authorized load-side current (`ACS712 #2`) to detect current discrepancies indicative of illegal line bypassing or hooking. Simultaneously, a **magnetic reed switch** monitors physical tampering with the meter enclosure, while a **GPS module** provides real-time geolocation for field dispatch. When an anomaly is detected—either a current differential exceeding the calibrated threshold (`0.15 A`) or an opened enclosure—the system immediately triggers local visual and audible alarms (Red LED and Buzzer) and streams telemetry over Wi-Fi to either a hardened, accessible **GridGuard Web Dashboard** (`index.html` + `js/telemetry.js` + `js/app.js`) or the **Blynk IoT Cloud** platform.

---

## 2. Introduction

Modern power grids rely on accurate metering at the distribution edge to maintain financial sustainability, balance feeder loads, and guarantee public safety. However, the "last mile" between distribution poles, service drops, and consumer meters is difficult and expensive to monitor manually.

Traditional anti-theft measures depend heavily on periodic manual meter reading, physical tamper seals, and post-billing anomaly audits conducted weeks or months after the theft has occurred. By the time an irregularity is flagged in billing records, utilities have already absorbed sustained energy losses, and pinpointing the exact pole or service point responsible requires costly field inspections.

With the emergence of Wi-Fi-enabled microcontrollers such as the ESP32 and accessible Hall-effect current sensing modules, continuous edge monitoring can be embedded directly at pole-mounted distribution boxes and meter enclosures. **GridGuard** bridges hardware-level electrical sensing with hardened, accessible web and cloud visualization so that unauthorized consumption and enclosure breaches are detected, localized, and logged within seconds.

---

## 3. The Hidden Problem Behind Electricity Consumption

When electricity leaves a distribution transformer, the total energy supplied should ideally equal the sum of billed consumer consumption plus predictable technical losses (such as line resistance and transformer core losses). In reality, a significant portion of distributed power disappears into **Non-Technical Losses (NTLs)**—energy consumed without being metered or billed.

Several factors keep this problem hidden behind routine consumption data:

1. **Upstream Bypassing & Hooking:** Consumers or third parties tap directly into overhead service lines or splice conductors *before* the energy meter's load terminal, causing the meter to register zero or normal usage while the supply line carries excess current.
2. **Physical Meter Tampering:** Attackers open meter housings to shunt internal current coils, disconnect neutral lines, or interfere with internal sensing components—often resealing the box afterward to avoid visual detection.
3. **Delayed Audit Cycles:** Without real-time line comparison, utilities only notice aggregated feeder losses at the substation level and cannot easily distinguish technical line losses from localized theft.
4. **Lack of Geolocation Context:** Even when suspicious consumption drops occur, field crews lack instant coordinates identifying which specific pole or meter unit experienced the anomaly.

---

## 4. The Real Cost of Electricity Theft

Electricity theft is not a victimless offense; its consequences compound across utilities, honest consumers, and public safety:

- **Utility Revenue Erosion:** Unbilled electricity directly reduces utility operating capital, limiting funds available for grid maintenance, substation upgrades, and renewable integration.
- **Unfair Burden on Honest Consumers:** Utilities frequently recover uncompensated non-technical losses by raising electricity tariffs or relying on public subsidies, forcing law-abiding households and businesses to subsidize stolen power.
- **Transformer Overloading & Power Quality Degradation:** Unmetered illegal loads create unexpected peak demand on local distribution transformers, causing voltage sags, equipment overheating, accelerated insulation aging, and unplanned blackouts.
- **Severe Safety Hazards:** Improvised line hooks and tampered meter wiring lack proper circuit protection and insulation, significantly increasing the risk of electrical fires, short circuits, and fatal electrocution for both offenders and utility maintenance workers.

---

## 5. Our Solution — Smart Monitoring with IoT

**GridGuard** addresses both **electrical bypass theft** and **physical enclosure tampering** in a single integrated IoT node:

1. **Dual-Point Differential Current Sensing:**
   - **Sensor 1 (`ACS712 #1`)** measures the total current entering the service line (`current_in`).
   - **Sensor 2 (`ACS712 #2`)** measures the authorized current flowing out to the consumer load (`current_out`).
   - Under normal conditions, `current_in ≈ current_out`. Any illegal tap or bypass between the two sensors creates a measurable mismatch (`|current_in - current_out| > 0.15 A`).
2. **Physical Enclosure Tamper Detection:**
   - A **magnetic reed switch** paired with a permanent magnet on the enclosure door remains closed (`LOW`) while sealed. Opening the box separates the magnet, opening the switch (`HIGH`) and immediately flagging a tamper event.
3. **Instant Local Deterrence:**
   - A **Green LED** signals secure operation. Any theft or tamper event immediately turns off the Green LED, illuminates a **Red LED**, and activates a **Buzzer**.
4. **GPS Fault Localization:**
   - A serial **GPS receiver** continuously updates latitude and longitude (`TinyGPSPlus`), falling back to configured installation coordinates if deployed indoors without a satellite fix.
5. **Dual IoT Connectivity Options:**
   - **Local HTTP JSON Server + Web Dashboard (`esp32_energy_theft.ino` + `index.html`):** Serves stack-formatted JSON over HTTP (`/data`) with security headers and optional `X-API-Key` authentication to a modular browser dashboard featuring KPI cards, Chart.js waveform comparison, Leaflet/OpenStreetMap geolocation, a timestamped state-change log, and a built-in **Simulation Mode** for pre-hardware testing.
   - **Cloud Monitoring (`esp32_blynk_energy_theft.ino`):** Streams 8 virtual datastreams (`V0`–`V7`) every 2 seconds to **Blynk IoT** for remote monitoring.

---

## 6. Problem Statement Alignment Matrix

Every core requirement of the energy theft problem statement maps directly to an implemented component in the repository:

| Problem Requirement | Implemented Solution | Exact Artifact / Symbol |
| :--- | :--- | :--- |
| Detect upstream meter bypass / line hooking | Dual differential Hall-effect sensing (`\|I_in - I_out\| > 0.15 A`) | `measureCurrent()`, `THEFT_THRESHOLD_AMPS` in [esp32_energy_theft.ino](esp32_energy_theft/esp32_energy_theft.ino) |
| Detect physical meter box opening | `INPUT_PULLUP` magnetic reed switch on `GPIO 14` | `PIN_REED`, `state.tamperActive` in [esp32_energy_theft.ino](esp32_energy_theft/esp32_energy_theft.ino) |
| Distinguish sensor noise from real theft | Startup zero-point auto-calibration (`500` samples) + `0.04 A` deadband | `calibrateZeroPoint()`, `NOISE_DEADBAND_AMPS`, `toSafeCurrent()` in [telemetry.js](js/telemetry.js) |
| Support both DC demo loads and AC mains | Dual-mode DC average & 100 ms AC RMS algorithm | `IS_AC_LOAD` branch in `measureCurrent()` |
| Pinpoint exact pole/meter location | Continuous UART2 NMEA decoding + Leaflet/OSM interactive map | `feedGPS()`, `TinyGPSPlus`, `unitMarker` in [app.js](js/app.js) |
| Immediate on-site & remote alerting | Red/Green LEDs + Buzzer + real-time Web & Blynk alerts | `updateAlertOutputs()`, `evaluateAlertState()`, `V0–V7` in [esp32_blynk_energy_theft.ino](esp32_blynk_energy_theft/esp32_blynk_energy_theft.ino) |
| Demonstrate/test without physical grid access | Built-in 4-scenario Simulation Mode (`normal`, `theft`, `tamper`, `both`) | `generateSimulatedData()` in [telemetry.js](js/telemetry.js) |

---

## 7. How Our System Is Connected

### 7.1 System Architecture Overview

```mermaid
flowchart LR
    Supply["Power Supply / Pole Line"] --> ACS1["ACS712 #1 (Input Current)"]
    ACS1 -->|"Protected Node (Authorized + Bypass Check)"| TapPoint["Meter Enclosure"]
    TapPoint --> ACS2["ACS712 #2 (Output Current)"]
    ACS2 --> Load["Authorized Consumer Load"]

    ACS1 -->|"10kΩ + 20kΩ Divider"| ESP["ESP32 DEVKIT V1"]
    ACS2 -->|"10kΩ + 20kΩ Divider"| ESP
    Reed["Magnetic Reed Switch + Magnet"] -->|"GPIO 14 (INPUT_PULLUP)"| ESP
    GPS["GPS Module (UART2 9600 baud)"] -->|"GPIO 18 / 19"| ESP

    ESP -->|"GPIO 25 / 26 / 27"| Alerts["Green LED, Red LED & Buzzer"]
    ESP -->|"Wi-Fi HTTP /data JSON (X-API-Key)"| WebDash["GridGuard Web Dashboard (index.html)"]
    ESP -->|"Wi-Fi Virtual Pins V0-V7"| Blynk["Blynk IoT Cloud"]
```

### 7.2 ESP32 Pin Mapping & Hardware Interfaces

| Component | ESP32 Pin | Mode / Interface | Engineering Notes |
| :--- | :--- | :--- | :--- |
| **ACS712 #1 (Input Current)** | `GPIO 34` | `ADC1` Analog Input | Uses `ADC1` because `ADC2` cannot be read reliably while Wi-Fi is active. |
| **ACS712 #2 (Output Current)** | `GPIO 35` | `ADC1` Analog Input | Uses `ADC1`; paired with a `10kΩ + 20kΩ` voltage divider (`ratio = 0.667`). |
| **Magnetic Reed Switch** | `GPIO 14` | `INPUT_PULLUP` | Wired between `GPIO 14` and `GND` (`LOW` = Sealed, `HIGH` = Tampered). |
| **Green LED (Normal)** | `GPIO 25` | Digital `OUTPUT` | `HIGH` when no theft and no tamper are active. |
| **Red LED (Alert)** | `GPIO 26` | Digital `OUTPUT` | `HIGH` whenever `theftActive \|\| tamperActive`. |
| **Buzzer (Audible Alarm)** | `GPIO 27` | Digital `OUTPUT` | `HIGH` whenever `theftActive \|\| tamperActive`. |
| **GPS Module TX** | `GPIO 19` | `UART2 RX` (`9600` bps) | Connected to GPS module's `TX` pin via `HardwareSerial(2)`. |
| **GPS Module RX** | `GPIO 18` | `UART2 TX` (`9600` bps) | Connected to GPS module's `RX` pin via `HardwareSerial(2)`. |

### 7.3 Signal Conditioning & Voltage Protection

When powered from a `5 V` rail, the ACS712 sensor outputs a midpoint of `2.5 V` at `0 A` and can swing up to `~4.5 V` under load. Because **ESP32 GPIO pins are rated for a maximum of `3.3 V`**, each ACS712 `OUT` pin passes through a **10 kΩ (top) + 20 kΩ (bottom) resistive voltage divider**:

$$V_{\text{ESP32}} = V_{\text{sensor}} \times \frac{20\,\text{k}\Omega}{10\,\text{k}\Omega + 20\,\text{k}\Omega} = V_{\text{sensor}} \times 0.667$$

This safely maps `5.0 V` down to `~3.33 V`, while the firmware divides the measured delta voltage back by `VOLTAGE_DIVIDER_RATIO = 0.667` to reconstruct the true sensor current.

---

## 8. How Our System Detects (Flowchart & Logic)

### 8.1 Detection Flowchart

```mermaid
flowchart TD
    A([Start / ESP32 Boot]) --> B["Initialize Serial (115200), GPS UART2 (9600), Safe GPIO Outputs & 12-bit ADC"]
    B --> C["Auto-Calibrate Zero Points: Average 500 samples on GPIO 34 & 35 (Load OFF)"]
    C --> D["Connect to Wi-Fi (15s Timeout) & Start HTTP Server / Blynk"]
    D --> E["Service HTTP Client, Decode GPS NMEA Stream & Check Wi-Fi Reconnect"]
    E --> F{"250 ms Sample Timer Elapsed?"}
    F -- No --> E
    F -- Yes --> G{"IS_AC_LOAD?"}
    G -- "true (AC RMS)" --> H["Sample 100 ms (~5-6 cycles) & compute V_rms"]
    G -- "false (DC)" --> I["Average 400 DC ADC samples & compute |V_avg - V_zero|"]
    H --> J["Scale via Divider (0.667) & ACS Sensitivity (0.066 V/A); Apply 0.04 A Deadband"]
    I --> J
    J --> K["Compute currentDiff = |currentIn - currentOut|"]
    K --> L{"currentDiff > 0.15 A?"}
    L -- Yes --> M["theftActive = true"]
    L -- No --> N["theftActive = false"]
    M --> O["Read Reed Switch on GPIO 14"]
    N --> O
    O --> P{"GPIO 14 == HIGH?"}
    P -- Yes --> Q["tamperActive = true (Magnet Removed)"]
    P -- No --> R["tamperActive = false (Enclosure Sealed)"]
    Q --> S{"theftActive OR tamperActive?"}
    R --> S
    S -- Yes --> T["Red LED ON, Green LED OFF, Buzzer ON"]
    S -- No --> U["Green LED ON, Red LED OFF, Buzzer OFF"]
    T --> V["Update State for /data JSON or Push Blynk V0-V7 Telemetry"]
    U --> V
    V --> E
```

### 8.2 Step-by-Step Mathematical Formulation

1. **ADC-to-Voltage Conversion (12-bit resolution):**
   $$V_{\text{pin}} = \frac{\text{ADC}_{\text{raw}}}{4095.0} \times 3.3\,\text{V}$$
2. **Startup Zero-Current Calibration:**  
   With the load OFF for ~2 seconds at boot, `calibrateZeroPoint()` averages `500` readings per sensor (`zeroVoltageIn`, `zeroVoltageOut`, initialized around `1.65 V` after the voltage divider).
3. **Current Calculation:**
   - **DC Mode (`IS_AC_LOAD = false`):** Computes average voltage offset $|\overline{V_{\text{pin}}} - V_{\text{zero}}|$.
   - **AC Mode (`IS_AC_LOAD = true`):** Samples continuously over `100 ms` (5–6 cycles at 50/60 Hz) and computes $V_{\text{rms}} = \sqrt{\frac{1}{N}\sum (V_{\text{pin}} - V_{\text{zero}})^2}$.
   - **Current (Amperes):**
     $$I = \frac{\Delta V / 0.667}{0.066\,\text{V/A}}$$
     Readings below `0.04 A` are clamped to `0.0 A` as an ADC noise deadband.
4. **Theft & Tamper Decision Rule:**
   - `current_diff = |current_in - current_out|`
   - **Theft Flag:** `theft_detected = (current_diff > 0.15 A)`
   - **Tamper Flag:** `tamper_detected = (digitalRead(PIN_REED) == HIGH)`

---

## 9. Software Architecture & Code Quality

The repository follows modular separation of concerns across embedded C++ and frontend JavaScript:

- **Frontend Separation of Concerns:**
  - `index.html`: Pure semantic markup and security metadata (zero inline `<script>` or `onclick` attributes).
  - `styles.css`: Dedicated stylesheet with CSS custom properties, responsive breakpoints, focus rings, and reduced-motion rules.
  - `js/telemetry.js`: Pure, side-effect-free universal module (`UMD`) exporting `validateEndpointUrl`, `normalizeTelemetry`, `evaluateAlertState`, and `generateSimulatedData`—shared identically by the browser dashboard and Node.js test runner.
  - `js/app.js`: UI controller managing DOM bindings, `Chart.js`, `Leaflet.js`, and network polling.
- **Embedded Firmware Discipline:**
  - Magic numbers replaced with typed `constexpr` constants (`ADC_REF_VOLTAGE`, `THEFT_THRESHOLD_AMPS`, `NOISE_DEADBAND_AMPS`, `TELEMETRY_INTERVAL_MS`).
  - Telemetry encapsulated in a `TelemetryState` struct with focused single-purpose functions (`readPinVoltage`, `calibrateZeroPoint`, `measureCurrent`, `feedGPS`, `updateAlertOutputs`, `sendSecurityHeaders`).
  - Boot-time Wi-Fi connection uses a `15 s` timeout (`WIFI_CONNECT_TIMEOUT_MS`) and non-blocking reconnect (`ensureWiFiConnected()`) so local hardware alarms remain functional even if Wi-Fi drops.

---

## 10. Security Architecture & Threat Mitigation

| Threat Vector | Mitigation Implemented in GridGuard |
| :--- | :--- |
| **Credential Leakage in Git** | Wi-Fi SSIDs, passwords, and Blynk auth tokens are isolated in `secrets.h` (gitignored via `.gitignore`), while `secrets.h.example` provides safe `CHANGE_ME_*` templates with `__has_include("secrets.h")` fallback. |
| **DOM-Based Cross-Site Scripting (XSS)** | All dynamic UI updates (`addLog`, `updateMarkerPopup`, KPI cards, connection errors) use `document.createElement()` and `.textContent` exclusively—zero `innerHTML`, `eval()`, or `document.write()`. |
| **Unauthorized Script Execution** | `index.html` enforces a strict Content Security Policy (`script-src 'self' https://cdn.jsdelivr.net https://unpkg.com; object-src 'none'; base-uri 'self'`) with no `'unsafe-inline'` scripts. |
| **Malicious Endpoint Injection** | `validateEndpointUrl()` rejects `javascript:`, `data:`, `file:`, and malformed inputs, permitting only `http:` and `https:` URLs; `X-API-Key` tokens are kept in `sessionStorage` rather than persistent `localStorage`. |
| **Unauthorized LAN Telemetry Access** | Firmware supports optional `SECRET_API_TOKEN` verification via constant-time `constantTimeEquals()` on `X-API-Key`, avoiding timing side-channels. |
| **Permissive CORS & MIME Sniffing** | Firmware emits configurable `Access-Control-Allow-Origin` (`SECRET_ALLOWED_ORIGIN`), `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, and `Referrer-Policy: no-referrer`, plus structured `401`/`404` JSON responses. |
| **Malformed Sensor Payloads** | `normalizeTelemetry()` clamps negative/non-finite numbers (`Number.isFinite`), enforces valid GPS coordinate bounds (`lat ∈ [-90, 90]`, `lng ∈ [-180, 180]`), and strictly coerces booleans. |

*Note for Production Grid Deployment:* On untrusted WANs, place the ESP32 behind an HTTPS/TLS gateway or migrate to MQTT over TLS (`WiFiClientSecure`) with mutual certificate authentication.

---

## 11. System Efficiency & Resource Optimization

- **Zero Heap Fragmentation on ESP32:** `handleData()` formats JSON into a fixed stack buffer (`char json[256]`) using `snprintf()` instead of dynamic Arduino `String` concatenation, ensuring deterministic memory usage (`O(1)`) across long-running deployments.
- **Non-Blocking Sensor Loop:** `esp32_energy_theft.ino` decouples sampling (`TELEMETRY_INTERVAL_MS = 250 ms` via `millis()`) from `server.handleClient()` and `feedGPS()`, keeping HTTP `/data` responses prompt without stalling serial NMEA parsing.
- **Socket & Bandwidth Protection in Dashboard:** `fetchLiveData()` uses an `isFetching` mutex and `AbortController` (`2500 ms` timeout) so slow/offline ESP32 nodes never cause overlapping request queues.
- **Visibility-Aware Polling:** A `document.visibilitychange` listener automatically pauses polling when the operator minimizes or switches away from the browser tab, conserving client battery and ESP32 Wi-Fi sockets.
- **Bounded Memory Structures:** `currentChart` retains a rolling 25-point window (`update("none")` with animations disabled), and `#logList` is capped at 30 DOM items.

---

## 12. Accessibility & Inclusive UI Design (WCAG 2.1 AA)

- **Semantic Landmarks & Keyboard Navigation:** Uses `<a class="skip-link" href="#mainContent">`, `<header>`, `<nav aria-label="...">`, `<main>`, `<section aria-label="...">`, and `<article>` cards, paired with clear `:focus-visible` outlines and `Enter` key submission on the endpoint field.
- **Screen-Reader Live Announcements:** `#alertBanner` uses `role="status"` and `aria-live="assertive"` (`aria-atomic="true"`) to announce theft/tamper transitions immediately, while `#connSubtitle`, `#connHealth`, and `#logList` use `aria-live="polite"`.
- **Form Labels & Button States:** Every `<input>` (`espUrlInput`, `espTokenInput`) has an explicit `<label for="...">`, and all mode/scenario buttons maintain accurate `aria-pressed` states.
- **Non-Color Indicators & Contrast:** Status badges pair high-contrast colors with explicit text prefixes (`SAFE:` vs. `ALERT:`) and clear typography (`>= 0.8125rem`).
- **Motion Sensitivity & Resilience:** Respects `@media (prefers-reduced-motion: reduce)` to disable pulsing animations and provides accessible `<noscript>` and offline fallback notices (`#chartFallback`, `#mapFallback`) if CDN scripts cannot load.

---

## 13. Testing, Calibration & CI Validation

### 13.1 Automated Verification Suites & CI

The repository includes dual automated test suites executed automatically via GitHub Actions (`.github/workflows/ci.yml`) on every push and pull request:

1. **JavaScript Telemetry Unit Tests (`tests/telemetry.test.js` via `node --test`):**
   - Validates `validateEndpointUrl()` against valid IPs/URLs and blocked XSS schemes (`javascript:`, `data:`, `file:`).
   - Verifies `normalizeTelemetry()` deadband clamping (`0.04 A`), negative-value clamping, out-of-range GPS coordinate rejection, and `0.15 A` theft threshold boundary.
   - Verifies `evaluateAlertState()` across `normal`, `theft`, `tamper`, and `critical` severities.
   - Verifies `generateSimulatedData()` invariants across all 4 demo presets using deterministic RNG injection.
2. **Python Static & Physics Verification Suite (`tests/test_gridguard.py` via `unittest`):**
   - Regression-tests the C++ ADC scaling, `0.667` voltage divider inversion, `0.04 A` deadband, and `0.15 A` differential threshold.
   - Audits `.ino` firmware and `.gitignore` to ensure zero hardcoded passwords, presence of `secrets.h.example`, `snprintf` stack JSON formatting, `ADC1` pins (`34`/`35`), `constantTimeEquals()`, and HTTP security headers.
   - Audits `index.html`, `styles.css`, `js/app.js`, and `js/telemetry.js` for strict CSP, zero `innerHTML`/`eval`, semantic landmarks, `<label>` bindings, `aria-live` regions, `:focus-visible`, and `prefers-reduced-motion`.

### 13.2 Hardware Calibration & Bench Validation Procedure

1. **Zero-Point Calibration Check:** Keep the consumer load switched OFF for the first ~2 seconds after powering on the ESP32 so `calibrateZeroPoint()` captures accurate baseline voltages (`~1.65 V` with the `0.667` divider).
2. **Load Sizing Note:** Because an `ACS712-30A` outputs `0.066 V/A` and the firmware applies a `0.04 A` noise deadband, very small loads (such as a bare 5 mm LED drawing `~0.02 A` or a 9W bulb at 230V AC drawing `~0.04 A`) require switching to an `ACS712-5A` (`0.185 V/A`), adjusting `THEFT_THRESHOLD_AMPS`, or testing with a `12 V` DC load (`~0.75 A` for 9W) / parallel load resistor (`~10–22 Ω`).

---

## 14. Hardware & Software Stack

### Hardware Components
- **Microcontroller:** ESP32 DEVKIT V1
- **Current Sensors:** 2× ACS712 Hall-effect current sensor modules (`0.066 V/A` 30A default; supports 5A `0.185 V/A` and 20A `0.100 V/A`)
- **Signal Conditioning:** 2× voltage dividers (`10 kΩ` + `20 kΩ` resistors per sensor)
- **Tamper Sensor:** Magnetic reed switch + permanent magnet
- **Location Module:** UART GPS module (9600 baud NMEA)
- **Local Indicators:** 1× Green LED, 1× Red LED, 1× Active Buzzer (with current-limiting resistors)

### Software, Libraries & Web Stack
- **Firmware:** Arduino C++ for ESP32 (`WiFi.h`, `WebServer.h`, `TinyGPSPlus`, `BlynkSimpleEsp32.h`)
- **Frontend:** Modular HTML5 / CSS3 / Vanilla JavaScript (`index.html`, `styles.css`, `js/telemetry.js`, `js/app.js`)
- **Visualization & Mapping:** Chart.js (`4.4.3`), Leaflet.js (`1.9.4`), OpenStreetMap tiles
- **Testing & CI:** Node.js `node:test`, Python `unittest`, GitHub Actions

---

## 15. Why Does This Project Matter

- **Proactive Rather Than Reactive:** Shifts theft detection from months-late billing audits to sub-second edge detection.
- **Dual-Vector Protection:** Defends against both *electrical* theft (line tapping/bypassing) and *physical* sabotage (opening the meter box).
- **Actionable Field Intelligence:** Combining current discrepancy magnitude (`A`) with GPS coordinates allows utility teams to dispatch technicians directly to the affected pole or meter.
- **Accessible & Scalable Design:** Built with inexpensive off-the-shelf hardware (`ESP32`, `ACS712`, reed switch), accessible WCAG-compliant UI controls, and open web standards (`HTTP/JSON`, `Leaflet`, `Chart.js`), making it viable for pilot deployments in campuses, microgrids, and distribution networks.

---

## 16. Limitations & Future Scope

### Current Limitations
- **Single-Phase & Current-Only Scope:** Measures current magnitude (`I`) rather than true power (`V × I × cos φ`), and monitors a single phase per node.
- **Sensor Resolution at Light AC Loads:** The `ACS712-30A` variant has coarser sensitivity (`66 mV/A`) compared to the `5A` variant (`185 mV/A`).
- **Wi-Fi Range & Plain-HTTP LAN Scope:** Local HTTP mode assumes trusted LAN connectivity; public deployments require TLS termination.

### Future Scope
- **Automated Relay Cut-Off:** Add a smart relay / contactor controlled by the ESP32 to isolate unauthorized bypass lines safely.
- **Voltage Sensing (ZMPT101B):** Pair current measurement with AC voltage sensing to compute real power (`kW`), power factor, and energy (`kWh`).
- **Long-Range Backhaul (GSM / LoRaWAN / NB-IoT) & mTLS:** Replace local Wi-Fi with LoRaWAN or cellular MQTT over TLS for rural utility-pole deployments.
- **Subresource Integrity (SRI) & Local Vendor Bundling:** Pin verified SHA-384 SRI hashes or self-host Chart.js/Leaflet assets for air-gapped utility intranets.

---

## 17. Conclusion

Electricity theft silently drains utility revenues, degrades power quality, endangers lives, and penalizes honest consumers. **GridGuard** demonstrates that an affordable, modular IoT architecture can tackle this problem effectively at the edge while meeting high software engineering standards. By combining **dual ACS712 current differential sensing**, **magnetic reed-switch tamper detection**, **GPS localization**, **instant hardware alarms**, **hardened non-blocking firmware**, **XSS-safe & accessible real-time web telemetry**, and **automated CI verification**, GridGuard provides a practical, well-engineered foundation for safer, more transparent, and resilient smart power distribution.
