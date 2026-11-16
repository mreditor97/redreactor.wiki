Welcome to the Red Reactor wiki!

Red Reactor is a small service for a Raspberry Pi with a [Red Reactor](https://theredreactor.com) UPS board. It reads the battery over I2C, publishes the readings to MQTT, appears in Home Assistant on its own, and shuts the Pi down safely when the battery runs low.

Thanks to [Scally-H](https://github.com/Scally-H) for designing and building us all a high quality UPS!

## Getting started

Every setup follows the same three steps:

1. **Enable I2C** on the Pi, so the board can be read. See [Enabling I2C](Enabling-I2C).
2. **Install** the service, using the guide for your system below.
3. **Configure** your MQTT broker and device name. See [Configuration](Configuration).

## Which guide should I use?

| You are running | Use this guide | How it runs |
|---|---|---|
| Home Assistant OS | [Home Assistant OS](Home-Assistant-OS) | Home Assistant add-on |
| Raspberry Pi OS, Ubuntu or another Linux | [Ubuntu / Standard Linux OS](Linux) | systemd service, starts on boot |
| Docker | [Docker](Docker) | Container with I2C passed through |
| Just trying it out | [PyPI](PyPI) | Run by hand with `pip` |

## Reference

* [Enabling I2C](Enabling-I2C): Raspberry Pi OS, Ubuntu, Home Assistant OS and Docker hosts
* [Configuration](Configuration): every `config.yaml` option, the MQTT topics, state and commands, and the shutdown and restart behaviour

## Need help?

Create an [issue](https://github.com/mreditor97/redreactor/issues) on the GitHub repository.
