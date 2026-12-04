# FloodSense AI

**AI/ML-powered flood prediction and decision-support system using IoT sensor nodes (ESP8266/ESP32), satellite data and deep learning.**

India faces recurring floods driven by extreme monsoon events and cloudbursts, such as the 2025 Punjab floods, the Kishtwar flash floods and the Kolkata urban flooding. Existing early-warning tools rely on sparse meteorological data and low-resolution imagery, and they issue generic alerts. FloodSense AI fuses real-time field sensors with satellite and weather data to produce location-specific forecasts and actionable recommendations for authorities and citizens.

---

## Features

- **Real-time sensing:** river level, rainfall intensity, soil moisture and atmospheric pressure from solar-powered field nodes.
- **Multi-source data fusion:** sensors, IMD rainfall, Sentinel-1 SAR flood extent and DEM terrain data.
- **Spatiotemporal forecasting:** 24-hour water-level forecasts per node, plus inundation maps.
- **Decision support:**
  - dynamic evacuation zones and shelter routing
  - road closure advisories
  - emergency resource allocation (boats, pumps, rescue teams)
- **Multi-channel alerts:** SMS, mobile app, sirens and an authority dashboard.

---

## System architecture

```
 ESP8266/ESP32 nodes ──(Wi-Fi / LoRa / GSM)──► MQTT broker ──► Time-series DB
 (level, rain, soil, BME280)                                        │
                                                                    ▼
 IMD rainfall + Sentinel-1 SAR + DEM ───────────────────────► Data fusion
                                                                    │
                                                                    ▼
                                                        AI/ML engine
                                          LSTM (level) · ConvLSTM (rain nowcast) · U-Net (inundation)
                                                                    │
                                                                    ▼
                                              Decision layer (zones, roads, resources)
                                                                    │
                                              ┌─────────────────────┼──────────────────┐
                                              ▼                     ▼                  ▼
                                      Authority dashboard     SMS / app alerts     Sirens
```

---

## Hardware (per field node)

| Component | Purpose |
|---|---|
| NodeMCU ESP8266 (ESP32 recommended for production) | Controller + Wi-Fi |
| JSN-SR04T waterproof ultrasonic sensor | River water level |
| Tipping-bucket rain gauge (reed switch, 0.2 mm/tip) | Rainfall intensity |
| Capacitive soil moisture sensor v1.2 | Soil saturation |
| BME280 | Pressure, temperature, humidity |
| 6 V 2 W solar panel + TP4056 + 18650 cell + MT3608 | Autonomous 5 V power |
| 1 kΩ + 2 kΩ resistors | Voltage divider for the ultrasonic ECHO pin |
| IP65 enclosure, cable glands | Weatherproofing |
| SIM800L (optional) | GSM backup where there is no Wi-Fi |

### Pin map (NodeMCU ESP8266)

| Device | Device pin | NodeMCU pin | Note |
|---|---|---|---|
| MT3608 | OUT+ / OUT− | VIN / GND | Set to 5.0 V before connecting |
| BME280 | SCL / SDA | D1 / D2 | VCC to 3V3 |
| JSN-SR04T | TRIG | D5 (GPIO14) | Powered at 5 V |
| JSN-SR04T | ECHO | D6 (GPIO12) | **Through a 1k/2k divider**, because echo is 5 V |
| Rain gauge | Reed switch | D7 (GPIO13) + GND | `INPUT_PULLUP`, interrupt on FALLING |
| Soil probe | AOUT | A0 | Only ADC on the ESP8266 |
| Deep sleep | n/a | D0 ↔ RST | Remove the jumper while flashing |

> **ESP8266 limitations:** it has a single analog pin, and rain-gauge tips are lost during deep sleep because RAM resets. For deployment, use an ESP32 (more ADC channels, `RTC_DATA_ATTR`, ext0 wake-up, LoRa over SPI). The wiring maps over almost one-to-one.

---

## Firmware

Dependencies (Arduino IDE / PlatformIO):

- `ESP8266WiFi`
- `PubSubClient`
- `Adafruit BME280`

Each node publishes JSON to `flood/<node_id>/telemetry` every 60 s (10 s burst when over threshold):

```json
{"level_cm": 312.4, "rain_mm": 1.6, "soil": 78, "hpa": 1004.2, "t": 27.1}
```

Water level is computed as `MOUNT_HEIGHT_CM − measured_distance_cm`. Calibrate `MOUNT_HEIGHT_CM` on site, and calibrate the soil sensor's dry and wet ADC values.

---

## ML models

| Model | Input | Output |
|---|---|---|
| LSTM | Node level, rain and soil history, pressure trend | Water level at +1 to +24 h |
| ConvLSTM | Radar / satellite rainfall frames | Short-term rainfall nowcast |
| U-Net | Sentinel-1 SAR, DEM, forecast levels | Inundation extent map |

Risk tiers (ratio of forecast peak level to the node's danger level):

| Ratio | Status | Action |
|---|---|---|
| < 0.50 | Low | Monitor |
| 0.50–0.75 | Watch | Issue advisory, pumps on standby |
| 0.75–1.00 | Warning | Close roads, SMS alerts, pre-position boats |
| ≥ 1.00 | Severe | Mandatory evacuation, sirens |

---

## Demo files

| File | Description |
|---|---|
| `floodwatch.html` | Command-center dashboard prototype: simulated sensor nodes, risk map, 24 h forecast, evacuation and resource panels |
| `flood_node_circuit.html` | Animated wiring diagram plus a live simulation of the node's sleep, measure and transmit cycle |

Both are standalone HTML files. Open them in any browser; there is no build step. The data in them is **simulated**, and the forecast logic is a simple formula standing in for the trained models.

---

## Roadmap

- [ ] Build and field-test one ESP32 node, with calibration against a staff gauge
- [ ] MQTT + TimescaleDB/InfluxDB ingestion pipeline
- [ ] Train the LSTM on historical gauge and IMD data
- [ ] Sentinel-1 flood-extent pipeline (U-Net)
- [ ] Real map with GIS layers for evacuation routing
- [ ] SMS/WhatsApp alert gateway and citizen app
- [ ] LoRa mesh for remote, hilly regions (Kishtwar-type terrain)

---

## Safety note

This is a prototype for research and education. It is **not** a certified early-warning system. Real deployments must be validated with local disaster-management authorities (NDMA/SDMA, CWC, IMD) and must not replace official alerts.

---

## License

MIT, or your preferred license.
