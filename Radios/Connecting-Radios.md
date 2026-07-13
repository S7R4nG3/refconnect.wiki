# Connecting Your Radio

The RefConnect application allows you to connect your radios using a SPP (Serial Port Profile) interface. You can connect your radio over this interface using either USB or Bluetooth, depending on the radio and the connection methods it supports.

## Serial over USB

The primary mechanism most radios support for an SPP connection is via a simple USB cable. When connecting your radio into your machine, a serial port interface will be opened and available for selection within RefConnect.

**Windows**

When connecting your radio via USB on a Windows machine, your OS should automatically recongnize the device and open a serial interface in the format of a COMMX device.

If your radio supports CAT control as well as data transfer, you may see multiple `COM*` (devices will be incremented with a number - i.e. COM4 or COM8) devices that you can select from. In order to determine the correct `COM*` port to select you can check the details of the devices using `Device Manager`:

1. Right-click your start menu icon and select `Device Manager`
2. Select to drop down the `Ports (COM & LPT)` section to view opened serial connections
3. Check all listed devices under the `Ports (COM & LPT)` section and look for ones denoted for your radio
4. Note down the COMX device for your radio that is **NOT** denoted as a `CI-V` interface. This should be the data port for your radio.

For most radios, the `CI-V` interface will be on a lower COM port than the data interface.

**MacOS & Linux**

When connecting your radio on a MacOS machine, your OS should automatically recognize the device and open a serial interface in the format of a `/dev/cu.*` device.

If your radio supports CAT control as well as data transfer, you may see multiple `/dev/cu.*` (devices will be provided an identifier based on the type of hardware used - i.e. /dev/cu.usbmodem1201) devices that you can select from.

In order to see what serial ports are related to your radio, you can use the following commands in your terminal that will show connected serial devices:

1. Ensure your radio is **NOT** connected to your machine.
2. Open the `Terminal` application (CMD + Space -> "terminal" -> terminal.app)
3. If using **MacOS**: 
    Run `while :; do clear; ls /dev/cu.*; sleep 1; done`.
   If using **Linux**:
    Run `watch -n1 ls /dev/cu.*`
    This will show all current serial devices on your machine.
4. Plug in your radio into your machine.
5. Note the new serial devices that were added when you plugged in your radio.
6. Press `CTRL + C` to stop running the command and exit the terminal window.

**For most radios, you should try selecting the HIGHER incremented device for the data channel!**

If that doesn't work, try selecting the lower incremented device and you should see the application pickup your transmissions.

## Serial over Bluetooth

Some radios support using an SPP connection over Bluetooth. With these radios, you can establish a Bluetooth connection to the device and select the serial port that is mapped to the device when it is connected.

> **WARNING!**
> Due to limitations in the MacOS Operating System, establishing an SPP connection to devices over Bluetooth is unsupported. This is a limitation with the MacOS DriverKit-based Bluetooth serial driver that does not establish the RFCOMM channel when the virtual serial port is opened. A `/dev/cu.*` device is created but no data flows. MacOS users will be required to connect their radios via USB.

**Windows**

When connecting your radio via Bluetooth to your Windows machine, you must first pair and connect your Machine to your radio where the **DIRECTION OF THIS CONNECTION IS IMPORTANT!**

> **IMPORTANT!**
> You must set your radio into Pairing Mode and use your Windows machine to locate the radio and establish the connection.
> **DO NOT** set your Windows machine to Pairing Mode and connect your radio! **THIS IS THE WRONG DIRECTION**.

You can follow these simple steps to connect and locate your radio's serial port interface via Bluetooth:

1. Set your radio's Bluetooth to "ON".
2. Set your radio into Bluetooth Pairing Mode.
3. On your Windows machine, go into your Bluetooth Devices and select to "Add a Device".
4. Locate your radio and select "Connect" to start establishing the connection.
5. Validate the connection code on both devices to trust the device.
6. Right-click your start menu icon and select `Device Manager`
7. Select to drop down the `Ports (COM & LPT)` section to view opened serial connections
8. Check all listed devices under the `Ports (COM & LPT)` section and look for ones denoted for your radio
9. Note down the COMX device for your radio that is **NOT** denoted as a `CI-V` interface. This should be the data port for your radio.

For most radios, the `CI-V` interface will be on a lower COM port than the data interface.

**Linux**

Connecting your radio via Bluetooth on Linux machines can be a bit more involved since it requires that an RFCOMM device be opened for the serial connection once you ahve connected your device via Bluetooth.

Depending on your distribution, this RFCOMM device may be automatically opened when you connect your radio via bluetooth, but some distributions (like Raspbian) may require additional bluetooth service configurations to run the bluetooth service in "Compatibility Mode" so that the RFCOMM device is opened once the radio is connected.

These steps should allow you to determine if you need to make configuration changes to your bluetooth service:

1. Ensure your radio's Bluetooth is turned "ON".
2. Set your radio into Bluetooth Pairing Mode.
3. On your Linux machine, go into your Bluetooth devices and select to "Add a Device".
4. Locate your radio and select "Connect" to start establishing the connection.
5. Validate the connection code on both devices to trust the device.
6. Check on your radio and validate that the device has an ACTIVE Bluetooth connection to your machine.
7. On your Linux machine, select the radio's active connection and select "Disconnect".
8. Open a terminal window an execute the following command:
    `watch -n1 ls /dev/cu.*`
9. Leaving the command running in the terminal window, return to your Bluetooth devices on the machine and select your radio and choose "Connect" to re-establish the bluetooth connection.
10. Note the devices that were added in the terminal window when the connection was established with your radio.
11. Check these devices are denoted as `/dev/cu.rfcomm*` devices. If your radio appears as any other type of `/dev/cu.*` device (without the "rfcomm" prefix) then you will need to enable "Compatibility Mode" for your bluetooth service.

If your radio **DOES** show as a `/dev/cu.rfcomm*` device, then you can exit the terminal window and select that device within the RefConnect application to begin using it with reflectors!

**Enabling Bluetooth Compatibility**

To enable "Compatibility Mode" on the bluetooth service for your Linux device, involves modifying the bluetooth systemd service ExecStart configuration to include a `--compat` flag. Doing this will require sudo permissions on your machine to modify bluetooth systemd target file. Additionally to modify the file you will need to use some form of text-editor application (nano/vi/vs-code).

1. Open a terminal window on your machine and check the current configuration of your bluetooth service:
    `sudo systemctl cat bluetooth.service`
2. Check the `ExecStart` line and ensure the command is something like `/usr/lib/bluetooth/bluetoothd` **WITHOUT** any "--compat" arguments to the command.
3. Use `CTRL + C` to exit the configuration view.
4. In the same window, modify the configuration to include the `--compat` argument:
    `sudo systemctl edit --full bluetooth.service`
   Locate the `ExecStart` line and append `--compat` to the end, it should look like 
    `ExecStart=/usr/lib/bluetooth/bluetoothd --compat`
   Save the changes using `CTRL + SHIFT + X` to exit and use `CTRL + SHIFT + Y` to save the changes
5. Next we will need to reload the bluetoothd configuration using:
    `sudo systemctl daemon-reload`
6. Lastly we will need to restart the bluetooth service
    `sudo systemctl restart bluetooth`
7. Repeat the "Serial over Bluetooth" connection steps and validate that once your radio is connected via Bluetooth, you see a `/dev/cu.rfcomm*` device connected.

