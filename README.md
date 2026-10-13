# GIB2A FrSky ETHOS Turbine Telemetry

GIB2A V26.3.7 is a telemetry-only Lua widget for FrSky ETHOS radios. It displays
turbine and ECU telemetry it never starts, stops, restarts or controls a turbine.

[Lire en français](README_FR.md)

![GIB2A turbine telemetry dashboard](assets/gib2a-widget-preview.png)

[Download GIB2A V26.3.7 for ETHOS Suite](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/download/v26.3.7/GIB2A-Xicoy-ProHub-Widget-V26.3.7-ETHOS-Suite.zip)

> **Important:** Uninstall any previous version of GIB2A before installing V26.3.7.

## Features

- Pilot-readable RPM, EGT, fuel, pump and ECU status dashboard
- Redesigned main dashboard with centralized ECU status and flight timer
- External GIB2A PNG logo
- Adaptive left and right telemetry panels
- Redesigned RPM, EGT, pump and fuel rendering
- Xicoy Basic, Extended and Maximum modes with matching AppID auto-bind
- EnJet DTA auto-bind with preservation of existing manual assignments
- EnJet remaining-fuel calculation with a configurable 2,500 ml default tank capacity
- JetCat Engine 1 auto-bind for 11 telemetry sensors
- JetCat EngState and shutdown-condition decoding
- JetCat FlameOut and Auto-Restart alerts
- Manual source assignment for every supported ECU
- Radio THR conversion from ETHOS `-1024..+1024` to `0..100%`
- ECU THR and Heli/TP RPM sources
- Xicoy Fuel Level After Restart
- Standard, high-contrast and amber themes
- Fixed fuel level callouts at 50% and 25%
- Configurable fuel alerts (defaults: 35% alert, 15% critical)
- Configurable FlameOut and Restart status alarms


## Compatibility

| Brand | ECU status | Manual assignment | Auto-bind | Specific modes |
|---|---|---|---|---|
| Xicoy | Yes | Yes | Yes | Basic, Extended, Maximum |
| EnJet | Yes | Yes | Yes | DTA |
| Linton | Yes | Yes | No | Manual sources |
| KingTech | Yes | Yes | No | Manual sources |
| Swiwin | Yes | Yes | No | Manual sources |
| JetCat | Yes | Yes | Yes | Engine 1 |

GIB2A is an independent project and is not affiliated with the listed
manufacturers. No manufacturer has officially certified this software unless
explicitly stated.
JetMunt compatibility is not claimed because it has not been demonstrated here.

## Installation

For manual installation, download the
[SD package](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/download/v26.3.7/GIB2A-Xicoy-ProHub-Widget-V26.3.7-SD.zip)
and extract it so the radio contains exactly
`SCRIPTS/GIB2A/main.lua` and `SCRIPTS/GIB2A/gib2a_logo_ethos_180.png`, then
reboot the radio and add the `GIB2A` widget.
For ETHOS Suite, use the dedicated
[ETHOS Suite package](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/download/v26.3.7/GIB2A-Xicoy-ProHub-Widget-V26.3.7-ETHOS-Suite.zip). See
[Installation](docs/INSTALLATION.md).

## Configuration and telemetry

Select the ECU brand and telemetry mode, discover sensors in ETHOS, use the
brand-specific auto-bind where available, then verify every assigned source.
Xicoy supports Basic, Extended and Maximum auto-bind. EnJet has a separate DTA
auto-bind. JetCat Engine 1 auto-binding covers 11 sensors. Linton/KAVAN,
KingTech and Swiwin retain manual source assignment.
After restarting an ECU or simulator, restart ETHOS telemetry discovery if values
do not return. See [Configuration](docs/CONFIGURATION.md).

### Sensor responsibilities

- ETHOS discovers and manages standard FrSky telemetry sensors.
- The independent GIB2A SENSOR PACK registers the custom sensors required by
  supported telemetry configurations. It is not included in the TURBINE ZIPs
  and is not required for configurations that use only standard ETHOS sensors
  or sensors already present on the radio.
- GIB2A TURBINE reads existing sources and performs Auto Bind where supported;
  it does not register custom sensors itself.

## Alarms and safety

Fuel display callouts occur at 50% (yellow) and 25% (red); configurable alerts
default to 35% and 15%. FlameOut and Restart alarms detect valid ECU status
transitions after a running state. Restart detection does not restart the engine.
Alarms do not replace pilot monitoring, and manufacturer procedures always take
priority. See the [Disclaimer](docs/DISCLAIMER.md).

## Documentation

- [Project repository](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry)
- [Releases](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases)
- [V26.3.7 release](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/tag/v26.3.7)
- [V26.3.6 release](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/tag/v26.3.6)
- [V26.3.5 release](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/releases/tag/v26.3.5)
- [Compatibility](docs/COMPATIBILITY.md)
- [Configuration](docs/CONFIGURATION.md)
- [Installation](docs/INSTALLATION.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [V26.3.7 release notes](docs/release-notes/V26.3.7.md)
- [V26.3.6 release notes](docs/release-notes/V26.3.6.md)
- [V26.3.5 release notes](docs/release-notes/V26.3.5.md)
- [Xicoy ProHub - FrSky Sensor ID Reference](docs/references/GIB2A_Xicoy_ProHub_FrSky_Sensor_ID_Reference.pdf)
- [JetCat - FrSky Sensor ID Reference](docs/references/GIB2A_JetCat_FrSky_Sensor_ID_Reference.pdf)
- [Contributing](docs/CONTRIBUTING.md)

Report problems through [GitHub Issues](https://github.com/GIB2A/GIB2A-FrSky-ETHOS-Turbine-Telemetry/issues).
