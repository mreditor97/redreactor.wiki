Install Red Reactor as a background service that starts on boot, on Raspberry Pi OS, Ubuntu or another Debian-based Linux.

**You will need**

- A Raspberry Pi with a **Red Reactor** board attached
- Raspberry Pi OS, Ubuntu 22.04+ or a similar distro, with **Python 3.11 or later**
- An MQTT broker you can reach, such as Mosquitto on this Pi or on your Home Assistant
- `sudo` access

**What you'll set up:** a `redreactor` user, a Python virtualenv in `/var/lib/redreactor`, the configuration in `/etc/redreactor`, and a systemd service.

---

## Step 1 — Enable I2C and the boot settings

Follow the [Standard Linux section of Enabling I2C](Enabling-I2C#standard-linux-raspi-config), including the boot settings (`enable_uart`, `gpio-poweroff` and `console=tty1`), then come back here.

---

## Step 2 — Install Python

```bash
sudo apt update && sudo apt install -y python3 python3-pip python3-venv
python3 --version   # must be 3.11 or later
```

---

## Step 3 — Create the user and folders

The service runs as its own `redreactor` user, which limits what it can do. The user also needs to be in the `i2c` group so it can read the board:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin redreactor
sudo usermod -aG i2c redreactor
sudo mkdir -p /var/lib/redreactor /etc/redreactor
sudo chown redreactor:redreactor /var/lib/redreactor /etc/redreactor
```

---

## Step 4 — Install Red Reactor

```bash
sudo -u redreactor python3 -m venv /var/lib/redreactor/.venv
sudo -u redreactor /var/lib/redreactor/.venv/bin/pip install redreactor
```

---

## Step 5 — Configure it

Download the example configuration and open it:

```bash
sudo curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/config.yaml \
  -o /etc/redreactor/config.yaml
sudo chown redreactor:redreactor /etc/redreactor/config.yaml
sudo nano /etc/redreactor/config.yaml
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

Check the board can be read, without connecting to MQTT:

```bash
sudo -u redreactor /var/lib/redreactor/.venv/bin/redreactor --config /etc/redreactor/config.yaml --check
```

---

## Step 6 — Allow shutdown and restart

The Pi is shut down or restarted by the Shutdown and Restart buttons, the MQTT commands, and the low battery shutdown. Because the service doesn't run as root, it does this with `sudo shutdown 0 -h` and `sudo shutdown 0 -r` (see [Shutdown and restart](Configuration#shutdown-and-restart)). Allow the `redreactor` user to run `shutdown` without a password:

```bash
sudo visudo -f /etc/sudoers.d/redreactor
```

Add this line, then save:

```
redreactor ALL=(ALL) NOPASSWD: /sbin/shutdown
```

---

## Step 7 — Install the service

```bash
sudo curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/redreactor.service \
  -o /etc/systemd/system/redreactor.service

sudo systemctl daemon-reload
sudo systemctl enable --now redreactor
```

The service tells systemd when it has started, and systemd restarts it if the battery readings stop.

---

## Step 8 — Check it is running

```bash
sudo systemctl status redreactor
```

You should see:

```
● redreactor.service - Red Reactor Service
     Loaded: loaded (/etc/systemd/system/redreactor.service; enabled)
     Active: active (running)
```

To follow the log:

```bash
sudo journalctl -u redreactor -f
```

The log file is also at `/etc/redreactor/redreactor.log`, and settings changed over MQTT are saved in `/var/lib/redreactor/database.db`.

---

## Updating

```bash
sudo -u redreactor /var/lib/redreactor/.venv/bin/pip install --upgrade redreactor
sudo systemctl restart redreactor
```

---

## Troubleshooting

**`Unable to connect to the Red Reactor` at start-up**
- Run `i2cdetect -y 1` and check `40` is listed
- Make sure the board is firmly seated on the GPIO header
- Check I2C is enabled, see [Enabling I2C](Enabling-I2C)
- Check the user is in the `i2c` group: `groups redreactor`

**The service can't connect to MQTT**
- Test the broker: `mosquitto_sub -h <broker_ip> -u <user> -P <pass> -t "#" -v`
- Check the details in `/etc/redreactor/config.yaml`
- With `exit_on_fail: true`, the service stops if MQTT can't be set up. Check `journalctl -u redreactor`

**Shutdown or restart does nothing**
- Check the method in use: `journalctl -u redreactor | grep "will use"`
- Check `sudo` works without a password: `sudo -u redreactor sudo -n shutdown --help`

**The service won't start after a config change**
- The log names the option that is wrong, see [If the service won't start](Configuration#if-the-service-wont-start)

Still stuck? Create an [issue](https://github.com/mreditor97/redreactor/issues) on the GitHub repository.
