The bridge is a container image, `ghcr.io/darek-margas/wifi-presence-mqtt`, for `amd64`
and `arm64` (a Raspberry Pi 4 or 5 is plenty). Tags: `beta` (the latest beta), `latest`
(the latest release, once there is one), and each version (`0.1.0b3`).

It needs a network path to the access points (SSH port 22, or SNMP 161 for Cisco over
SNMP) and to an MQTT broker. It opens no ports itself.

## With Docker Compose

One folder, three files.

`docker-compose.yml`, the bridge plus a broker of its own:

```yaml
services:
  wifi-presence:
    image: ghcr.io/darek-margas/wifi-presence-mqtt:beta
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
docker run -d --name wifi-presence --restart unless-stopped --env-file .env -v "$PWD/config.yaml:/config/config.yaml:ro" -v "$PWD/data:/data" ghcr.io/darek-margas/wifi-presence-mqtt:beta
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
