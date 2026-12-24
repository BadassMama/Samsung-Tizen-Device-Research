# Samsung Tizen Developer Mode Investigation

## Project overview

This project documents a hands-on investigation of a Samsung Smart TV running Tizen OS. The goal was to understand what developer mode and Samsung's Smart Development Bridge (SDB) make available for device inspection and application management, and to determine whether built-in apps could be safely removed to improve a slow television.

The investigation focused on documented access and device-reported capabilities. It did **not** attempt to exploit the television, bypass access controls, obtain root access, or modify firmware.

## Device and environment

| Item | Observed value |
|---|---|
| Model | Samsung UN43TU7000FXZA |
| Platform | Tizen 5.5 |
| Product version | 4.0 |
| CPU architecture | ARMv7 |
| Vendor | Samsung |
| SDB client | Smart Development Bridge 4.2.36 |
| Device-reported SDB daemon | 2.2.31 |

The TV's reported storage figures during the investigation were approximately 1,319 MB total, 934 MB used, and 385 MB available. These are observations from the device at that time, not a benchmark.

## Work performed

1. Reviewed the TV's available storage and installed-app settings.
2. Removed third-party applications where the TV's normal interface offered an uninstall option.
3. Disabled available startup options, including Autorun Smart Hub, Autorun Last App, and Autorun Samsung TV Plus.
4. Enabled Developer Mode through the TV's Apps interface and configured the host computer's IP address.
5. Installed and used Samsung's SDB command-line tools from Tizen Studio.
6. Connected to the TV over the local network and confirmed that SDB recognized the device.
7. Queried the SDB capability report to identify which debugging and device-management features the TV advertised.

## Connection results

The SDB client successfully connected to the TV. Device discovery and basic connection-state checks confirmed that the device was reachable through SDB.

However, attempts to run simple shell commands returned no visible output in this environment. The connection itself therefore should not be confused with unrestricted shell access.

## SDB capability findings

The TV's `sdb capability` report included the following relevant values:

| Capability | Reported value | What it indicates |
|---|---|---|
| `secure_protocol` | `enabled` | Secure protocol support is enabled. |
| `intershell_support` | `disabled` | The device does not advertise interactive-shell support. |
| `filesync_support` | `pushpull` | File transfer support is advertised. |
| `sdbd_rootperm` | `disabled` | The daemon does not advertise root permissions. |
| `rootonoff_support` | `disabled` | Root on/off control is not advertised. |
| `appcmd_support` | `disabled` | The application-command capability is not advertised. |
| `pkgcmd_debugmode` | `enabled` | Package-command debug mode is advertised. |
| `cpu_arch` | `armv7` | Device architecture reported by SDB. |
| `platform_version` | `5.5` | Tizen platform version reported by SDB. |

The report also showed `profile_name: tv`, `vendor_name: Samsung`, and `device_name: Tizen`.

These capability values describe what the device reported to the SDB client. They are not proof that every corresponding command will work, nor do they establish permission to remove protected system applications.

## Outcome

The investigation established that:

- Developer Mode could be enabled through the TV's settings.
- The TV was reachable over the local network using SDB.
- SDB exposed useful device and capability information.
- The reported capabilities did not indicate root access or interactive-shell support.
- The investigation did not establish a safe, supported method to remove protected Samsung system applications on this model and firmware.

No root access was obtained. No protected system packages were removed. No firmware or system partitions were modified.

## Security and troubleshooting takeaways

This was a useful example of the difference between **device connectivity** and **device privilege**. A debugging interface can recognize a device and expose metadata without granting an administrator a general-purpose shell or elevated permissions.

For device research, capability discovery and careful documentation are valuable first steps. A successful connection should never be treated as authorization to bypass access controls or alter protected components.

## Limitations and possible next steps

This was a focused, single-device investigation. Results may differ across Samsung models, Tizen versions, firmware revisions, and regional configurations.

Potential follow-up work:

- Capture and organize sanitized command output as supporting evidence.
- Compare documented SDB capabilities across another supported Tizen device, if available.
- Investigate the TV's network behavior from a separate monitoring device, focusing on DNS requests and outbound connections without intercepting private user content.
- Compare the Samsung findings with the update, developer, and application-management options available on the household's other smart-TV platforms.

## Evidence

Supporting command output can be added under the repository's `evidence/` directory. Before publishing, review files for personal information, account identifiers, Wi-Fi names, public IP addresses, and other details that should not be shared.
