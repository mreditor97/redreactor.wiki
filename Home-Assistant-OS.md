Run Red Reactor as a Home Assistant add-on on a Raspberry Pi with Home Assistant OS.

**You will need**

- A Raspberry Pi with a **Red Reactor** board attached, running [Home Assistant OS](https://www.home-assistant.io/installation)
- An MQTT broker, such as the **Mosquitto broker** add-on
- The **MQTT integration** set up in Home Assistant (**Settings > Devices & Services > Add Integration > MQTT**). See the [Home Assistant MQTT docs](https://www.home-assistant.io/integrations/mqtt/)

---

## Step 1 — Enable I2C

The add-on can't read the board until I2C is enabled. Follow the [Home Assistant OS section of Enabling I2C](Enabling-I2C#home-assistant-os), then come back here.

---

## Step 2 — Add the add-on repository

1. Go to **Settings > Add-ons > Add-on Store > ⋮ > Repositories** and add:
   ```
   https://github.com/mreditor97/homeassistant-addons
   ```
2. Click **Add**, then close the dialog
3. Refresh the page. The **Red Reactor Battery Monitor** add-on appears in the store

---

## Step 3 — Install the add-on

1. Open **Red Reactor Battery Monitor** in the add-on store
2. Click **Install** and wait for it to finish

---

## Step 4 — Configure the add-on

Open the **Configuration** tab and set your MQTT broker and device name:

```yaml
mqtt:
  broker: core-mosquitto   # 'core-mosquitto' is the Mosquitto add-on
  port: 1883
  user: your_mqtt_username
  password: your_mqtt_password

hostname:
  name: pi                 # Used in MQTT topics, must be unique per device
  pretty: Raspberry Pi     # Name shown in Home Assistant
```

| Option | Default | Description |
|---|---|---|
| `mqtt.broker` | `127.0.0.1` | MQTT broker hostname or IP |
| `mqtt.port` | `1883` | MQTT broker port |
| `mqtt.user` | — | MQTT username |
| `mqtt.password` | — | MQTT password |
| `hostname.name` | `redreactor` | Used in MQTT topics |
| `hostname.pretty` | `Red Reactor` | Name shown in Home Assistant |
| `homeassistant.discovery` | `true` | Create the device in Home Assistant automatically |

You don't need to set any shutdown or restart commands. The add-on shuts down and restarts the Pi through the Home Assistant Supervisor. See [Shutdown and restart](Configuration#shutdown-and-restart).

Every other option is in the [Configuration](Configuration) reference.

---

## Step 5 — Start the add-on

1. Click **Start** on the add-on's **Info** tab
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

Upgrading from an older version? Entities the add-on no longer publishes (such as the old CPU stat sensor) are removed from Home Assistant automatically. Your other entities keep their IDs and history.

---

## Troubleshooting

**No device appears in Home Assistant**
- Check the MQTT integration is set up and connected
- Check the add-on log for MQTT connection errors
- Check the MQTT username and password

**`Unable to connect to the Red Reactor` in the log**
- Make sure the Red Reactor board is firmly seated on the GPIO header
- Check I2C was enabled and both reboots were done
- Check **Settings > System > Hardware** lists I2C

**Shutdown or Restart button does nothing**
- Check the start-up log line `The shutdown will use the Supervisor API (POST /host/shutdown)`
- `The Supervisor refused the host shutdown (HTTP …), the app needs the manager role` means the add-on doesn't have the Supervisor permission it needs. Make sure the add-on is up to date

**The add-on stops unexpectedly**
- Turn on **Watchdog** on the add-on's **Info** tab so it is restarted automatically

Still stuck? Create an [issue](https://github.com/mreditor97/redreactor/issues) on the GitHub repository.
