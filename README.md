# ReToon ESPHome

ESPHome configurations for [ReToon](https://github.com/ToonSoftwareCollective/ReToon-images),
the replacement system for the Toon thermostat.

## ReToon repositories

| Repository | What is in it |
|---|---|
| [ReToon](https://github.com/ToonSoftwareCollective/ReToon) | The setup app for the original Toon software: installs ReToon on a rooted Toon 2 or Toon 1. Start here. Issues and ideas for ReToon go here too. |
| [ReToon-images](https://github.com/ToonSoftwareCollective/ReToon-images) | ReToon itself: one release per version with the system images that the setup app installs and the Toon's own updates download, plus the documentation and the source. |
| [ReToon-apps](https://github.com/ToonSoftwareCollective/ReToon-apps) | Apps that run on ReToon and draw their own card on the screen, installed from the Toon's web interface. Also how to write your own app. |
| **ReToon-esphome** (this one) | ESPHome configurations to use with ReToon, such as OpenTherm over WiFi for the boiler. The Toon's web interface makes the configuration that uses them. |

## OpenTherm over WiFi

An ESP32 or ESP8266 with an OpenTherm adapter at the boiler, running ESPHome,
instead of the Toon's boiler module and its cable. The Toon keeps doing the
thermostat work and talks to the ESP over the network (ESPHome native API,
encrypted).

You will not need to write the configuration yourself: ReToon's web interface
makes a short one for your adapter, with its own encryption key, that uses the
package in this repository:

```yaml
packages:
  retoon: github://ToonSoftwareCollective/ReToon-esphome/opentherm.yaml@v2
```

ReToon supports it from 1.65 (Thermostat → Installation, Connection,
"Wireless: OpenTherm over WiFi (ESPHome)"); version 2 of the package, with
the hot water setpoint and cooling, from ReToon 1.71. Tell us how it works
with your boiler or heat pump (an issue here).

| Version | What changed |
| --- | --- |
| `v2` | Hot water setpoint set by the Toon, written to the boiler only when it changes. Cooling (switch and level). Readings passed on when they change, otherwise once a minute. "On off control type" without a slash. |
| `v1` | First version (ReToon 1.65). |

### What the ESP does

- It is the OpenTherm master for the boiler, as the Toon's boiler module is.
- The Toon sets the heating switch and the flow setpoint every minute. Five
  minutes without that (the Toon off, WiFi gone) and the ESP stops asking
  for heat and cooling; hot water and the boiler's own frost protection keep
  working.
- At start it asks for no heat until the Toon does.
- The hot water setpoint ("Hot water target") is set by the Toon and written
  to the boiler only once per change: ESPHome's OpenTherm component writes
  what it controls in every round, and boilers keep this setting in memory
  that wears out, so in the other rounds the write is turned into a read
  (`before_send`). The maximum flow temperature is only read.
- Cooling ("Cooling" and "Cooling level") for a heat pump that cools over
  OpenTherm; the Toon decides.
- Its readings (water temperatures, pressure, modulation, flame, faults,
  counters) go to the Toon, which shows them and passes them on to Home
  Assistant. The ESP asks the boiler several times a second, but passes a
  reading on only when it changes, and otherwise once a minute. The ESP can
  be added to Home Assistant as well to watch it; a change made there is
  overwritten by the Toon within a minute.
- `temperature.yaml` (optional, added by the web interface when ticked): a
  1-wire temperature sensor (DS18B20) on the adapter, as "Module
  temperature". The Toon passes it on to Home Assistant. It switches on the
  OpenTherm hub's `sync_mode`, as ESPHome advises with a Dallas sensor: the
  sensor's reading switches interrupts off, which would otherwise disturb
  OpenTherm messages.
