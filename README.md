# Kohler DTV+ — community research archive

Independent, community-run research on the **Kohler DTV+** digital shower
system: the **K-99695** system controller, the **K-99693 / K-99693-P** wall
interfaces, the digital valves, and the peripheral modules.

The DTV+ is discontinued and no longer supported by Kohler. This repo exists
so owners can understand, operate, repair, and — where necessary — replace
parts of a system they own. It consolidates public reverse-engineering work,
original analysis, and pointers to every known community resource.

> **⚠️ Read this before touching a live system.**
>
> - **Scald risk.** Some endpoints move water at up to the configured maximum
>   temperature. Water above **43 °C / 109 °F can scald**. Verify delivered
>   temperature with an independent thermometer after any change.
> - **No authentication.** The controller's HTTP API has **no auth of any
>   kind** and answers anything on the LAN — including endpoints that wipe or
>   brick it. Never expose it beyond a trusted network segment. See
>   [SECURITY-REPORT.md](SECURITY-REPORT.md).
> - **Fragile web server.** Two concurrent HTTP sessions, total; bursting
>   hangs it. Treat **1 request/second** as the ceiling. A wedge needs a
>   manual power cycle.
> - **Firmware operations can brick the unit.** Upload paths have no
>   signature verification; a bad image fails boot CRC. Read
>   [docs/firmware-and-updates.md](docs/firmware-and-updates.md) first.
>
> Not affiliated with, endorsed by, or supported by Kohler Co. Work only on
> equipment you own.

---

## Start here

| I want to…                                                                 | Go to                                                                                                                                              |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Control my shower from code**                                            | [API reference](docs/api-reference.md) + [openapi.yaml](openapi.yaml); then the community integrations in [reference/links.md](reference/links.md) |
| **Fix a misbehaving system**                                               | [Errors & known issues](docs/errors-and-known-issues.md)                                                                                           |
| **Understand the system**                                                  | [System architecture](docs/system-architecture.md) → [Protocols](docs/protocols.md)                                                                |
| **Understand temperature safety** (e.g. before building my own controller) | [Temperature safety](docs/temperature-safety.md)                                                                                                   |
| **Repair or replace the controller hardware**                              | [Controller hardware](docs/controller-hardware.md)                                                                                                 |
| **Know what the wall interface actually is**                               | [Wall interface](docs/wall-interface.md)                                                                                                           |
| **Understand firmware, boot, and updates**                                 | [Firmware & updates](docs/firmware-and-updates.md)                                                                                                 |
| **Get the firmware off my controller**                                     | [research/firmware-extraction.md](research/firmware-extraction.md)                                                                                 |
| **Assess the security posture**                                            | [SECURITY-REPORT.md](SECURITY-REPORT.md)                                                                                                           |

## What's here

```
README.md                        this file
openapi.yaml                     machine-readable CGI API spec
SECURITY-REPORT.md               security findings + owner mitigations
LICENSE                          CC BY 4.0 (original content only — see file)
docs/
  api-reference.md               the CGI HTTP API, endpoint by endpoint
  system-architecture.md         components, buses, and the three protocols
  controller-hardware.md         K-99695 board: ColdFire, NAND, debug headers
  wall-interface.md              K-99693/P touchscreen: variants, link, updates
  protocols.md                   Saturn, DTV+, and Amulet CRC summaries
  firmware-and-updates.md        firmware files, boot flow, the update pipeline
  errors-and-known-issues.md     error model, failure modes, workarounds
  temperature-safety.md          where scald protection actually lives
research/
  firmware-extraction.md         getting the software off the controller
  fcc-filings.md                 the product family's public FCC exhibits
  patents.md                     the DTV+ system patent as documentation
reference/
  links.md                       every external source, annotated
```

## Key findings at a glance

- **The valves protect themselves.** Temperature mixing, over-temperature
  trips, sensor/motor fault detection, and fail-closed behavior all live in
  the valve firmware — the controller only sends setpoints. This makes a
  DIY replacement controller a _safe_ project to attempt, if you reimplement
  the short controller-side list in
  [docs/temperature-safety.md](docs/temperature-safety.md).
- **The controller is a 2012-era embedded Linux-class stack without the
  Linux**: Freescale ColdFire V4 (MCF54416), MQX 3.8 RTOS, RTCS TCP/IP,
  HCC SafeFAT on 256 MB NAND, and a compiled-in web UI. Details in
  [docs/controller-hardware.md](docs/controller-hardware.md).
- **Every controller carries its full firmware inventory on board** in
  `a:\images\` — controller app, both UI images, and the update manifest —
  enumerable over HTTP via `files.cgi`/`files_available.cgi`. The update
  system can also reflash _valve_ firmware.
- **The update pipeline is plaintext FTP** from a Kohler server that has been
  decommissioned (NXDOMAIN) — no DTV+ can ever update again, and the flow is
  interceptable on a LAN you control. See
  [docs/firmware-and-updates.md](docs/firmware-and-updates.md).
- **The K-99693-P wall interface is the Linux-based UI** (software line
  7.44, file-transferred from the controller with MD5 verification), and the
  optional Konnect module is an ARM Linux board with a microSD slot — per
  public FCC exhibits. See [docs/wall-interface.md](docs/wall-interface.md)
  and [research/fcc-filings.md](research/fcc-filings.md).
- **The HTTP server cannot serve the firmware files** — its document root is
  a read-only filesystem compiled into the firmware image. Verified both
  empirically and by source review of MQX 3.8's `httpd`. Extraction paths
  that remain: serial console, BDM debug, or chip-off — all documented in
  [research/firmware-extraction.md](research/firmware-extraction.md).
- **The board has factory debug footprints**: a 26-pin ColdFire BDM header
  (J201), a 4-pin serial console header (J904), and boot-mode controls —
  visible in the public FCC/board photography cataloged in
  [docs/controller-hardware.md](docs/controller-hardware.md).

## Upstream projects

This archive stands on two substantial prior efforts — read them, credit
them, and contribute fixes upstream:

- **[xagon0/Kohler-DTV-Plus](https://github.com/xagon0/Kohler-DTV-Plus)** —
  the deepest hardware and wire-protocol analysis (buses, protocols, boot
  process, NAND recovery, CGI reference).
- **[aaronse/Kohler-DTV-Plus](https://github.com/aaronse/Kohler-DTV-Plus)** —
  a working replacement web interface, the CGI safety classification, and an
  open investigation into mid-shower shutoffs.
- **[timelery/Kohler-DTV-Plus](https://github.com/timelery/Kohler-DTV-Plus)** —
  the original 2017 CGI enumeration.

The full annotated link farm, including the Home Assistant / Hubitat
integrations and Kohler's own public documents, is in
[reference/links.md](reference/links.md).

## Contributing

Corrections and additions via issues/PRs. Please keep two rules: nothing
obtained by attacking someone else's equipment, and no copied vendor material
— link to sources instead (that is how this repo stays up).
