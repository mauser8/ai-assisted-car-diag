# AI-Assisted Automotive Diagnostic Device — Base Model Research Syllabus

Planning document. No implementation yet.

## Overall goal

Help techs diagnose vehicles more quickly and accurately by combining live PID/DTC data with AI guidance and web research.

## Base-model scope

- Connect to a vehicle’s OBD-II port
- Read and display live PIDs and DTCs
- Basic AI analysis of the data (plain-language suggestions)
- Ability to search the web and forums from the device
- Internet access
- Simple, usable interface for a tech

## 1. Requirements & Scope Definition

- Target user (shop tech, mobile tech, DIY?)
- Minimum viable features vs. nice-to-haves
- Form factor (rugged tablet, Raspberry Pi + touchscreen, laptop-based, handheld)
- Supported vehicles (1996+ OBD-II, CAN-focused, etc.)
- Offline capability requirements

## 2. Hardware Platform Selection

- Single-board computer options (Raspberry Pi 4/5, etc.)
- Microcontroller options (ESP32 for more embedded)
- Display, power, enclosure, ruggedization
- OBD-II adapter type (USB ELM327, Bluetooth, Wi-Fi, or native CAN)

## 3. OBD-II Interface & Protocol Research

- ELM327 / STN11xx vs. native CAN (ISO-TP, etc.)
- Libraries (python-obd, others)
- PID lists, DTC reading, freeze frames
- Reliability of cheap clones vs. genuine adapters

## 4. Software Stack & AI Integration

- Language/runtime (Python recommended for rapid start)
- OBD reading layer
- AI options for base model (API-based like Claude/OpenAI vs. local LLM)
- How the AI receives PID/DTC context and returns useful guidance

## 5. User Interface & Tech Workflow

- Dashboard for live data
- DTC list with descriptions
- Simple “Ask AI” or guided next-step interface
- Touch-friendly design for shop use

## 6. Diagnostic Knowledge Base & Flowcharts

- Existing diagnostic flowcharts and how to surface them
- Linking common DTCs or symptom patterns to step-by-step guidance
- Sources for flowchart content

## 7. Web Search & Forum Integration

- On-device or backend search (Google, site-specific forums like TDIClub, Bob Is The Oil Guy, manufacturer forums, Reddit)
- How the AI or UI can suggest and surface relevant search results
- Caching / offline notes for common issues

## 8. Connectivity & Power

- Internet (Wi-Fi, cellular hotspot, Ethernet)
- Power options (vehicle 12V, battery, external)
- Ruggedization and shop environment considerations

## 9. Prototyping & Testing Plan

- Bench testing without a vehicle
- Real-vehicle testing checklist
- Safety notes (read-only first, no clearing codes or active tests until later)

## 10. Open-Source Starting Points & Resources

Key existing projects that closely match the idea:

- OBDium — Rust-based open-source OBD-II tool with a built-in MCP server so AI agents can directly query vehicle data.
- open-mechanic — OBD-II adapter + Claude API for plain-English diagnosis and repair guides.
- Automotive-LLM-Systems — Local AI + OBD-II on Raspberry Pi.
- Various Raspberry Pi + ELM327 + python-obd projects (PiOBD, PiGaugeOBD, OnBoardPi, etc.).
- Libre Diagnostics roadmap (Raspberry Pi gateway focus).

## 11. Bill of Materials & Cost Estimate (Base)

- Core parts list and rough cost ranges for the chosen platform.

## 12. Next Steps After Base Model

- Local AI, deeper flowchart engine, multi-protocol support, UDS, active tests, logging, multi-vehicle database, etc.

## Also noted

These points are from the working notes and are not in the syllabus above:

- Voice calls to an AI
- Meta glasses integration
- Can GPL-3 licensed software be used together with a proprietary addon?
