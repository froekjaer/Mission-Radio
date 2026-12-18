# Initial risk assessment

Qualitative provisional assessment; residual risks are unverified.

| ID | Risk | Initial severity | Proposed control | Status |
|---|---|---|---|---|
| R01 | Unintended RF or distress transmission | Critical | Default TX disabled, physical isolation, explicit authorization, watchdog, independent review | Open |
| R02 | Incorrect MMSI, frequency or position | High | Provenance, validation, readback, freshness checks, operator confirmation | Open |
| R03 | False confidence in experimental GMDSS functions | Critical | Clear experimental labeling; retain approved equipment | Open |
| R04 | Missed DSC/AIS due to USB contention or overload | High | Separate receiver evaluation, monitoring, replay and endurance tests | Open |
| R05 | Upstream regression or supply-chain compromise | High | Pinned revisions, SBOM, reviewed updates, rollback | Open |
| R06 | Incompatible licenses | High | Component-level license inventory and review before reuse | Open |
| R07 | Public disclosure of station data or credentials | High | Synthetic fixtures, local secrets, redaction and scanning | Open |
| R08 | Agent cost or duplicated work | Medium | Zero incremental budget, scoped tasks and shared handover | Open |

No residual risk is accepted by this document. Owner approval and evidence are required before live RF operation.
