With MQTT discovery on, Home Assistant creates the entities by itself through its
**MQTT** integration. Nothing else to install in Home Assistant.

```bash
HA_DISCOVERY=true
```

(or `homeassistant: {discovery: true}` in the file). The bridge must use the same broker
as Home Assistant, e.g. the **Mosquitto broker** add-on (see
[Installation](Installation#with-a-broker-you-already-have)).

## Entities

Per tracked device, all on one Home Assistant device named after it:

| Entity | State |
|---|---|
| device tracker | `home` / `not_home`; unknown during an outage; the [attributes](Topics-and-events#each-device) as its attributes |
| Access point | the access point's name |
| Area | the access point's area from the configuration |
| Home since | timestamp of the current visit |
| Signal quality | 0-100 % (diagnostic) |
| Roams today, Short drops today | counts since midnight (diagnostic) |

Per access point, on a device with its model and firmware (and the configured area
suggested):

| Entity | State |
|---|---|
| Connectivity | on while it could be read |
| Clients | devices connected |
| Average signal quality | 0-100 % (diagnostic) |

And the bridge's own device with **Status** (connectivity). When the bridge stops, all
the other entities become *unavailable*.

Removing a device or access point from the configuration, or turning discovery off,
removes its entities from Home Assistant at the next start.

## Bridge or integration?

The Home Assistant integration
[Wi-Fi Association Presence](https://github.com/darek-margas/wifi-association-presence)
does the same inside Home Assistant, with the same rules:

| | Integration | Bridge with discovery |
|---|---|---|
| Setup | in Home Assistant's UI | a container and a YAML file |
| Access point types | the same | the same |
| Instant arrivals from D-Link DAPs | traps to Home Assistant | traps to the bridge's host |
| Area | from the access point's device in Home Assistant | from the configuration |
| Other consumers (Node-RED, openHAB) | no | the same topics |
| Runs on | the Home Assistant host | any machine that reaches the access points |

Use the bridge when Home Assistant isn't the only consumer, or the access points are
only reachable from another machine. Don't track the same devices with both: you'd get
two trackers per device.

Both were run side by side for the 0.1.0 release (five D-Link DAPs, five tracked
devices, the bridge's devices renamed so the two sets of trackers didn't collide): every
tracker, access point, area and client count matched. A DAP polled by both sees twice
the SSH logins in its log.
