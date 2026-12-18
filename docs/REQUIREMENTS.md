# Requirements — initial baseline

| ID | Requirement | Acceptance evidence |
|---|---|---|
| MR-001 | Raspberry Pi 4 ARM64, offline core operation | Physical test and resource measurements |
| MR-002 | Hardware-independent USB CAT/audio RX/TX | Adapter contract and hardware tests |
| MR-003 | Concurrent VHF AIS and DSC RX independent of HF | Recorded signals and sustained hardware test |
| MR-004 | MF/HF DSC RX and TX where authorized | Standards traceability, independent vectors, shielded bench tests |
| MR-005 | Shared MMSI registry, provenance, GPS/UTC and separate maritime/amateur identities | Synthetic fixtures and identity isolation tests |
| MR-006 | NAVTEX, weatherfax and other maritime services; amateur modes via modular adapters | Per-mode capability matrix and tests |
| MR-007 | Fail-closed PTT, exclusive TX lease, frequency/mode verification and explicit authorization | Fault injection and independent review |
| MR-008 | Web UI, local event store, API and Signal K integration | Offline integration tests |
| MR-009 | Upstream monitoring, pinned versions, reviewed updates and rollback | CI evidence and rollback exercise |
| MR-010 | English documentation, source attribution, meaningful code comments, SBOM and license review | PR checklist |
| MR-011 | No autonomous distress transmission or response; no live TX during development | Simulator and interlock tests |
| MR-012 | Public repository contains no private station data or secrets | Secret scanning and review |

Exact mode coverage and legal equipment eligibility remain research gates.
