The bridge is a container image, `ghcr.io/darek-margas/wifi-presence-mqtt`, for `amd64`
and `arm64` (a Raspberry Pi 4 or 5 is plenty). Tags: `latest` (the latest release), `beta`
(the latest beta, for testing what comes next), and each version (`0.1.0`).

It needs a network path to the access points (SSH port 22, or SNMP 161 for Cisco over
SNMP and TP-Link EAP) and to an MQTT broker. It opens no ports itself, except UDP 162
for D-Link DAP instant arrivals (see below).

## With Docker Compose

One folder, three files.

`docker-compose.yml`, the bridge plus a broker of its own:

```yaml
services:
  wifi-presence:
    image: ghcr.io/darek-margas/wifi-presence-mqtt:latest
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./config.yaml:/config/config.yaml:ro
      - ./data:/data                       # visits and today's counts across restarts
    depends_on:
      - mosquitto

  mosquitto:
    image: eclipse-mosquitto:2
    restart: unless-stopped
    command: mosquitto -c /mosquitto-no-auth.conf   # no login: for a trusted LAN only
    ports:
      - "1883:1883"
```

`.env`, settings and passwords (keep it private):

```bash
TZ=Europe/Warsaw                 # "today" counts reset at local midnight
MQTT_HOST=mosquitto
HALLWAY_PASSWORD=secret          # used in config.yaml as ${HALLWAY_PASSWORD}
# HA_DISCOVERY=true
```

`config.yaml`, the access points and devices (see [Configuration](Configuration)):

```yaml
access_points:
  - id: hallway
    area: Hallway
    type: openwrt_ssh
    host: 192.168.1.2
    username: root
    password: ${HALLWAY_PASSWORD}

devices:
  - id: alice_phone
    name: Alice's phone
    mac: 5C:AD:BA:00:00:01
```

Check the configuration, then start:

```bash
docker compose run --rm wifi-presence --check-config
docker compose up -d
docker compose logs -f wifi-presence
```

Watch what it publishes:

```bash
docker compose exec mosquitto mosquitto_sub -v -t 'wifi-presence/#'
```

## D-Link DAP instant arrivals (SNMP traps)

A D-Link DAP reports a client joining with an SNMP trap to UDP port 162, which the
bridge listens on. On the DAP (**Advanced Settings → SNMP**): trap status enabled, trap
server IP = the address of the machine running the bridge.

- **Compose with its own network** (the example above): publish the port,
  `ports: ["162:162/udp"]`. Docker keeps the DAP's address as the sender, which the bridge
  checks against the configured DAPs.
- **`network_mode: host`**: nothing to publish.
- **Not privileged**: opening port 162 needs only the `NET_BIND_SERVICE` capability,
  which Docker gives a container by default; the bridge keeps that one when it drops
  root and nothing else. If your setup drops it (`cap_drop: [ALL]`), add it back with
  `cap_add: [NET_BIND_SERVICE]`, or use `SNMP_TRAP_PORT=1162` with `ports:
  ["162:1162/udp"]`.
- If something on the host already uses UDP 162 (`snmptrapd`), the bridge logs
  *Instant arrivals for … paused (cannot listen for SNMP traps on UDP port 162: Address
  in use)* and polling goes on.

With `LOG_LEVEL=debug` every trap received is logged in full (sender, enterprise, trap
number, variables). The integration's wiki has what the DAP's traps mean:
[D-Link DAP](https://github.com/darek-margas/wifi-association-presence/wiki/D-Link-DAP#instant-arrivals-snmp-traps).

## With a broker you already have

Leave out the `mosquitto` service and `depends_on`, and point the bridge at your broker
in `.env`:

```bash
MQTT_HOST=192.168.1.10
MQTT_USERNAME=wifi-presence
MQTT_PASSWORD=...
```

With Home Assistant's **Mosquitto broker** add-on, create a Home Assistant user for the
bridge (Settings → People → Users) and use its name and password; `MQTT_HOST` is Home
Assistant's address.

TLS: `MQTT_TLS=true`, `MQTT_PORT=8883`, and `MQTT_CA_FILE=/config/ca.pem` with the CA
certificate mounted next to the configuration.

## With plain Docker

```bash
docker run -d --name wifi-presence --restart unless-stopped --env-file .env -v "$PWD/config.yaml:/config/config.yaml:ro" -v "$PWD/data:/data" ghcr.io/darek-margas/wifi-presence-mqtt:latest
```

## Updating

```bash
docker compose pull
docker compose up -d
```

The state in `./data` is kept: visits continue across the update without a false
arrival or departure.

## Data and permissions

`./data` holds `state.json` (sightings, visits, today's counts) and `health.json`. The
container starts as root only to hand `/data` to its own user (uid 1000), then runs the
bridge as that user. If you set your own `user:` in Compose, make `./data` writable for
it (`chown`); the log says so otherwise.

## Without Docker

It is a Python package too (Python 3.12 or newer):

```bash
pip install git+https://github.com/darek-margas/wifi-presence-mqtt
CONFIG_FILE=./config.yaml DATA_DIR=./data MQTT_HOST=localhost wifi-presence-mqtt
```
