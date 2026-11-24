# Icom IC-9700MK2

The IC-9700MK2 is Icom's VHF/UHF/1.2GHz all-mode base station. A RefConnect user has confirmed that it links to reflectors and repeaters with RefConnect through its DV Gateway Terminal mode, including echo tests.

This guide will walk you through the settings within the radio to use its DV Gateway Terminal mode with the RefConnect application to link to reflectors around the world via the internet!

> **NOTE!**
> The menu paths below come from Icom's IC-9700 manuals. The MK2 should match, but if a label looks slightly different on your radio, look for the closest equivalent.

## What You'll Need

Unlike the IC-705 and ID-52, the IC-9700MK2 runs its DV Gateway over its **DATA** jack, **not** its USB port. You'll need Icom's **OPC-2350LU** data cable (the same cable used with Icom's RS-MS3W software and other gateway apps) to connect the radio's DATA jack to your computer.

On Windows, install the OPC-2350LU USB driver from Icom before plugging in the cable.

## DStar Registration

Depending on the reflectors you're intending to connect to, it is highly recommended that you complete registration with the DStar system to allow connectivity with all standard REF reflectors.

You can follow the simple "New User Registration" instructions directly on the [DStar Gateway system](https://regist.dstargateway.org/Dstar.do).

Once you have registered, there is generally a propagation time that is required to propagate your registration details to all of the REF reflectors, so keep that in mind if you're attempting to register and immediately jump on the air! (See the new user registration details for more information)

## Radio Settings

**My Call Sign**
Make sure your callsign is set as your MY call sign on the radio. RefConnect uses the callsign and suffix from its own **Callsign** field for the link, so you don't need to set a Terminal call sign on the radio.

**DV Gateway Settings**
MENU -> 2 (page) -> DV GW -> Gateway Select -> External Gateway (DATA)

**Enable Terminal Mode**
MENU -> 2 (page) -> DV GW -> \<\<Terminal Mode\>\>

The display shows "Ext" while the External Gateway is in use. In Terminal mode the radio doesn't transmit or receive over its antenna. All of your audio goes through RefConnect.

Set your destination to Gateway CQ:
TO -> Gateway CQ

To go back to normal operation, select MENU -> 2 (page) -> DV GW -> \<\<Normal Mode\>\>. Turning the radio off and on again does **not** leave Terminal mode.

> **NOTE!**
> Entering Terminal mode changes some settings (DV mode, DR on, Dualwatch, P.AMP, ATT and others off) and they don't go back to how they were when you leave Terminal mode.

## Connecting

1. Connect the OPC-2350LU cable from the radio's DATA jack to your computer.
2. Turn on the radio and put it in Terminal mode.
3. Start RefConnect and make sure the cable's serial port is selected in the port selector (see below).
4. Choose `ICOM (DV Gateway)` in the **Protocol** selector that appears below the port list.
5. Set up your reflector or repeater (see [[Linking-Reflectors]]) and press Connect.

**Finding the cable's port**

The OPC-2350LU is a generic FTDI USB serial cable, so RefConnect can't tell that an IC-9700MK2 is on the other end. It's listed as a plain USB serial port, not by the radio's name:

- **MacOS:** `FT232R USB UART (cu.usbserial-XXXXXXXX)`
- **Linux:** `FT232R USB UART (ttyUSB0)`
- **Windows:** a `COM*` port - check `Device Manager` if you're not sure which one (see [[Connecting-Radios]])

If the cable is the only serial port on your machine, or the port you used last time, RefConnect selects it for you. Since the radio isn't recognized, the hint under the port selector will read "No radio detected. If this port is your radio, choose its protocol below…" and the port won't show a ✓. That's expected - choose `ICOM (DV Gateway)` and connect. RefConnect remembers the protocol for next time.

If the radio's own USB cable is also plugged in, RefConnect may list that port with the radio's name. That port is **not** the gateway port, which is why RefConnect doesn't select it automatically. Use the OPC-2350LU's port instead.
