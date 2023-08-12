# Home Assistant OS

This guide assumes that you already have a working instance of Home Assistant OS. If you have not already got a working instance, you can follow your device installation guide on the [Home Assistant website](https://www.home-assistant.io/installation).

In this example, we are using a Raspberry Pi 4 with a Red Reactor UPS connected.
This example assumes that you have already got a [MQTT server setup](https://www.home-assistant.io/integrations/mqtt/) on your instance.

## Enabling I2C

For the Red Reactor to be able to communicate with the management software, I2C is required to be enabled. There is a comprehensive guide available on the Home Assistant website [here](https://www.home-assistant.io/common-tasks/os/#enable-i2c), however here is a overview of everything that should be required to get I2C up and running.

There are two methods of enabling I2C, one requires access to the `boot` partition of your SD card that has Home Assistant OS already flashed onto it and the other is done via the OS terminal or with a community provided Add-on.

#### SD Card Method

- When plugged into a PC, open up the `hassos-boot` partition within file manager and create a new folder called `CONFIG`. 
- In the `CONFIG` folder, add another folder called `modules`.
- Inside the `modules` folder, create a text file called `rpi-i2c.conf` with the content of that file being:
  ```
  i2c-dev
  ```
- Edit the file `config.txt` within root partition of `hassos-boot` and add these two lines to it:
  ```
  dtparam=i2c_vc=on
  dtparam=i2c_arm=on
  ```
- Eject your SD Card and replace it back into your Raspberry Pi
- After it boots back up, restart it one last time and then the ability to use I2C devices should be enabled after that!


#### Using `Adamoutler's HassOS I2C Configurator` Add-on

This method uses a community provided add-on to help you enable I2C on your device more easily.
To use, you must go to Home Assistant, click Settings -> Add-on Store -> ... button (in the top left) -> Repositories and then add `https://github.com/adamoutler/HassOSConfigurator`.

Once the repository has been added, you should see an option for the `HassOS I2C Configurator`.
- Install the add-on.
- Disable `Protection Mode` - *this is required*.
- Start the add-on.
- Check the logs for further instructions.
- Once done, a reboot will be required to enable I2C.
- Run it again once your system has returned to the running state and observe the logs again.
- Reboot one final time and this time I2C should be working as expected.
- Uninstall the add-on and remove the repository if you'd like.

## Install the Red Reactor Add-on

Go to Home Assistant, click Settings -> Add-on Store -> ... button (in the top left) -> Repositories and then add `https://github.com/mreditor97/homeassistant-addons`.

Once the repository has been added, you should see an option for the `Red Reactor Battery Monitor`.
- Install the add-on.
- Configure your MQTT server and your devices name:
  ```yaml

  mqtt:
    broker: your-mqtt-server-address
    port: 1883
    user: redreactor
    password: redreactor

  hostname:
    name: pi # Must be unique
    pretty: Raspberry Pi
  
  ```

  There are more configurable options, however these shouldn't need to be changed but can be incase you want to!
- Start up the Add-on.
- Check the logs to ensure the MQTT connection and I2C connection have been made.
- The device will automatically show in Home Assistant under `Devices & Services / MQTT` with your configured name.

I hope this get's you up and running! If you have any problems, don't hesitate to create an [issue](https://github.com/mreditor97/addon-redreactor/issues) on the addon github page.