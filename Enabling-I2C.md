The Red Reactor board talks to the Pi over I2C, through its INA219 power monitor chip. I2C must be enabled before the service can start.

**Jump to:** [Standard Linux](#standard-linux-raspi-config) · [Home Assistant OS](#home-assistant-os) · [Docker](#docker)

---

## Standard Linux (raspi-config)

For Raspberry Pi OS, Ubuntu, or any distro with `raspi-config`:

1. Run:
   ```bash
   sudo raspi-config
   ```
2. Go to **Interface Options > I2C > Enable**
3. Reboot

**Check it worked.** The board should show at address `0x40`:

```bash
sudo apt install -y i2c-tools
i2cdetect -y 1
```

You should see `40` in the grid. If not, check the Red Reactor board is firmly seated on the GPIO header.

---

## Home Assistant OS

Home Assistant OS doesn't have `raspi-config`. Use one of these two methods.

### Method A — Edit the SD card

1. Plug the SD card into a PC and open the `hassos-boot` partition
2. Create a folder called `CONFIG`, and inside it a folder called `modules`
3. Inside `modules`, create a text file called `rpi-i2c.conf` containing:
   ```
   i2c-dev
   ```
4. Open `config.txt` in the root of `hassos-boot` and add:
   ```
   dtparam=i2c_vc=on
   dtparam=i2c_arm=on
   ```
5. Put the card back and boot the Pi, **then reboot once more** to finish turning on I2C

### Method B — HassOS I2C Configurator app

1. Go to **Settings > Apps**, click the **Apps** store button, then **⋮ > Repositories**, and add:
   ```
   https://github.com/adamoutler/HassOSConfigurator
   ```
2. Install the **HassOS I2C Configurator** app
3. Turn off **Protection Mode** (required)
4. Start the app and follow the instructions in its log
5. Reboot when asked, run the app again, then reboot one last time
6. Uninstall the app and remove its repository

**Check it worked.** **Settings > System > Hardware** should list I2C.

The [Home Assistant website](https://www.home-assistant.io/common-tasks/os/#enable-i2c) has a full walkthrough of both methods.

---

## Docker

Enable I2C on the **host**, using the [Standard Linux](#standard-linux-raspi-config) steps above. Then check the device exists:

```bash
ls /dev/i2c-*
```

The `docker-compose.yaml` must pass the device into the container:

```yaml
devices:
  - /dev/i2c-1:/dev/i2c-1
```

See the [Docker](Docker) guide for the full setup.
