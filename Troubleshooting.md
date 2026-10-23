## Where to look

- `docker compose logs -f wifi-presence`: what it does. Problems with an access point
  are logged once when they start and once when they end.
- `LOG_LEVEL=debug` in `.env` (then `docker compose up -d`): also each line an access
  point's change feed reports, whether it asked for a poll, and how long each poll took.
- `docker compose ps`: the health check is *unhealthy* when the last poll round is older
  than three poll intervals, or the broker isn't connected.
- `wifi-presence/ap/<id>/attributes`: the last error of an access point that is
  `offline`.

## Configuration errors

Any problem in the configuration stops the bridge before it connects to anything, with
exit status 1 and every problem listed, each with its place:

```
config error: /config/config.yaml line 14, column 5: access_points[1] (upstairs): unknown key 'caps' for type mikrotik_capsman_ssh (did you mean "cap"?) (its keys: host, port, username, password, cap)
config error: /config/config.yaml line 9, column 5: access_points[0] (hallway): missing required key 'password' for type openwrt_ssh
config error: /config/config.yaml line 20, column 5: access_points[2] (garden): type 'openwrt' is not a known type (did you mean "openwrt_ssh"?)
config error: /config/config.yaml line 12, column 5: access_points[0] (hallway): password: ${HALLWAY_PASSWORD} is not set in the environment
config error: /config/config.yaml line 33, column 5: devices[0] (alice_phone): mac '5C:AD:BA:00:01' is not a MAC address
config error: /config/config.yaml line 27, column 5: devices[1] (bob_phone): id 'alice_phone' is already used (line 25)
config error: /config/config.yaml line 6, column 4: expected <block end>, but found '<block mapping start>' (YAML syntax; check the indentation of this line and the one above)
config error: environment POLL_INTERVAL: 'sixty' is not a whole number of seconds
```

| Message | Fix |
|---|---|
| `YAML syntax` | Usually indentation: list items under `access_points:` start with `  - `, their keys line up under the first key. Tabs aren't allowed. |
| `unknown key` / `unknown section` | A typo; the nearest valid key is suggested. |
| `missing required key` | The type needs it; the [Configuration](Configuration#access-points) table lists each type's keys. |
| `is not set in the environment` | Add the variable to `.env` (or remove `${...}`). |
| `is not a known type` | See the types in [Configuration](Configuration#access-points). UniFi and Omada aren't supported by the bridge yet. |
| `the same access point as ...` | Two entries point at one access point (same host, or same controller and AP name). |
| `the MQTT broker is not set` | `MQTT_HOST` in `.env`, or `mqtt.host` in the file. |

Passwords never appear in these messages. `docker compose run --rm wifi-presence
--check-config` checks a change without stopping the running bridge.

## Messages in the log

| Message | Meaning |
|---|---|
| `Cannot read access point <id>: <reason>` | That access point couldn't be read; it shows `offline`, its devices stay home until the grace period runs out. Check address, login, and that the bridge's machine can reach it. `readable again` follows when it recovers. |
| `No access point readable past the grace period: presence unknown` | None could be read for longer than the grace period: every device is `unknown` until one is readable again. |
| `MQTT broker ... unreachable; retrying` | The broker is down or the address, port or login is wrong. Presence is still tracked meanwhile; everything is republished on reconnect. |
| `Instant arrivals for <id> paused (...)` | The access point's change feed dropped; polling every interval goes on and it reconnects by itself. |
| `Cannot save state to /data/state.json (Permission denied)` | `/data` isn't writable for the bridge's user; see [Installation](Installation#data-and-permissions). Visits won't survive a restart until fixed. |
| `Instant arrivals for <id> paused (cannot listen for SNMP traps on UDP port 162: ...)` | D-Link: the trap port can't be opened (in use, or the capability dropped); see [Installation](Installation#d-link-dap-instant-arrivals-snmp-traps). |
| `Clearing topics of removed devices ...` | Devices or access points were removed from the configuration; their topics are cleared. |

## A device never shows home

- Its MAC: phones use a private MAC per network. Use the one the phone shows in the
  settings of your Wi-Fi network, or turn on `PUBLISH_ALL_CLIENTS` for a moment to see
  every MAC the access points report (`wifi-presence/clients`).
- The access point it's on: is it in the configuration and `online`?

## Someone shows away while at home

The phone dropped off Wi-Fi for longer than the grace period (deep sleep, a coverage
gap). Raise `GRACE_PERIOD` (300-600 s is common), and check `short_drops_today` in the
attributes: frequent drops point to a coverage hole or aggressive power saving.

## Departures take longer than the grace period

A device counts as away once it has been **missing from the access point's list** for
the grace period. When it leaves properly (Wi-Fi turned off, or switched to another
network), it disassociates and drops off the list at once, and away comes after the
grace period plus up to one poll (`POLL_INTERVAL`, a minute): 3-4 minutes with the default `GRACE_PERIOD` of 180 s.

A phone that **walks out of range** says nothing. The access point keeps listing it
until its own inactivity timeout runs out, often around 5 minutes, and the grace period
only starts after that. So walking away can show as away 5-10 minutes later, depending on
the access point, even with a short grace period.

To tell the two apart, turn Wi-Fi off on the phone at home and time how long until it
shows away: that is the grace period plus up to a minute. If walking away takes much
longer, the access point is holding on to the client. Some access points have a client
inactivity (idle timeout) setting that shortens it. [Fast departure](Configuration#fast-departure)
helps where the access point reports clients leaving, as it does when it finally drops
one.
