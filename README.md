# Samsung Tizen Device Research

A hands-on investigation of Samsung Tizen OS, Smart Development Bridge (SDB) connectivity, developer-mode capabilities, and firmware access restrictions.

## Project overview

This project documents a practical investigation into a Samsung Smart TV that was experiencing performance issues. The goal was to determine what could be inspected and managed through Samsung's developer tooling, and whether built-in applications could be safely removed.

The work focused on understanding the boundary between device connectivity and device privileges—not bypassing that boundary.

## Device under investigation

| Detail | Value |
|---|---|
| Model | Samsung UN43TU7000FXZA |
| Operating system | Tizen 5.5 |
| Product version | 4.0 |
| Architecture | ARMv7 |
| SDB client | 4.2.36 |

## Tools and techniques

- **Samsung Smart Development Bridge (SDB):** Connected to the TV over the local network and queried device capabilities.
- **Tizen Studio command-line tools:** Provided the SDB client used during the investigation.
- **Developer Mode:** Enabled through the TV's application settings to permit the developer connection.
- **Capability enumeration:** Reviewed the device-reported SDB feature flags to understand available access.

## Key findings

- Developer Mode could be enabled and the TV could be reached over the local network using SDB.
- SDB successfully identified the device and returned capability information.
- The device reported `intershell_support: disabled`, `sdbd_rootperm: disabled`, and `rootonoff_support: disabled`.
- Basic shell-command attempts returned no visible output in the tested environment.
- The investigation did not identify a safe, supported method to remove protected system applications on this model and firmware.

**Main takeaway:** A successful debugging connection does not automatically grant shell access, root privileges, or permission to modify protected system components.

## Documentation

- [Samsung Tizen Developer Mode Investigation](documentation/samsung-tizen-developer-investigation.md) — device details, methodology, SDB capability findings, results, and limitations.

## Evidence

The `evidence/` directory contains supporting records from the investigation:

- [SDB capability report](evidence/sdb-capabilities.txt) — device-reported SDB feature flags.
- [Device information](evidence/device-information.txt) — model, platform, firmware, and tool details.
- [SDB connection and command results](evidence/sdb-connection.txt) — connection checks and observed command behavior.
- [Evidence directory](evidence/) — supporting files and device photographs.

## Scope and safety

This was a limited investigation of one television and one reported firmware/platform configuration. No root access was obtained, no protected system packages were removed, and no firmware or system partitions were modified.

Findings may differ across Samsung models, firmware revisions, and regional configurations. Any future testing should remain within authorized device access and documented capabilities.

## Future work

- Compare SDB capability reports across additional Tizen devices, if available.
- Explore smart-TV network behavior using DNS and outbound-connection metadata.
- Compare platform-level device-management and privacy controls across smart-TV operating systems.

---

This repository is a technical learning and documentation project focused on device administration, access controls, and consumer IoT security.
