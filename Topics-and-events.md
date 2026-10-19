Everything is under the topic prefix, `wifi-presence` by default. **State topics are
retained**: a client that subscribes later gets the current state at once. **Events are
not**: they are for reacting to a change as it happens.

## The bridge

| Topic | Payload |
|---|---|
| `wifi-presence/status` | `online` while the bridge runs, `offline` when it stops (and as its last will if it dies) |

## Each device

`<id>` is the device's id from the configuration.

| Topic | Payload | Example |
|---|---|---|
| `wifi-presence/device/<id>/state` | `home`, `not_home` or `unknown` | `home` |
| `wifi-presence/device/<id>/access_point` | id of the access point it is on; empty while away | `hallway` |
| `wifi-presence/device/<id>/home_since` | start of the current visit; empty while away | `2026-10-20T07:41:05+00:00` |
| `wifi-presence/device/<id>/away_since` | when it was declared away; empty while home | `2026-10-20T08:15:00+00:00` |
| `wifi-presence/device/<id>/attributes` | JSON, below | |

`unknown` means no access point could be read for longer than the grace period: the
bridge can't tell, so it doesn't claim anyone left.

Attributes while home:

```json
{
  "mac": "5C:AD:BA:00:00:01",
  "name": "Alice's phone",
  "access_point": "hallway",
  "access_point_name": "Hallway",
  "area": "Hallway",
  "ssid": "Home",
  "band": "5GHz",
  "signal": -58,
  "signal_unit": "dBm",
  "quality": 84,
  "last_seen": "2026-10-20T08:12:00+00:00",
  "home_since": "2026-10-20T07:41:05+00:00",
  "roams_today": 3,
  "short_drops_today": 0,
  "late_roams_today": 1
}
```

While away: `mac`, `name`, the counts, `last_seen` and `away_since`.

- `quality` is 0-100 for every type (-100 dBm is 0, -50 dBm is 100); `signal` is the
  access point's own value, in `signal_unit` (`dBm`, or `%` for D-Link).
- `roams_today`: moves to another access point; `short_drops_today`: vanished and came
  back within the grace period (a coverage hole or aggressive power saving);
  `late_roams_today`: a move that gained about 15 dB (it stayed too long on a far
  access point). They restart at local midnight (`TZ`).

## Each access point

| Topic | Payload |
|---|---|
| `wifi-presence/ap/<id>/state` | `online` (read in the last poll) or `offline` |
| `wifi-presence/ap/<id>/attributes` | JSON, below |

```json
{
  "name": "Hallway",
  "type": "openwrt_ssh",
  "area": "Hallway",
  "model": "Netgear R7800",
  "firmware": "OpenWrt 24.10.4",
  "hardware": "qualcommax/ipq806x",
  "uptime_seconds": 1209600,
  "cpu_percent": null,
  "memory_percent": 31,
  "last_boot": "2026-10-06T08:00:00+00:00",
  "clients": 7,
  "clients_by_band": {"2.4GHz": 2, "5GHz": 5},
  "average_signal_quality": 71,
  "weak_clients": 1
}
```

While offline the attributes hold `error` with the reason, e.g.
`"error": "192.168.1.2: ConnectionRefusedError(...)"`.

## Events

`wifi-presence/event`, not retained, JSON:

```json
{"event": "arrived", "device": "alice_phone", "name": "Alice's phone", "access_point": "hallway", "at": "2026-10-20T07:41:05+00:00"}
{"event": "roamed", "device": "alice_phone", "name": "Alice's phone", "access_point": "bedroom", "from": "hallway", "at": "2026-10-20T21:02:40+00:00"}
{"event": "left", "device": "alice_phone", "name": "Alice's phone", "access_point": "hallway", "at": "2026-10-20T08:15:00+00:00"}
```

- `left` comes when the grace period runs out, not when the phone disconnects.
- Going to or from `unknown` (an outage, or the first start without saved state) is no
  event: the device wasn't seen arriving or leaving.
- After a restart, a device that arrived while the bridge was stopped gets `arrived`;
  one that stayed home gets nothing.

## Every client (optional)

With `PUBLISH_ALL_CLIENTS=true`, `wifi-presence/clients` (retained) lists every client
seen in the latest poll, useful to find a device's MAC:

```json
{"at": "2026-10-20T08:12:00+00:00", "clients": [
  {"mac": "5C:AD:BA:00:00:01", "access_point": "hallway", "ssid": "Home", "band": "5GHz", "signal": -58, "signal_unit": "dBm"}
]}
```

It includes neighbours' and guests' devices; leave it off unless you need it.

## Removed devices and access points

When a device or access point is removed from the configuration, its retained topics
are cleared at the next start (an empty retained message), so nothing stale stays on the
broker.
