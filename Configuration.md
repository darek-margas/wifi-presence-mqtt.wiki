Two parts:

- **Environment variables** for the broker, the presence settings, credentials and the
  log level. In Compose they go in `.env`.
- **A YAML file**, `/config/config.yaml`, for the access points and devices. `${NAME}`
  in it is replaced by the environment variable `NAME`, so passwords stay out of it.

A setting may be given in both places; the environment wins, and the log says so once
at start. Any variable `X` can come from a file instead: `X_FILE=/run/secrets/x` (Docker
secrets).

The whole configuration is checked before anything connects; any problem stops the
bridge with every error listed (see [Troubleshooting](Troubleshooting#configuration-errors)).
Check a change without restarting:

```bash
docker compose run --rm wifi-presence --check-config
```

## Settings

| Environment | File | Default | |
|---|---|---|---|
| `MQTT_HOST` | `mqtt.host` | (required) | broker address |
| `MQTT_PORT` | `mqtt.port` | `1883` | |
| `MQTT_USERNAME` | `mqtt.username` | none | |
| `MQTT_PASSWORD` | `mqtt.password` | none | |
| `MQTT_TOPIC_PREFIX` | `mqtt.topic_prefix` | `wifi-presence` | change it to run two bridges on one broker |
| `MQTT_CLIENT_ID` | `mqtt.client_id` | `wifi-presence-mqtt` | must differ between two bridges |
| `MQTT_TLS` | `mqtt.tls` | `false` | |
| `MQTT_CA_FILE` | `mqtt.ca_file` | system CAs | |
| `GRACE_PERIOD` | `presence.grace_period` | `180` | seconds a device may be missing before it counts as away (30-86400) |
| `POLL_INTERVAL` | `presence.poll_interval` | `60` | seconds between reads of every access point (10-3600) |
| `INSTANT_ARRIVALS` | `presence.instant_arrivals` | `true` | MikroTik and OpenWrt: poll as soon as a client joins |
| `PUBLISH_ALL_CLIENTS` | `presence.publish_all_clients` | `false` | also publish every client seen, neighbours' phones included |
| `FAST_DEPARTURE` | `presence.fast_departure` | `0` (off) | see [Fast departure](#fast-departure) |
| `SNMP_TRAP_PORT` | `presence.snmp_trap_port` | `162` | where D-Link DAPs' SNMP traps arrive, see [Installation](Installation#d-link-dap-instant-arrivals-snmp-traps) |
| `HA_DISCOVERY` | `homeassistant.discovery` | `false` | see [Home Assistant](Home-Assistant) |
| `HA_DISCOVERY_PREFIX` | `homeassistant.discovery_prefix` | `homeassistant` | |
| `LOG_LEVEL` | | `info` | `debug`, `info`, `warning`, `error` |
| `TZ` | | UTC | local midnight resets the "today" counts |
| `CONFIG_FILE` | | `/config/config.yaml` | |
| `DATA_DIR` | | `/data` | |

Booleans accept `true`/`false`, `yes`/`no`, `on`/`off`, `1`/`0`.

## Access points

```yaml
access_points:
  - id: hallway            # required: letters, digits, - and _ ; used in topics
    name: Hallway          # optional: shown name, else what the access point reports
    area: Hallway          # optional: published with the devices on it
    type: openwrt_ssh      # required
    host: 192.168.1.2      # the type's own keys follow
    username: root
    password: ${HALLWAY_PASSWORD}
```

| `type` | Keys (default) | Notes |
|---|---|---|
| `openwrt_ssh` | `host`, `port` (22), `username` (root), `password` | Any OpenWrt with its standard hostapd. Instant arrivals. |
| `mikrotik_ssh` | `host`, `port` (22), `username`, `password` | RouterOS access points and routers, `wifi` and `wireless` packages. Instant arrivals. |
| `mikrotik_capsman_ssh` | `host`, `port` (22), `username`, `password`, `cap` | One entry per CAP, all with the CAPsMAN controller's address and login; `cap` is the CAP's identity. Instant arrivals. |
| `dlink_dap_ssh` | `host`, `port` (22), `username`, `password` | D-Link DAP access points (SSH console). Signal in %. Instant arrivals through SNMP traps (set the DAP's trap server to the bridge's host). |
| `cisco_wlc_ssh` | `host`, `port` (22), `username`, `password`, `ap_name` | One entry per AP of a Catalyst 9800 controller, with the controller's address. |
| `cisco_wlc_snmp` | `host`, `port` (161), `ap_name`, `snmp_version` (`v2c`), `community`; or for v3 `username`, `auth_key`, `auth_protocol`, `priv_key`, `priv_protocol` | The same over SNMP. |
| `tplink_eap_snmp` | `host`, `port` (161), `snmp_version` (`v2c`), `community`; or for v3 `username`, `auth_key`, `auth_protocol`, `priv_key`, `priv_protocol` | TP-Link EAP running standalone (no Omada controller), **experimental** (0.1.0b5). Presence and which AP only: no SSID, band or signal. |
| `unifi_network` | `host`, `port` (443), `username`, `password`, `site` (`default`), `verify_ssl` (`no`), `ap_mac` | One entry per UniFi AP, all with the controller's address and a local account (8443 for a self-hosted Network application); `ap_mac` is the AP's MAC as the controller shows it. Entries of one controller share one login. Instant arrivals from the controller's events. |
| `omada_network` | `host`, `port` (443), `username`, `password`, `site` (`Default`), `verify_ssl` (`no`), `ap_mac` | One entry per EAP of an Omada controller (version 5 or later; 8043 for the software controller), **experimental**. |

What each type needs on the access point (a read-only account, permissions, SNMP
views) is in the integration's wiki, per type: see [Home](Home#elsewhere).

Every key is checked: unknown keys are errors (with the nearest valid one suggested),
required ones must be there, ports must be numbers, choices must be one of the listed
values, and the same physical access point can't be listed twice.

## Devices

```yaml
devices:
  - id: alice_phone        # required: used in topics
    name: Alice's phone    # optional
    mac: 5C:AD:BA:00:00:01 # required; any spelling (5c-ad-ba-..., 5cad.ba00.0001)
```

Topics use the `id`, not the MAC, so when a device's MAC changes (a new phone, a
private Wi-Fi address) only the `mac:` line changes and your flows keep working.

Phones use a private (random) MAC per Wi-Fi network by default. It stays the same for
your network unless the phone is set to rotate it; turn rotation off for your home
network, or use the MAC the phone shows for it (Wi-Fi settings of that network).

## A complete example

```yaml
mqtt:
  host: mosquitto
  password: ${MQTT_PASSWORD}

presence:
  grace_period: 180

homeassistant:
  discovery: false

access_points:
  - id: hallway
    area: Hallway
    type: openwrt_ssh
    host: 192.168.1.2
    username: root
    password: ${HALLWAY_PASSWORD}
  - id: upstairs
    area: Bedroom
    type: mikrotik_capsman_ssh
    host: 192.168.1.1
    username: presence
    password: ${MIKROTIK_PASSWORD}
    cap: ap_upstairs
  - id: garden
    area: Garden
    type: cisco_wlc_snmp
    host: 192.168.1.20
    ap_name: AP01
    community: ${CISCO_COMMUNITY}

devices:
  - id: alice_phone
    name: Alice's phone
    mac: 5C:AD:BA:00:00:01
  - id: bob_phone
    name: Bob's phone
    mac: 5C:AD:BA:00:00:02
```

## Fast departure

Off by default. Departures normally wait for the grace period, because phones leave
Wi-Fi and come back all the time. With `FAST_DEPARTURE=60`, when an access point reports
that a client left it (OpenWrt, D-Link DAP and UniFi do; MikroTik, Cisco and TP-Link
don't, so it changes nothing for them), a device missing from it in the next poll is away 60 s after the report instead of after the grace
period. The report doesn't say which client left, so a device that drops off for longer
than that and comes back (power saving, a reconnect) shows away in between. Keep it well
above how long your devices drop off (`short_drops_today` in the attributes shows how
often they do).

## Presence rules

- A device is **home** while any access point lists it, and **away** once it has been
  missing for the grace period.
- A device on two access points (while roaming) goes to the one with the stronger signal.
- An access point that can't be read keeps its devices home until the grace period
  runs out; if none can be read for longer than that, every device is **unknown**.
- A visit (`home_since`) survives short drops and bridge restarts.
