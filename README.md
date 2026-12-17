# Awesome-Defense-Operations-Command-Picture

# Top Defense & Operations Command Picture Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Common Operating Picture (COP), C4ISR Tactical Situational Awareness, 3D Geospatial Engines, MIL-STD Symbology, Cursor-on-Target (CoT) & Multi-Sensor Fusion*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Defense & Operations Command Pictures (COP)**. These systems aggregate real-time blue-force/red-force positions, satellite/UAV sensor feeds, AIS maritime and ADS-B airspace tracks, tactical chat, and standardized NATO/MIL-STD-2525 symbology onto unified 2D/3D geospatial maps for joint command centers and tactical edge operators.

**Examples** include Palantir Common Operating Picture (COP), Anduril Lattice, Esri ArcGIS, Hexagon Geospatial, Saab TactiCall, L3Harris, Northrop Grumman, Raytheon, BAE Systems, and Thales (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, tactical situational awareness (TAK ecosystem), 3D web globes, military symbology renderers, real-time telemetry streaming, and offline map servers — ideal for C4ISR software engineers, defense technologists, emergency management architects, and GIS developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Common Operating Picture (Gotham & Gaia)](https://palantir.com)**  
  Mission-critical defense operating picture fusing satellite imagery, drone feeds, SIGINT, ground forces, and logistics into a collaborative, real-time geospatial command canvas.

- **[Anduril Lattice OS](https://anduril.com)**  
  AI-powered autonomous command-and-control platform delivering a unified 3D Common Operating Picture across distributed sensors, radar, counter-UAS, and unmanned vehicles.

- **[Esri ArcGIS Mission & Defense Solutions](https://esri.com)**  
  Enterprise geospatial situational awareness suite providing real-time tactical map sharing, blue-force tracking, 3D terrain viewsheds, and MIL-STD-2525 symbology for command centers.

- **[Hexagon Geospatial (Luciad & M.App Enterprise)](https://hexagon.com)**  
  High-performance defense C4ISR visualization and geospatial analytics platform powering real-time 2D/3D Common Operating Pictures, radar track fusion, and airspace management.

- **[Saab TactiCall & 9LV C4I](https://saab.com)**  
  Integrated tactical communications and command-and-control software connecting multi-domain radio, voice, data links, and situational awareness displays across joint forces.

- **[L3Harris Tactical C4ISR & Battle Management Systems](https://l3harris.com)**  
  Resilient battlefield command-and-control software integrating tactical data links, EO/IR sensor feeds, and encrypted communications into a unified operational picture.

- **[Northrop Grumman IBCS & C4ISR Battle Management](https://northropgrumman.com)**  
  Integrated air and missile defense battle command system fusing disparate radar and weapon sensors into a single fire-control-quality Common Operating Picture.

- **[Raytheon (RTX) Command & Control Solutions](https://rtx.com)**  
  Multi-domain battle management, airspace surveillance, and intelligence fusion software engineered for joint and coalition defense operations.

- **[BAE Systems SitaWare & Digital Battlespace](https://baesystems.com)**  
  Command, control, communications, and intelligence (C4I) software suite delivering shared tactical situational awareness, blue-force tracking, and mission execution across dismounted and vehicle platforms.

- **[Thales TACTICOS & C4ISR Systems](https://thalesgroup.com)**  
  Naval and joint combat management and situational awareness software integrating multi-sensor tracking, tactical data links (Link 11/16/22), and threat evaluation.

## Open-Source GitHub Projects

- **[ATAK / FreeTAKServer (Team Awareness Kit Ecosystem)](https://github.com)**  
  Open-source tactical situational awareness server and client ecosystem providing real-time blue-force tracking, geofencing, map markers, and Cursor-on-Target (CoT) synchronization.

- **[CesiumJS](https://github.com)**  
  Flagship open-source 3D geospatial globe and 2D map engine widely used in defense Command Pictures to render 3D terrain, satellite orbits, radar domes, and time-dynamic tracks.

- **[milsymbol](https://github.com)**  
  Pure JavaScript open-source library for rendering standardized NATO APP-6 and US MIL-STD-2525 military unit, equipment, and tactical graphic symbols on web command maps.

- **[QGIS](https://github.com)**  
  Leading open-source Geographic Information System (GIS) for command center geospatial intelligence, elevation terrain analysis, offline tactical charting, and MIL-STD map production.

- **[OpenLayers](https://github.com)**  
  High-performance open-source web mapping library supporting military projections, WMTS/WMS/Vector tiles, real-time track rendering, and seamless integration with `milsymbol`.

- **[MapLibre GL JS](https://github.com)**  
  Open-source WebGL/GPU-accelerated vector map rendering library ideal for smooth, high-frame-rate 2D/2.5D tactical command displays in air-gapped environments.

- **[Deck.gl](https://github.com)**  
  GPU-powered open-source WebGL2/WebGPU data visualization framework capable of rendering millions of real-time telemetry tracks, radar sweeps, and geospatial layers at 60 FPS.

- **[Kepler.gl](https://github.com)**  
  High-performance open-source geospatial analytics workspace for visualizing large-scale movement trajectories, AIS maritime tracks, ADS-B flights, and regional incident heatmaps.

- **[GeoServer](https://github.com)**  
  Industry-standard open-source geospatial server implementing OGC standards (WMS, WFS, WCS, WMTS) to serve satellite imagery, terrain elevation, and tactical layers to COP clients.

- **[Martin (PostGIS Vector Tile Server)](https://github.com)**  
  Blazing-fast open-source tile server written in Rust that streams live vector tiles directly from PostGIS databases for real-time tactical map updates.

- **[PostGIS](https://github.com)**  
  Spatial database extender for PostgreSQL serving as the geospatial backbone for Command Pictures—handling geofence alerts, proximity queries, and real-time track indexing.

- **[OpenCPN](https://github.com)**  
  Popular open-source maritime Common Operating Picture and chart plotter supporting ENC/RNC nautical charts, live AIS vessel overlays, radar plugins, and weather routing.

- **[QGroundControl](https://github.com)**  
  Open-source Ground Control Station (GCS) and tactical drone command interface displaying live UAV telemetry, gimbal video streams, geofences, and multi-vehicle mission status.

- **[Traccar](https://github.com)**  
  Open-source GPS tracking and fleet situational awareness platform supporting over 200 tracking protocols, live map displays, geofencing, and real-time telemetry alerts.

- **[Ushahidi Platform](https://github.com)**  
  Open-source crisis mapping, situational awareness, and incident reporting platform used globally for humanitarian assistance, disaster response (HADR), and field coordination.

- **[Sahana Eden](https://github.com)**  
  Open-source Emergency Management and Disaster Response Information System providing resource tracking, incident mapping, and multi-agency operational coordination.

- **[Apache Kafka / Redpanda (Real-Time CoT & Telemetry Backbone)](https://github.com)**  
  High-throughput distributed event streaming platform used to ingest and fan out millions of Cursor-on-Target (CoT), AIS, ADS-B, and sensor events to command displays.

- **[Apache NiFi](https://github.com)**  
  Battle-tested open-source data ingestion, protocol mediation, and provenance engine originally built by the NSA for routing multi-domain sensor feeds into Command Pictures.

- **[dump1090 / readsb](https://github.com)**  
  High-performance open-source Mode-S / ADS-B aircraft tracking decoders providing live local airspace situational awareness feeds for command center maps.

- **[AIS-catcher](https://github.com)**  
  Multi-platform open-source AIS receiver and decoder for ingesting live maritime vessel positions and telemetry into tactical maritime displays.

### Additional Strong Open-Source Options

- **[PyCoT (`pycot`)](https://github.com)** — Open-source Python library for parsing, generating, and bridging Cursor-on-Target (CoT) tactical situational awareness XML messages.
- **[Tileserver-GL](https://github.com)** — Self-hosted open-source vector and raster map tile server essential for serving offline street, satellite, and terrain maps in air-gapped command posts.
- **[OpenMCT (NASA)](https://github.com)** — Next-generation open-source mission control and telemetry visualization framework developed by NASA for real-time spacecraft and autonomous asset operations.
- **[Grafana (with Geomap & Live Streaming)](https://github.com)** — Open-source operational observability dashboard featuring built-in Geomap panels for visualizing live sensor health, telemetry metrics, and geospatial alerts.
