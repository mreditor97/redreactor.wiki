Run Red Reactor as a Home Assistant app (formerly called an add-on) on a Raspberry Pi with Home Assistant OS.

The **Red Reactor Battery Monitor** app is in the [Home Assistant Apps repository](https://github.com/mreditor97/homeassistant-apps), and its source is [mreditor97/app-redreactor](https://github.com/mreditor97/app-redreactor).

**You will need**

- A Raspberry Pi with a **Red Reactor** board attached, running the 64-bit [Home Assistant OS](https://www.home-assistant.io/installation) (the app is built for `aarch64` only)
- An MQTT broker, such as the **Mosquitto broker** app
- The **MQTT integration** set up in Home Assistant (**Settings > Devices & Services > Add Integration > MQTT**). See the [Home Assistant MQTT docs](https://www.home-assistant.io/integrations/mqtt/)

---

## Step 1 — Enable I2C and the boot settings

The app can't read the board until I2C is enabled, and the Red Reactor can't power the Pi until UART is turned on. Follow the [Home Assistant OS section of Enabling I2C](Enabling-I2C#home-assistant-os), including the boot settings (`enable_uart`, `gpio-poweroff` and `console=tty1`), then come back here.

---

## Step 2 — Add the app repository

[![Add the repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmreditor97%2Fhomeassistant-apps)

Or add it by hand:

1. Go to **Settings > Apps > ⋮ > Repositories** and add:
   ```
   https://github.com/mreditor97/homeassistant-apps
   ```
2. Click **Add**, then close the dialog
3. Refresh the page. The **Red Reactor Battery Monitor** app appears in **Settings > Apps**

---

## Step 3 — Install the app

1. In **Settings > Apps**, open **Red Reactor Battery Monitor**
2. Click **Install** and wait for it to finish

---

## Step 4 — Configure the app

Open the app's **Configuration** tab. Set your MQTT login and, if you have more than one Red Reactor, a unique device name:

```yaml
mqtt:
  broker: core-mosquitto   # 'core-mosquitto' is the Mosquitto broker app
  port: 1883
  user: redreactor
  password: redreactor
hostname:
  name: redreactor-pi      # Used in MQTT topics, must be unique per device
  pretty: Raspberry Pi     # Name shown in Home Assistant
homeassistant:
  discovery_interval: 120
  expire_after: 120
logging:
  console: INFO
  file: WARNING
```

These are the options the app offers, with its defaults:

| Option | App default | Description |
|---|---|---|
| `mqtt.broker` | `core-mosquitto` | MQTT broker hostname or IP |
| `mqtt.port` | `1883` | MQTT broker port |
| `mqtt.user` | `redreactor` | MQTT username |
| `mqtt.password` | `redreactor` | MQTT password |
| `hostname.name` | `redreactor-pi` | Used in MQTT topics |
| `hostname.pretty` | `Raspberry Pi` | Name shown in Home Assistant |
| `homeassistant.discovery_interval` | `120` | Seconds between repeated discovery messages |
| `homeassistant.expire_after` | `120` | Seconds without a reading before the entities show unavailable |
| `logging.console` / `logging.file` | `INFO` / `WARNING` | Log levels |

There is nothing to set for shutdown and restart. The app detects that it is running under Home Assistant and uses the Supervisor to shut down or restart the Pi. If your app options still have `system.shutdown: ha host shutdown` and `system.restart: ha host restart` from an older version, they keep working the same way. See [Shutdown and restart](Configuration#shutdown-and-restart).

The [Configuration](Configuration) reference explains each option in more detail.

---

## Step 5 — Start the app

1. Click **Start** on the app's **Info** tab
2. Turn on **Start on boot** and **Watchdog**, so it starts with Home Assistant and restarts if it stops
3. Open the **Log** tab. These lines show it is working:
   ```
   Configuring MQTT connection to: core-mosquitto:1883
   Initiating battery monitor
   The shutdown will use the Supervisor API (POST /host/shutdown), chosen automatically
   Home Assistant support has been enabled
   Connected to MQTT Broker
   ```

---

## Step 6 — Check it in Home Assistant

Go to **Settings > Devices & Services > MQTT**. A device called **Red Reactor** followed by your `hostname.pretty` appears, with:

- **Sensors:** voltage, current, power, battery level, battery time remaining and CPU temperature
- **Status:** external power, charging, under-voltage and throttled
- **Settings:** battery shutdown level, battery voltage minimum and maximum, report interval and battery capacity
- **Buttons:** Restart and Shutdown
- **Power event:** for automations, such as a notification when power is lost

Upgrading from an older version? Entities the app no longer publishes (such as the old CPU stat sensor) are removed from Home Assistant automatically. Your other entities keep their IDs and history.

---

## Troubleshooting

**No device appears in Home Assistant**
- Check the MQTT integration is set up and connected
- Check the app log for MQTT connection errors
- Check the MQTT username and password

**`Unable to connect to the Red Reactor` in the log**
- Make sure the Red Reactor board is firmly seated on the GPIO header
- Check I2C and the boot settings were added and both reboots were done
- Check **Settings > System > Hardware** lists I2C

**Shutdown or Restart button does nothing**
- Check the start-up log line `The shutdown will use the Supervisor API (POST /host/shutdown)`
- `The Supervisor refused the host shutdown (HTTP …), the app needs the manager role` means the app doesn't have the Supervisor permission it needs. Make sure the app is up to date

**The app stops unexpectedly**
- Turn on **Watchdog** on the app's **Info** tab so it is restarted automatically

Still stuck? Create an issue on the [app's repository](https://github.com/mreditor97/app-redreactor/issues), or on the [Red Reactor repository](https://github.com/mreditor97/redreactor/issues) for problems with the service itself.
