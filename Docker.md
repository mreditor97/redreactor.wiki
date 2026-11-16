Run Red Reactor in a Docker container. The container reads the board through the host's I2C bus.

**You will need**

- A Raspberry Pi with a **Red Reactor** board attached
- Docker and Docker Compose on the Pi
- I2C and the Red Reactor boot settings enabled on the host, see [Enabling I2C](Enabling-I2C#docker)
- An MQTT broker you can reach

**What you'll create:** a `~/redreactor` folder holding `config.yaml`, a `Dockerfile` and a `docker-compose.yaml`.

---

## Step 1 — Create the configuration

```bash
mkdir -p ~/redreactor
curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/config.yaml \
  -o ~/redreactor/config.yaml
nano ~/redreactor/config.yaml
```

At minimum, set your MQTT broker and device name:

```yaml
mqtt:
  broker: 192.168.1.100
  port: 1883
  user: your_mqtt_username
  password: your_mqtt_password

hostname:
  name: redreactor-pi     # Used in MQTT topics, must be unique per device
  pretty: Red Reactor Pi
```

Every other option is in the [Configuration](Configuration) reference.

---

## Step 2 — Create a Dockerfile

Create `~/redreactor/Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN pip install --no-cache-dir redreactor

ENTRYPOINT ["python", "-m", "redreactor"]
CMD ["--config=/config/config.yaml", "--database=/data/database.db", "--log=/data/redreactor.log"]
```

---

## Step 3 — Create the Compose file

Create `~/redreactor/docker-compose.yaml`:

```yaml
services:
  redreactor:
    build: .
    container_name: redreactor
    restart: unless-stopped

    # Required: pass the I2C bus into the container
    devices:
      - /dev/i2c-1:/dev/i2c-1

    volumes:
      - ./config.yaml:/config/config.yaml:ro
      - redreactor-data:/data   # Settings changed over MQTT, and the log

    # Required for shutdown and restart to reach the host
    privileged: true

volumes:
  redreactor-data:
```

> **About `privileged: true`:** it is only needed for shutdown and restart (the buttons, the MQTT commands and the low battery shutdown). For a narrower permission, use this instead:
> ```yaml
>     cap_add:
>       - SYS_BOOT
> ```

The container runs as root, so it shuts down and restarts with `shutdown 0 -h` and `shutdown 0 -r`, without `sudo`. See [Shutdown and restart](Configuration#shutdown-and-restart).

---

## Step 4 — Build and start

```bash
cd ~/redreactor
docker compose build
docker compose run --rm redreactor --config=/config/config.yaml --check   # Check the board can be read
docker compose up -d
```

Follow the log:

```bash
docker compose logs -f redreactor
```

These lines show it is working:

```
Configuring MQTT connection to: 192.168.1.100:1883
Initiating battery monitor
The shutdown will use `shutdown 0 -h`, chosen automatically
Home Assistant support has been enabled
Connected to MQTT Broker
```

---

## Step 5 — Check it in Home Assistant

With `homeassistant.discovery: true` (the default) and Home Assistant on the same MQTT broker, the Red Reactor device appears under **Settings > Devices & Services > MQTT**.

---

## Updating

```bash
cd ~/redreactor
docker compose build --pull --no-cache
docker compose up -d
```

---

## Troubleshooting

**`Unable to connect to the Red Reactor` at start-up**
- Check `/dev/i2c-1` exists on the host: `ls /dev/i2c-*`
- Check the `devices` mapping in `docker-compose.yaml` includes `/dev/i2c-1`
- See [Enabling I2C](Enabling-I2C) if I2C isn't enabled yet

**The container stops straight away**
- Check the log: `docker compose logs redreactor`
- With `exit_on_fail: true`, the container stops if MQTT can't be set up. Check the broker address and login in `config.yaml`
- A wrong option is named in the log, see [If the service won't start](Configuration#if-the-service-wont-start)
- `restart: unless-stopped` starts it again automatically

**Shutdown or restart does nothing**
- The container needs `privileged: true` or `cap_add: [SYS_BOOT]` to reach the host
- Check the start-up log for the method in use: `docker compose logs redreactor | grep "will use"`
- Check `shutdown` exists in the container: `docker exec redreactor which shutdown`

Still stuck? Create an [issue](https://github.com/mreditor97/redreactor/issues) on the GitHub repository.
