Red Reactor is configured via a YAML file (default: `config.yaml`). A fully annotated example is available in the repository at [`extras/config.yaml`](https://github.com/mreditor97/redreactor/blob/master/extras/config.yaml).

Download it to get started:

```bash
curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/config.yaml \
  -o config.yaml
```

---

## MQTT

```yaml
mqtt:
  broker: 192.168.1.100   # MQTT broker IP or hostname
  port: 1883               # Default MQTT port
  user: your_username
  password: your_password
  version: 5               # Protocol version: 3 or 5
  client_id: Red Reactor
  base_topic: redreactor   # Root prefix for all MQTT topics
  transport: tcp
  timeout: 120
  exit_on_fail: true       # Exit if the broker is unreachable on startup
```

| Key | Default | Description |
|---|---|---|
| `mqtt.broker` | `127.0.0.1` | MQTT broker address |
| `mqtt.port` | `1883` | MQTT broker port |
| `mqtt.version` | `3` | Protocol version (`3` = MQTTv3.1.1, `5` = MQTTv5) |
| `mqtt.base_topic` | `redreactor` | Root topic prefix |
| `mqtt.exit_on_fail` | `true` | Exit the service if the broker is unreachable |

---

## Hostname

Controls the device name used in MQTT topics and the Home Assistant device registry.

```yaml
hostname:
  name: redreactor-pi     # Slug — used in MQTT topics, e.g. redreactor/redreactor-pi/state
  pretty: Red Reactor Pi  # Human-readable name shown in Home Assistant
```

The `name` must be unique if you are running multiple Red Reactor devices on the same broker.

---

## Home Assistant

```yaml
homeassistant:
  discovery: true           # Publish MQTT discovery messages for auto-discovery
  topic: homeassistant      # HA discovery topic prefix
  discovery_interval: 120   # Re-publish discovery config every N seconds
  expire_after: 120         # Seconds before HA marks a sensor unavailable
```

| Key | Default | Description |
|---|---|---|
| `homeassistant.discovery` | `true` | Enable MQTT auto-discovery |
| `homeassistant.topic` | `homeassistant` | HA discovery topic prefix |
| `homeassistant.discovery_interval` | `120` | Re-publish interval (seconds) |
| `homeassistant.expire_after` | `120` | Sensor expiry timeout (seconds) |

---

## System Commands

How the device is shut down or restarted, by the Shutdown and Restart buttons, the MQTT commands, or a low battery shutdown.

```yaml
system:
  shutdown: ""   # Empty (the default) chooses automatically
  restart: ""
```

Left empty, the method is chosen automatically:

| Running as | Shutdown | Restart |
|---|---|---|
| The Home Assistant add-on (the Supervisor sets `SUPERVISOR_TOKEN`) | Supervisor API `POST /host/shutdown` | Supervisor API `POST /host/reboot` |
| root | `shutdown 0 -h` | `shutdown 0 -r` |
| any other user | `sudo shutdown 0 -h` | `sudo shutdown 0 -r` |

A command that is set is run as it is, without a shell. The one exception is `ha host shutdown`, `ha host restart` or `ha host reboot` under the Supervisor, which is sent to the Supervisor API instead, so the `ha` CLI isn't needed. The method in use for each is logged at start-up, for example ``The shutdown will use `sudo shutdown 0 -h`, chosen automatically``.

When it runs through `sudo` (the default on Linux, where the service runs as the `redreactor` user), the user must have a sudoers rule for `/sbin/shutdown`. See the [Ubuntu / Standard Linux OS](Linux) guide for setup details.

---

## Logging

```yaml
logging:
  console: INFO     # Log level for stdout: DEBUG, INFO, WARNING, ERROR, CRITICAL
  file: WARNING     # Log level for the log file
```

---

## INA219 Sensor

These values should match your Red Reactor hardware revision. The defaults are correct for the standard Red Reactor board.

```yaml
ina:
  address: 0x40         # I2C address of the INA219
  shunt_ohms: 0.05      # Shunt resistor value
  max_expected_amps: 5.5
  monitor_interval: 5   # How often to read the sensor (seconds)
```

`ina.monitor_interval` is set here only. It can't be changed from Home Assistant or the command topic.

---

## Battery

Optional. Left out, the defaults below are used.

```yaml
battery:
  internal_resistance: 35   # mΩ, 0 turns the load correction off
  average_readings: 6       # Readings averaged for the battery level, 1 turns it off
  shutdown_readings: 3      # Low readings in a row before the low battery shutdown
  report_level_change: 5    # Level change (points) reported straight away, 0 turns it off
  # curve:                  # [resting voltage, level %] pairs, left out uses a straight line
  #   - [2.80, 0]
  #   - [4.16, 100]
```

| Key | Default | Description |
|---|---|---|
| `battery.internal_resistance` | `35` | Battery internal resistance in mΩ, used to correct the voltage for the sag under load. `0` turns it off |
| `battery.average_readings` | `6` | Monitor readings averaged for `battery_level` (30 seconds at the default `ina.monitor_interval`), `1` to `100`. `1` turns it off |
| `battery.shutdown_readings` | `3` | Readings in a row at or below `battery_warning_threshold`, on battery, before the low battery shutdown starts, so a brief voltage dip can't trigger it. `1` to `20` |
| `battery.report_level_change` | `5` | Percentage points `battery_level` must move to be reported straight away, rather than at the next `report_interval`. `0` turns it off |
| `battery.curve` | none | Pairs of `[resting voltage, level %]`, with rising voltages, mapping voltage to battery level. Left out, a straight line between `battery_voltage_minimum` and `battery_voltage_maximum` is used. See [`extras/config.yaml`](https://github.com/mreditor97/redreactor/blob/master/extras/config.yaml) for a Samsung INR18650-35E example |

`battery.average_readings` and `battery.shutdown_readings` are set here only. They can't be changed from Home Assistant or the command topic.

---

## MQTT Topics

Once running, the service publishes to the following topics (using the configured `base_topic` and `hostname.name`):

| Topic | Description |
|---|---|
| `redreactor/{name}/state` | JSON payload with all sensor readings |
| `redreactor/{name}/status` | `online` or `offline` |
| `redreactor/{name}/set/{command}` | Inbound command topic |

### State Payload

```json
{
  "voltage": 4.164,
  "current": -2.1799,
  "power": 0.009,
  "battery_level": 100,
  "external_power": "ON",
  "charging": "OFF",
  "cpu_temperature": 49.1,
  "under_voltage": "OFF",
  "throttled": "OFF",
  "battery_warning_threshold": 10,
  "battery_voltage_minimum": 2.9,
  "battery_voltage_maximum": 4.2,
  "report_interval": 60,
  "battery_capacity": 3000,
  "battery_time_remaining": null
}
```

The CPU stat sensor has been replaced by the `under_voltage` and `throttled` binary sensors. After 3 INA219 reads in a row have failed (such as a loose connection), `voltage`, `current`, `power`, `battery_level`, `external_power`, `charging` and `battery_time_remaining` are sent as `null` (unknown in Home Assistant) until a read works again.

`report_interval` defaults to `60` seconds. An existing database file keeps the interval saved in it. Battery level changes (see `battery.report_level_change`) and charging starting or stopping are reported straight away.

### Commands

Send a JSON value to `redreactor/{name}/set/{command}`:

| Command | Type | Description |
|---|---|---|
| `battery_warning_threshold` | integer | Warn and publish immediately below this % |
| `battery_voltage_minimum` | float | Shutdown threshold voltage |
| `battery_voltage_maximum` | float | Full charge voltage |
| `report_interval` | integer | Seconds between state publishes (5–300, default 60) |
| `battery_capacity` | integer | Battery capacity in mAh (0–20000, `0` for not set), used for `battery_time_remaining` |
| `restart` | any | Restart the device immediately |
| `shutdown` | any | Shut the device down immediately |

`restart` and `shutdown` use the method described under [System Commands](#system-commands).