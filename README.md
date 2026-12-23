# Ghost-Watch C2 Terminal — Simulation Workbench

**Deception-workflow demonstrations · telemetry visualization · cryptography experiments**

[![CI](https://github.com/piyyy314/Ghost-Watch-C2-Terminal-advanced-/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/piyyy314/Ghost-Watch-C2-Terminal-advanced-/actions/workflows/ci.yml)
[![CodeQL](https://github.com/piyyy314/Ghost-Watch-C2-Terminal-advanced-/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/piyyy314/Ghost-Watch-C2-Terminal-advanced-/actions/workflows/codeql.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a.svg)](LICENSE)

Ghost-Watch is a React/Express application for exploring C2-style interfaces, deception concepts, telemetry state transitions and cryptography-themed simulations. The backend stores operational state in process memory and returns generated sample data.

> **Important boundary:** this repository is a simulation dashboard. It is not a deployed C2 system, network honeypot, SDR/LoRa controller, missile-defense system, endpoint agent, or cryptographic implementation. Do not interpret its status lights, generated IP addresses, RF values, beacon events or PQC-labelled outputs as measurements from real equipment or networks.

## What is implemented

- **C2-style dashboard:** browser interface backed by an in-memory Express state object. It does not enroll remote agents, execute remote commands or provide a real command-and-control channel.
- **ACTS lure ledger:** creates sample lure records in memory. The trigger endpoint synthesizes an interaction event and sample IP/DNS metadata; it does not write a lure document, receive a DNS callback, resolve an external address or geolocate an actor.
- **Ontology graph:** stores sample nodes and links in process memory.
- **Insider-risk panel:** updates sample profile scores and statuses; it does not perform biometric analysis, revoke real accounts or change identity-provider credentials.
- **CADL state machine:** changes simulation levels and dashboard counters only.
- **RF/LoRa/EW panel:** changes displayed frequency/jamming state and appends logs. It does not access an SDR, LoRa radio, antenna or RF front-end, and it does not transmit or jam.
- **BMD battle lab:** visualizes illustrative scenario calculations. It is not a weapon system, targeting system or operational interception capability.
- **Aether-Mesh decoy panel:** presents simulated decoy-node state; it is not a network-facing honeypot or SCADA emulator.
- **PQC-labelled handshake demo:** generates random byte strings and a SHA-256 digest for display. It does not implement ML-KEM, ECDH, ML-DSA, a hybrid key exchange or a secure shared secret. The labels are illustrative only.
- **Omega reset/restore:** resets or restores in-memory demo state. It does not securely erase host memory, revoke external keys, wipe disks or isolate hardware.

## Gemini / AI provider status

There is currently **no server-side Gemini integration** in this repository: server.ts does not call the Gemini API. The unused @google/genai dependency, GEMINI_API_KEY sample configuration and MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API metadata claim have been removed. AI Studio secrets are not required to run this simulation.

A future AI integration must be added as a separately reviewed server-side feature with caller authentication, strict input limits, rate/concurrency controls, quota handling, tests and no client-side exposure of provider keys.

## Local setup

Requirements: Node.js 20 or 22 and npm.

    git clone https://github.com/piyyy314/Ghost-Watch-C2-Terminal-advanced-.git
    cd Ghost-Watch-C2-Terminal-advanced-
    npm ci
    npm run dev

Open the local URL printed by Vite. The server defaults to port 3000; set PORT if needed.

Production build:

    npm run lint
    npm run build
    npm start

## API behavior

| Endpoint | Behavior |
|---|---|
| GET /api/state | Returns the current in-memory simulation state. |
| POST /api/log | Appends a dashboard log entry. |
| POST /api/acts/deploy | Creates an in-memory sample lure record. |
| POST /api/acts/trigger | Synthesizes a sample lure-interaction event. |
| POST /api/cadl/escalate | Changes the simulated escalation level. |
| POST /api/ontology/isolate | Changes a sample graph-node status. |
| POST /api/insiders/revoke | Changes a sample insider-profile status; no real account is revoked. |
| POST /api/lora/config | Changes simulated RF/LoRa settings only. |
| POST /api/pqc/handshake | Returns illustrative random bytes and a SHA-256 digest, not a PQC handshake. |
| POST /api/system/wipe | Resets in-memory demo state only. |
| POST /api/system/restore | Restores demo state using a hard-coded sample phrase; not a secure recovery mechanism. |

## Security and deployment limitations

- The API currently has no user authentication or per-caller authorization. Do not expose it to an untrusted public network until authentication, rate limiting, request-size limits, CORS policy and abuse controls are implemented and tested.
- State is process-local and is lost on restart. It is not a durable evidence store.
- Sample IP addresses, DNS paths, hardware identifiers, RF frequencies, threat labels and cryptographic outputs are illustrative.
- The sample recovery phrase in the source is public demo data and must never be reused as a real password, seed phrase or key.
- Do not use generated output as incident evidence, compliance evidence or proof of a physical/network event.
- Use the project only for local, authorized research and training.

## License

MIT. See LICENSE.
