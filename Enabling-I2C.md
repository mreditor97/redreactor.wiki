The Red Reactor board talks to the Pi over I2C, through its INA219 power monitor chip. Two things are needed before the service will work:

1. **I2C enabled**, so the board can be read
2. **The Red Reactor boot settings**, so the board can power the Pi and cut the power cleanly after a shutdown

**Jump to:** [Standard Linux](#standard-linux-raspi-config) · [Home Assistant OS](#home-assistant-os) · [Docker](#docker) · [What the boot settings do](#what-the-boot-settings-do)

---

## Standard Linux (raspi-config)

For Raspberry Pi OS, Ubuntu, or any distro with `raspi-config`.

### 1. Enable I2C

1. Run:
   ```bash
   sudo raspi-config
   ```
2. Go to **Interface Options > I2C > Enable**

### 2. Add the boot settings

1. Open `config.txt`. It is `/boot/firmware/config.txt`, or `/boot/config.txt` on older images:
   ```bash
   sudo nano /boot/firmware/config.txt
   ```
2. Add these lines at the end, then save:
   ```
   enable_uart=1
   dtparam=i2c_vc=on
   dtparam=i2c_arm=on
   dtoverlay=gpio-poweroff,gpiopin=14,active_low=1,timeout_ms=8000
   ```
3. Check `console=tty1` is in `cmdline.txt`. It is `/boot/firmware/cmdline.txt`, or `/boot/cmdline.txt` on older images:
   ```bash
   cat /boot/firmware/cmdline.txt
   ```
   If it is missing, add it to the existing line. The file must stay on **one line**, for example:
   ```
   console=serial0,115200 console=tty1 root=PARTUUID=... rootfstype=ext4 ...
   ```
4. Reboot

### 3. Check it worked

The board should show at address `0x40`:

```bash
sudo apt install -y i2c-tools
i2cdetect -y 1
```

You should see `40` in the grid. If not, check the Red Reactor board is firmly seated on the GPIO header.

---

## Home Assistant OS

Home Assistant OS doesn't have `raspi-config`. Enable I2C with one of the two methods below, then add the boot settings on the SD card. The boot settings are needed with **both** methods.

### 1. Enable I2C

#### Method A — Edit the SD card

1. Shut down the Pi, then plug the SD card into a PC and open the `hassos-boot` partition
2. Create a folder called `CONFIG`, and inside it a folder called `modules`
3. Inside `modules`, create a text file called `rpi-i2c.conf` containing:
   ```
   i2c-dev
   ```
4. Carry on with [Add the boot settings](#2-add-the-boot-settings-1) while the card is still in the PC

#### Method B — HassOS I2C Configurator app

1. Go to **Settings > Apps > ⋮ > Repositories** and add:
   ```
   https://github.com/adamoutler/HassOSConfigurator
   ```
2. Install the **HassOS I2C Configurator** app
3. Turn off **Protection Mode** (required)
4. Start the app and follow the instructions in its log
5. Reboot when asked, run the app again, then reboot one last time
6. Uninstall the app and remove its repository
7. Shut down the Pi and carry on with [Add the boot settings](#2-add-the-boot-settings-1)

The [Home Assistant website](https://www.home-assistant.io/common-tasks/os/#enable-i2c) has a full walkthrough of both methods.

### 2. Add the boot settings

With the SD card in a PC, open the `hassos-boot` partition:

1. Open `config.txt` and add these lines at the end:
   ```
   enable_uart=1
   dtparam=i2c_vc=on
   dtparam=i2c_arm=on
   dtoverlay=gpio-poweroff,gpiopin=14,active_low=1,timeout_ms=8000
   ```
   Home Assistant OS has the UART turned off by default, and the Red Reactor can't power the Pi without `enable_uart=1`.
2. Open `cmdline.txt` and check `console=tty1` is on its single line. If it is missing, add it, keeping the file on **one line**, for example:
   ```
   console=tty1 ... quiet systemd.unified_cgroup_hierarchy=false
   ```
3. Save both files, put the card back and boot the Pi. **Then reboot once more** to finish turning on I2C

### 3. Check it worked

**Settings > System > Hardware** should list I2C.

---

## Docker

Do the [Standard Linux](#standard-linux-raspi-config) steps on the **host**, including the boot settings. Then check the device exists:

```bash
ls /dev/i2c-*
```

The `docker-compose.yaml` must pass the device into the container:

```yaml
devices:
  - /dev/i2c-1:/dev/i2c-1
```

See the [Docker](Docker) guide for the full setup.

---

## What the boot settings do

| Setting | File | What it does |
|---|---|---|
| `enable_uart=1` | `config.txt` | Turns on the hardware UART. The Red Reactor needs it to power the Pi |
| `dtparam=i2c_arm=on` | `config.txt` | Turns on the I2C bus the board is read on |
| `dtparam=i2c_vc=on` | `config.txt` | Turns on the second I2C bus |
| `dtoverlay=gpio-poweroff,gpiopin=14,active_low=1,timeout_ms=8000` | `config.txt` | Drives GPIO 14 low once the Pi has shut down, so the Red Reactor can cut the power cleanly |
| `console=tty1` | `cmdline.txt` | Keeps a console on `tty1`. Needed for shutdown and restart to work |
