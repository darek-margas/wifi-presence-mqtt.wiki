**wifi-presence-mqtt** publishes over MQTT who is home, on which access point (so in
which room), and since when, from your Wi-Fi access points' own lists of connected
clients. It runs as a small container and works with anything that speaks MQTT:
Node-RED, openHAB, ioBroker, Domoticz, Home Assistant.

A phone stays connected to Wi-Fi while it sleeps, so presence from the access points
doesn't flap the way ping or ARP based presence does. The rules that decide home and
away are the same as the Home Assistant integration
[Wi-Fi Association Presence](https://github.com/darek-margas/wifi-association-presence),
from the shared library
[wifi-ap-associations](https://github.com/darek-margas/wifi-ap-associations).

**Status:** beta. Supported access points: OpenWrt, MikroTik RouterOS (also CAPs via
CAPsMAN), D-Link DAP, Cisco Catalyst 9800 (SSH or SNMP), UniFi and TP-Link Omada
(through their controllers), and standalone TP-Link EAP (SNMP). Omada and the EAP are
experimental.

## Pages

- [Installation](Installation): Docker Compose, an existing broker, updating.
- [Configuration](Configuration): every setting, every access point type, examples.
- [Topics and events](Topics-and-events): what is published, with examples.
- [Home Assistant](Home-Assistant): MQTT discovery, and when to use the integration
  instead.
- [Node-RED](Node-RED): flows for arrivals, rooms and events.
- [Troubleshooting](Troubleshooting): error messages, logs, health.

## Elsewhere

- [README](https://github.com/darek-margas/wifi-presence-mqtt#readme) and
  [releases](https://github.com/darek-margas/wifi-presence-mqtt/releases)
- Access point setup (accounts, permissions, what each type reads): the integration's
  wiki, e.g. [OpenWrt](https://github.com/darek-margas/wifi-association-presence/wiki/OpenWrt),
  [MikroTik](https://github.com/darek-margas/wifi-association-presence/wiki/MikroTik-RouterOS),
  [Cisco 9800](https://github.com/darek-margas/wifi-association-presence/wiki/Cisco-Catalyst-9800),
  [D-Link DAP](https://github.com/darek-margas/wifi-association-presence/wiki/D-Link-DAP),
  [TP-Link EAP](https://github.com/darek-margas/wifi-association-presence/wiki/TP-Link-EAP).
  The access point side is the same for the bridge.
- [Issues](https://github.com/darek-margas/wifi-presence-mqtt/issues): bugs and
  questions.
