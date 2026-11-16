Red Reactor reads its settings from a YAML file, `config.yaml` by default. Every option has a default, so you only need to set the ones you want to change.

> **Using the Home Assistant app?** Set the options it offers in the app's **Configuration** tab instead. See [Home Assistant OS (app)](Home-Assistant-OS#step-4--configure-the-app).

**On this page**

- [Quick start](#quick-start)
- [MQTT](#mqtt) · [Hostname](#hostname) · [Home Assistant](#home-assistant) · [Status payloads](#status-payloads)
- [INA219 sensor](#ina219-sensor) · [Battery](#battery) · [Shutdown and restart](#shutdown-and-restart) · [Logging](#logging)
- [Entities (fields)](#entities-fields)
- [MQTT topics, state and commands](#mqtt-topics)
- [Command-line options](#command-line-options)
- [If the service won't start](#if-the-service-wont-start)

---

## Quick start

Download the annotated example file from the repository, [`extras/config.yaml`](https://github.com/mreditor97/redreactor/blob/master/extras/config.yaml):

```bash
curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/config.yaml \
  -o config.yaml
```

For most setups you only need to change the broker and the device name:

```yaml
mqtt:
  broker: 192.168.1.100     # Your MQTT broker
  user: your_username       # Leave out user and password to connect anonymously
  password: your_password

hostname:
  name: redreactor-pi       # Used in MQTT topics, must be unique per device
  pretty: Red Reactor Pi    # Name shown in Home Assistant
```

Before starting the service, you can check the Red Reactor board can be read, without connecting to MQTT:

```bash
redreactor --config config.yaml --check
```

---

## MQTT

How to connect to your MQTT broker.

```yaml
mqtt:
  broker: 192.168.1.100
  port: 1883
  user: your_username
  password: your_password
  version: 5
  base_topic: redreactor
  exit_on_fail: true
```

| Key | Default | Description |
|---|---|---|
| `mqtt.broker` | `127.0.0.1` | Broker IP address or hostname |
| `mqtt.port` | `1883` | Broker port (usually `8883` with TLS) |
| `mqtt.user` | empty | Username. Leave `user` and `password` out to connect anonymously |
| `mqtt.password` | empty | Password |
| `mqtt.version` | `3` | Protocol version: `3` (MQTT 3.1.1) or `5` |
| `mqtt.client_id` | `redreactor-<hostname.name>` | Connection ID. Must be unique on the broker: a second client with the same ID disconnects the first |
| `mqtt.base_topic` | `redreactor` | First part of every topic, see [MQTT topics](#mqtt-topics) |
| `mqtt.topic.state` | `state` | Topic name for the readings |
| `mqtt.topic.status` | `status` | Topic name for `online` / `offline` |
| `mqtt.topic.event` | `event` | Topic name for power events |
| `mqtt.topic.set` | `set` | Topic name commands are received under |
| `mqtt.transport` | `tcp` | `tcp`, `websockets` or `unix` |
| `mqtt.timeout` | `120` | Keepalive in seconds, `0` to `65535` |
| `mqtt.exit_on_fail` | `true` | Stop the service if MQTT can't be set up at start-up |

### TLS

Turn on TLS for the broker connection with `mqtt.tls`:

```yaml
mqtt:
  port: 8883
  tls:
    enabled: true
    ca_certs: /etc/redreactor/ca.crt      # Leave out to use the system certificates
    certfile: /etc/redreactor/client.crt  # Only for client certificate login
    keyfile: /etc/redreactor/client.key   # Only for client certificate login
    insecure: false                       # true skips the hostname check, for testing only
```

---

## Hostname

The device's name in MQTT topics and in Home Assistant.

```yaml
hostname:
  name: redreactor-pi
  pretty: Red Reactor Pi
```

| Key | Default | Description |
|---|---|---|
| `hostname.name` | `redreactor` | Used in the MQTT topics, for example `redreactor/redreactor-pi/state`. Must be unique for each Red Reactor on the broker, and can't contain `/`, `+` or `#` |
| `hostname.pretty` | `Red Reactor` | Shown in Home Assistant, where the device is named `Red Reactor <pretty>` |

---

## Home Assistant

Controls MQTT discovery, which makes the Red Reactor appear in Home Assistant on its own.

```yaml
homeassistant:
  discovery: true
  topic: homeassistant
  discovery_interval: 120
  expire_after: 120
```

| Key | Default | Description |
|---|---|---|
| `homeassistant.discovery` | `true` | Publish discovery so Home Assistant creates the device and its entities |
| `homeassistant.topic` | `homeassistant` | Discovery prefix, as set in Home Assistant's MQTT integration |
| `homeassistant.status_topic` | `homeassistant/status` | Topic Home Assistant announces itself on when it starts |
| `homeassistant.status_online` | `online` | Payload Home Assistant sends there when it comes online |
| `homeassistant.discovery_interval` | `120` | Seconds between repeated discovery messages, `1` to `86400`. `0` only sends it on connect and when Home Assistant comes online |
| `homeassistant.expire_after` | `120` | Seconds without a reading before Home Assistant marks the entities unavailable. `0` turns this off |

When Home Assistant restarts, the Red Reactor sees the `online` message and sends its discovery and latest readings straight away. If your MQTT integration uses a different birth message, change `status_topic` and `status_online` to match.

`expire_after` is raised automatically to at least two report intervals plus 30 seconds, so a long `report_interval` doesn't leave the entities unavailable between reports.

---

## Status payloads

The text published on the [status topic](#mqtt-topics).

| Key | Default | Description |
|---|---|---|
| `status.online` | `online` | Sent while the service is running |
| `status.offline` | `offline` | Sent when it stops, shuts the device down, or loses its connection. Must be different to `status.online` |

---

## INA219 sensor

The power monitor chip on the Red Reactor board. The defaults are correct for the standard board.

```yaml
ina:
  address: 0x40
  bus: 1
  shunt_ohms: 0.05
  max_expected_amps: 5.5
  monitor_interval: 5
  adc_samples: 1
```

| Key | Default | Description |
|---|---|---|
| `ina.address` | `0x40` | I2C address, `0x03` to `0x77` |
| `ina.bus` | `1` | I2C bus number, as in `/dev/i2c-1` |
| `ina.shunt_ohms` | `0.05` | Shunt resistor value |
| `ina.max_expected_amps` | `5.5` | Largest current expected |
| `ina.monitor_interval` | `5` | Seconds between readings, `0.1` to `86400` |
| `ina.adc_samples` | `1` | Samples the chip averages for each reading: `1`, `2`, `4`, `8`, `16`, `32`, `64` or `128`. More gives steadier readings at no CPU cost. `128` takes about 68 ms per reading |

How often readings are **taken** (`ina.monitor_interval`) is separate from how often they are **published** (`report_interval`, see [Commands](#commands)).

---

## Battery

How the battery level is worked out, and when a low battery shutdown starts. This whole section is optional.

```yaml
battery:
  internal_resistance: 35
  average_readings: 6
  shutdown_readings: 3
  report_level_change: 5
```

| Key | Default | Description |
|---|---|---|
| `battery.internal_resistance` | `35` | Battery internal resistance in mΩ, used to correct for the voltage sag under load. `0` turns it off. See [Improving the battery level](#improving-the-battery-level) |
| `battery.average_readings` | `6` | Readings averaged for the battery level (30 seconds at the default `monitor_interval`), `1` to `100`. `1` turns averaging off |
| `battery.shutdown_readings` | `3` | Readings in a row at or below the shutdown level, on battery, before the low battery shutdown starts, `1` to `20`. Stops a brief voltage dip from shutting the device down |
| `battery.report_level_change` | `5` | Percentage points the battery level must move to be published straight away, instead of waiting for the next report. `0` turns it off |
| `battery.curve` | not set | Your battery's voltage-to-level curve, see below |

Charging starting or stopping is always published straight away. These early reports are sent at most every 10 seconds.

### Improving the battery level

By default the battery level is a straight line from `battery_voltage_minimum` (0%) to `battery_voltage_maximum` (100%). A Li-ion battery's voltage doesn't fall evenly, and it sags under load, so two settings can make the level more accurate:

1. **Internal resistance.** With the Pi idle, note the voltage and current. Put it under load (for example `stress -c 4`) and note them again. The resistance in mΩ is the voltage drop in mV divided by the current rise in A. With two cells in parallel, measure them together. The default of 35 mΩ is a datasheet figure. The real value is usually higher, so the default errs towards shutting down early rather than late.
2. **Voltage curve.** Pairs of `[resting voltage, level %]`, with rising voltages. The level is read off between them. When a curve is set, `battery_voltage_minimum` and `battery_voltage_maximum` no longer affect the level. An approximate curve for the Samsung INR18650-35E:

   ```yaml
   battery:
     curve:
       - [2.80, 0]
       - [3.08, 5]
       - [3.25, 10]
       - [3.39, 15]
       - [3.44, 20]
       - [3.55, 30]
       - [3.63, 40]
       - [3.71, 50]
       - [3.80, 60]
       - [3.89, 70]
       - [3.99, 80]
       - [4.06, 90]
       - [4.08, 95]
       - [4.16, 100]
   ```

   To measure your own: charge fully, set `internal_resistance`, then run on battery at a steady load until it shuts down. With a steady load, the voltage at 10% of the run time is the 90% point, at 20% the 80% point, and so on. Home Assistant's voltage history gives you the readings.

---

## Shutdown and restart

How the device is shut down or restarted. This is used by the **Shutdown** and **Restart** buttons, the MQTT commands, and the low battery shutdown.

```yaml
system:
  shutdown: ""
  restart: ""
```

**Leave these empty** (the default) and the right method is chosen for you:

| Running as | Shutdown | Restart |
|---|---|---|
| The Home Assistant app | Supervisor API `POST /host/shutdown` | Supervisor API `POST /host/reboot` |
| root (for example Docker) | `shutdown 0 -h` | `shutdown 0 -r` |
| Any other user (for example the Linux service) | `sudo shutdown 0 -h` | `sudo shutdown 0 -r` |

The `sudo` method needs a sudoers rule, see [Ubuntu / Standard Linux OS, Step 6](Linux#step-6--allow-shutdown-and-restart).

**Set a command** to use your own instead. It is run as written, without a shell. Under the Home Assistant app, `ha host shutdown`, `ha host restart` and `ha host reboot` are sent to the Supervisor API, so the `ha` CLI isn't needed.

The method in use is logged at start-up, which is the easiest way to check it:

```
The shutdown will use `sudo shutdown 0 -h`, chosen automatically
The restart will use `sudo shutdown 0 -r`, chosen automatically
```

A command that hasn't finished after 60 seconds is given up on, and the service exits.

---

## Logging

```yaml
logging:
  console: INFO
  file: WARNING
```

| Key | Default | Description |
|---|---|---|
| `logging.console` | `INFO` | Level for the console or journal: `DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL` |
| `logging.file` | `WARNING` | Level for the log file. The file is rotated at 1 MB, keeping 3 old files |

---

## Entities (fields)

Each reading, setting and button is a "field", and each field becomes one entity in Home Assistant. You only need this section to rename or hide entities. Change a field by giving just the options you want to change:

```yaml
fields:
  voltage:
    default_entity_id: sensor.ups_voltage   # Entity ID Home Assistant creates it with
  cpu_temperature:
    enabled_by_default: false               # Created disabled in Home Assistant
```

| Option | Description |
|---|---|
| `name` | Used in the MQTT topics and the state JSON. Letters, digits and `_`, not starting with a digit |
| `pretty` | Entity name shown in Home Assistant |
| `enabled_by_default` | `false` creates the entity disabled (default `true`) |
| `default_entity_id` | Entity ID to create the entity with, for example `sensor.ups_voltage`. The older `object_id` still works but is deprecated by Home Assistant |
| `min`, `max`, `step` | Limits for a setting. Values sent over MQTT outside `min` and `max` are ignored |

Home Assistant only uses `enabled_by_default` and `default_entity_id` when it first creates an entity. An entity it already has keeps its ID and its enabled or disabled state.

---

## MQTT topics

Every topic starts with `<base_topic>/<hostname.name>`. With the defaults and `hostname.name: redreactor-pi`:

| Topic | Direction | Contents |
|---|---|---|
| `redreactor/redreactor-pi/state` | Published | All readings and settings as JSON, retained |
| `redreactor/redreactor-pi/status` | Published | `online` or `offline`, retained |
| `redreactor/redreactor-pi/event` | Published | Power events, not retained |
| `redreactor/redreactor-pi/set/<command>` | Received | Commands, see [Commands](#commands) |

### State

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

| Key | Meaning |
|---|---|
| `voltage` | Battery voltage (V) |
| `current` | Battery current (mA). Negative while discharging, positive while charging |
| `power` | Power drawn from the battery (W) |
| `battery_level` | Charge left (%) |
| `external_power` | `ON` while external power is connected |
| `charging` | `ON` while the battery is charging |
| `cpu_temperature` | Raspberry Pi CPU temperature (°C) |
| `under_voltage` | `ON` while the Pi reports under-voltage. `null` if it can't be read |
| `throttled` | `ON` while the CPU is slowed down: frequency capped, throttled, or at the soft temperature limit. `null` if it can't be read |
| `battery_warning_threshold` | Battery shutdown level (%), see [Commands](#commands) |
| `battery_voltage_minimum` | Voltage treated as empty (V) |
| `battery_voltage_maximum` | Voltage treated as full (V) |
| `report_interval` | Seconds between reports |
| `battery_capacity` | Battery capacity (mAh), `0` if not set |
| `battery_time_remaining` | Rough estimate of days left on battery before the low battery shutdown. `null` on external power or when `battery_capacity` is `0` |

If the INA219 can't be read 3 times in a row (for example a loose connection), the battery readings are sent as `null`, shown as unknown in Home Assistant, until a read works again. No low battery shutdown can happen while the battery can't be read.

The state is published every `report_interval` seconds (default `60`). A battery level change of `battery.report_level_change` points, or charging starting or stopping, is published straight away.

### Events

Published on the event topic as `{"event_type": "power_lost"}`, and shown in Home Assistant as the **Power event** entity, for use in automations:

| Event | When |
|---|---|
| `power_lost` | External power is disconnected |
| `power_restored` | External power comes back |
| `low_battery` | The first reading at the battery shutdown level, on battery |
| `shutdown_started` | A shutdown starts, from a low battery or the Shutdown button |

### Commands

Publish a JSON value to `redreactor/<hostname.name>/set/<command>`. These are also the setting entities and buttons in Home Assistant.

| Command | Value | Range | Description |
|---|---|---|---|
| `battery_warning_threshold` | integer, % | `0`–`100` | Battery shutdown level. On battery, at or below this level the device shuts down (after `battery.shutdown_readings` readings in a row). Default `10` |
| `battery_voltage_minimum` | number, V | `2.5`–`4.5` | Voltage treated as 0%. Default `2.9` |
| `battery_voltage_maximum` | number, V | `2.5`–`4.5` | Voltage treated as 100%. Default `4.2` |
| `report_interval` | integer, s | `5`–`300` | Seconds between reports. Default `60` |
| `battery_capacity` | integer, mAh | `0`–`20000` | Total battery capacity (two cells in parallel: the sum of both), used for `battery_time_remaining`. `0` for not set |
| `shutdown` | any | | Shut the device down now |
| `restart` | any | | Restart the device now |

For example:

```bash
mosquitto_pub -h <broker> -t redreactor/redreactor-pi/set/report_interval -m 30
```

Values outside the range, or that aren't numbers, are ignored and logged. `battery_voltage_minimum` must stay below `battery_voltage_maximum`. Settings are saved in the database file (see [Command-line options](#command-line-options)), so they survive a restart. An existing database keeps its saved values when the defaults change.

`shutdown` and `restart` use the method in [Shutdown and restart](#shutdown-and-restart).

---

## Command-line options

```bash
redreactor --config config.yaml --database database.db --log redreactor.log
```

`python -m redreactor` works the same way.

| Option | Default | Description |
|---|---|---|
| `-c`, `--config` | `config.yaml` | Configuration file |
| `-d`, `--database` | `database.db` | File the settings changed over MQTT are saved in |
| `-l`, `--log` | `redreactor.log` | Log file |
| `--check` | | Read the Red Reactor once, print the result and exit without connecting to MQTT. Useful for checking the I2C setup |

If the database or log file can't be written, the service keeps running with a warning, as the battery monitoring matters more.

---

## If the service won't start

The configuration is checked at start-up. A bad value stops the service with one line naming each problem, for example:

```
Invalid configuration in config.yaml: `ina.monitor_interval` must be a number of seconds from 0.1 to 86400, got 0
```

Fix the option named and start it again. The [`extras/config.yaml`](https://github.com/mreditor97/redreactor/blob/master/extras/config.yaml) example is a known good starting point.
