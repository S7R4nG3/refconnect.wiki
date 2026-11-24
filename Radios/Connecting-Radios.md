# Connecting Your Radio

The RefConnect application allows you to connect your radios using a SPP (Serial Port Profile) interface. You can connect your radio over this interface using either USB or Bluetooth, depending on the radio and the connection methods it supports.

## Automatic Detection

RefConnect watches your serial ports the whole time it's running, checking every few seconds. When you plug in a radio it recognizes, it labels it in the port list, selects the right port, and sets the radio protocol (ICOM DV Gateway or Kenwood MMDVM) for you. For most setups there's nothing to choose. Plug in your radio, check the hint under the port selector, and hit Connect.

Radios RefConnect can identify:

| Radio | USB | Bluetooth |
|---|---|---|
| Icom IC-705 | Yes | Not supported by the radio |
| Icom ID-52 | Yes | Not supported |
| Icom ID-52 PLUS | Yes | Not supported |
| Kenwood TH-D75 | Yes | Yes (Linux only) |

Other Icom and Kenwood radios connected over USB show up as "Icom radio" or "Kenwood radio" and are handled the same way as the radios above.

Icom radios with a Silicon Labs USB interface (IC-9700, IC-7300, IC-7100, etc.) are labelled with their model name, e.g. `Icom IC-9700 (cu.usbserial-…)`, so you can tell them apart. Those USB ports are never selected, because they don't carry the DV Gateway. The IC-9700 runs its DV Gateway through a data cable on its DATA jack instead - see below.

**Other confirmed radios**

These radios are confirmed to work with RefConnect. RefConnect doesn't list them by name, but it normally still selects the right port and protocol for you:

| Radio | Connection | Setup guide |
|---|---|---|
| Icom IC-9700 | OPC-2350LU data cable on the radio's DATA jack | [[ICOM-IC-9700]] |

**How RefConnect picks a port**

RefConnect goes down this list and selects the first match:

1. A port you picked yourself since RefConnect started, as long as it's still plugged in.
2. The best recognized radio. A radio that passed the DV Gateway check (✓) comes first, a radio's DV data port beats its CI-V control port, and USB beats Bluetooth for the same radio. If the port you used last time is just as good, RefConnect keeps it.
3. If no recognized radio is plugged in, the port you last connected with, if it's still there.
4. Otherwise, the first port in the list. Unrecognized USB serial devices, like a radio's data cable, are listed ahead of built-in serial ports and the IC-9700's own USB ports.

**How the protocol is set**

- **Recognized radio:** RefConnect sets the protocol for you and hides the Protocol selector.
- **Any other port:** a **Protocol** selector appears below the port list, set to the protocol you used last. The first time, that's `ICOM (DV Gateway)`. If you change it, RefConnect remembers your choice. See [Choosing a Port Manually](#choosing-a-port-manually).

**The DV Gateway check (✓)**

For Icom radios, RefConnect briefly opens the port and asks the radio whether it's in DV Gateway Terminal mode. If it answers, a ✓ appears next to the port and it moves to the top of the list. If it doesn't answer, RefConnect tries again every 15 seconds, so you can switch the radio into Terminal mode after plugging it in.

Kenwood radios and unrecognized ports aren't checked, so they never show a ✓. That's normal - they'll still work.

RefConnect only checks ports while you're disconnected. Once you press Connect, it leaves the radio's port alone until you disconnect.

**Reading the port list**

Each entry shows the radio and the underlying port name, for example:

- `✓ Icom IC-705 · DV data (cu.usbmodem12403)` - the ✓ means the radio answered RefConnect's DV Gateway check and is ready to go
- `Icom IC-705 · CI-V (cu.usbmodem12401)` - the radio's control port, **NOT** the port you want
- `Kenwood TH-D75 (ttyACM0)`
- `Kenwood TH-D75 · Bluetooth (rfcomm0)`
- `Icom IC-9700 (cu.usbserial-…)` - the IC-9700's own USB port, which is never selected
- `FT232R USB UART (cu.usbserial-BG01HMHY)` - a USB serial data cable, such as the OPC-2350LU used with the IC-9700

On Windows, the system doesn't say which of the IC-705's two ports is which, so both are listed as `Icom IC-705 (COM*)`. The DV Gateway check works out which one is the data port and marks it with a ✓.

Keep an eye on the hint just below the port selector - it will tell you if your radio is ready, if you've selected the wrong port, or if something is preventing RefConnect from talking to your radio. See [[Troubleshooting]] for what each hint means.

**Changing the selection**

- **Picking a port yourself:** RefConnect keeps your choice until you quit or unplug that device. When you connect, the port and protocol are saved and used next time, unless a radio RefConnect recognizes is plugged in.
- **Refresh button** (next to the port selector): forgets your pick, checks every port again, and goes back to the automatic selection.
- **Unplugging and re-plugging** a radio: RefConnect notices within a few seconds and checks it again.

> **NOTE!**
> The port selector is locked while you're connected to a reflector. Disconnect from the reflector first if you need to change radios.

## Choosing a Port Manually

Most of the time you won't need this section. You might need it if:

- RefConnect picks the wrong port, for example because several other USB serial devices are plugged in.
- You're using Bluetooth on Windows. The radio shows up as a plain `COM*` port, and you'll need to choose `Kenwood (MMDVM)`.
- Your radio isn't one RefConnect recognizes.

In these cases you can select your radio's port from the list yourself. The steps below will help you work out which port belongs to your radio.

When you select a port RefConnect doesn't recognize as a radio, a **Protocol** selector appears below the port list. Choose `ICOM (DV Gateway)` for Icom radios or `Kenwood (MMDVM)` for Kenwood radios. Recognized radios set their protocol automatically, so the selector stays hidden for them.

If no recognized radio is plugged in, the hint under the port selector reads "No radio detected. If this port is your radio, choose its protocol below…". That's expected for radios RefConnect doesn't recognize, like the IC-9700 - check the protocol and connect.

## Serial over USB

The primary mechanism most radios support for an SPP connection is via a simple USB cable. When connecting your radio into your machine, a serial port interface will be opened and RefConnect should detect it automatically.

**Windows**

When connecting your radio via USB on a Windows machine, your OS should automatically recognize the device and open a serial interface in the format of a `COM*` device (i.e. COM4 or COM8).

If your radio supports CAT control as well as data transfer, you may see multiple `COM*` devices. RefConnect will label these for supported radios, but if you need to determine the correct `COM*` port yourself you can check the details of the devices using `Device Manager`:

1. Right-click your start menu icon and select `Device Manager`
2. Select to drop down the `Ports (COM & LPT)` section to view opened serial connections
3. Check all listed devices under the `Ports (COM & LPT)` section and look for ones denoted for your radio
4. Note down the COM device for your radio that is **NOT** denoted as a `CI-V` interface. This should be the data port for your radio.

For most radios, the `CI-V` interface will be on a lower COM port than the data interface.

If you're using a USB serial data cable (like the IC-9700's OPC-2350LU), install the cable's USB driver from Icom first. The cable gets its own `COM*` port, separate from any ports for the radio's own USB connection - use the cable's port.

**MacOS**

When connecting your radio on a MacOS machine, your OS should automatically recognize the device and open a serial interface in the format of a `/dev/cu.*` device (i.e. /dev/cu.usbmodem1201). RefConnect only lists the `/dev/cu.*` devices, since the matching `/dev/tty.*` devices can't be used by the application.

USB serial data cables (like the IC-9700's OPC-2350LU) show up as `/dev/cu.usbserial-*` instead (i.e. /dev/cu.usbserial-BG01HMHY).

**Linux**

When connecting your radio on a Linux machine, your OS should automatically recognize the device and open a serial interface in the format of a `/dev/ttyACM*` or `/dev/ttyUSB*` device. Radios with a built-in USB port usually show up as `/dev/ttyACM*`. USB serial data cables (like the IC-9700's OPC-2350LU) usually show up as `/dev/ttyUSB*`.

Your user must be allowed to open serial devices. On most distributions this means being a member of the `dialout` group:

```shell
sudo usermod -aG dialout $USER
```

Log out and back in for the change to take effect. If you skip this, RefConnect will show a "No permission to open..." hint for your radio.

Some distributions also run ModemManager, which briefly opens every new serial device to check whether it's a modem. RefConnect waits for it to let go of the port, so your radio may take up to 30 seconds to be confirmed after you plug it in.

**Finding your radio's port (MacOS & Linux)**

If you need to work out which port belongs to your radio yourself, you can use the following commands in your terminal to show connected serial devices:

1. Ensure your radio is **NOT** connected to your machine.
2. Open a terminal window (on MacOS: CMD + Space -> "terminal" -> terminal.app)
3. If using **MacOS**:
    Run `while :; do clear; ls /dev/cu.*; sleep 1; done`.
   If using **Linux**:
    Run `watch -n1 'ls /dev/ttyACM* /dev/ttyUSB*'`
    This will show all current serial devices on your machine.
4. Plug in your radio into your machine.
5. Note the new serial devices that were added when you plugged in your radio.
6. Press `CTRL + C` to stop running the command and exit the terminal window.

**For most radios, you should try selecting the HIGHER incremented device for the data channel!**

If that doesn't work, try selecting the lower incremented device and you should see the application pickup your transmissions.

## Serial over Bluetooth

Some radios support using an SPP connection over Bluetooth. With these radios, you can establish a Bluetooth connection to the device and select the serial port that is mapped to the device when it is connected.

Currently the Kenwood TH-D75 is the only supported radio that can run its DV Gateway Terminal mode over Bluetooth.

> **WARNING!**
> Due to limitations in the MacOS Operating System, establishing an SPP connection to devices over Bluetooth is unsupported. This is a limitation with the MacOS DriverKit-based Bluetooth serial driver that does not establish the RFCOMM channel when the virtual serial port is opened. A `/dev/cu.*` device is created but no data flows. MacOS users will be required to connect their radios via USB.

**Windows**

> **NOTE!**
> RefConnect can't yet identify radios connected over Bluetooth on Windows. Your radio's port will show up in the list as a plain `COM*` port, so you'll need to select it yourself and choose `Kenwood (MMDVM)` in the Protocol selector (see [Choosing a Port Manually](#choosing-a-port-manually)).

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
9. Note down the COM device for your radio and select it in RefConnect.

**Linux**

Connecting your radio via Bluetooth on Linux machines can be a bit more involved since it requires that an RFCOMM device be opened for the serial connection once you have connected your device via Bluetooth. Once the RFCOMM device is open, RefConnect will identify your radio by its Bluetooth name and list it as e.g. `Kenwood TH-D75 · Bluetooth (rfcomm0)`. Other Bluetooth devices are listed by their name, e.g. `Pixel 7 · Bluetooth (rfcomm1)`.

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
    `watch -n1 'ls /dev/rfcomm*'`
9. Leaving the command running in the terminal window, return to your Bluetooth devices on the machine and select your radio and choose "Connect" to re-establish the bluetooth connection.
10. Note the devices that were added in the terminal window when the connection was established with your radio.
11. Check that a `/dev/rfcomm*` device was added. If no `/dev/rfcomm*` device appears, then you will need to enable "Compatibility Mode" for your bluetooth service.

If your radio **DOES** show as a `/dev/rfcomm*` device, then you can exit the terminal window and RefConnect will pick up your radio to begin using it with reflectors!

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
7. Repeat the "Serial over Bluetooth" connection steps and validate that once your radio is connected via Bluetooth, you see a `/dev/rfcomm*` device connected.
