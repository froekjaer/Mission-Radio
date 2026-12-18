# Architecture — candidate v0.1

Status: proposed, not independently reviewed.

HF transceiver (USB CAT/audio) and two candidate RTL-SDR receivers (AIS and VHF DSC) feed hardware adapters. A radio resource manager owns tuning, mode, PTT and exclusive transmit leases. Separate protocol adapters feed a common event model, local SQLite store, API and web UI; Signal K is an optional integration. DSC should investigate shared message parsing with separate VHF and MF/HF physical layers. TX must be disabled by default, fail closed on stale state or adapter failure, and require explicit authorization. Never treat AIS identity as proof of DSC capability.

Candidate stack: Raspberry Pi OS Lite ARM64, Hamlib, ALSA, Docker Compose, Python/FastAPI and native DSP where justified. Avoid premature microservices. Validate CPU, memory, USB contention and audio timing on Pi 4 before committing to the stack. Upstream components may run as separate processes subject to license review. No implementation or performance claim is made.
