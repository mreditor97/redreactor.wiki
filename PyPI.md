Red Reactor is published on [PyPI](https://pypi.org/project/redreactor/). Installing it with `pip` is the quickest way to try it out, or to run it in a Python setup you already have.

For a setup that starts on boot with its own user, follow [Ubuntu / Standard Linux OS](Linux) instead.

**You will need**

- A Raspberry Pi with a **Red Reactor** board attached
- I2C and the Red Reactor boot settings enabled, see [Enabling I2C](Enabling-I2C)
- **Python 3.11 or later**
- An MQTT broker you can reach

---

## Install

```bash
python3 -m venv redreactor-venv
source redreactor-venv/bin/activate
pip install redreactor
```

Check it installed:

```bash
redreactor --help
```

The package installs a `redreactor` command. `python -m redreactor` does the same.

<details>
<summary>Or install with uv</summary>

[uv](https://docs.astral.sh/uv/) installs it in its own environment:

```bash
uv tool install redreactor
```

`uv tool upgrade redreactor` updates it.

</details>

---

## Configure

```bash
curl -fsSL https://raw.githubusercontent.com/mreditor97/redreactor/master/extras/config.yaml \
  -o config.yaml
nano config.yaml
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

## Run

First check the board can be read, without connecting to MQTT:

```bash
redreactor --config config.yaml --check
```

Then start it:

```bash
redreactor --config config.yaml --database database.db --log redreactor.log
```

| Option | Default | Description |
|---|---|---|
| `--config` | `config.yaml` | Configuration file |
| `--database` | `database.db` | File the settings changed over MQTT are saved in |
| `--log` | `redreactor.log` | Log file |
| `--check` | | Read the board once, print the result and exit |

Your user needs access to `/dev/i2c-1`. On Raspberry Pi OS that means being in the `i2c` group.

For shutdown and restart to work when you're not root, your user needs to run `sudo shutdown` without a password. See [Shutdown and restart](Configuration#shutdown-and-restart).

---

## Update

```bash
pip install --upgrade redreactor
```

To install a specific version, use `pip install redreactor==<version>`. The [releases page](https://github.com/mreditor97/redreactor/releases) lists the versions and their changes.

---

## Run it as a service

Once it works, follow [Ubuntu / Standard Linux OS](Linux) to run it as a systemd service that starts on boot.
