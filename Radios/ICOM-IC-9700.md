# Icom IC-9700

The IC-9700 is Icom's VHF/UHF/1.2GHz all-mode base station. A RefConnect user has confirmed that it links to reflectors and repeaters with RefConnect through its DV Gateway Terminal mode, including echo tests.

This guide will walk you through the settings within the radio to use its DV Gateway Terminal mode with the RefConnect application to link to reflectors around the world via the internet!

## What You'll Need

Unlike the IC-705 and ID-52, the IC-9700 runs its DV Gateway over its **DATA** jack, **not** its USB port. You'll need Icom's **OPC-2350LU** data cable (the same cable used with Icom's RS-MS3W software and other gateway apps) to connect the radio's DATA jack to your computer.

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
3. Start RefConnect. It selects the cable's port and the `ICOM (DV Gateway)` protocol for you.
4. Set up your reflector or repeater (see [[Linking-Reflectors]]) and press Connect.

**What you'll see in the port list**

The OPC-2350LU is a generic FTDI USB serial cable, so RefConnect doesn't know an IC-9700 is on the other end. The cable is listed as a plain USB serial port, not by the radio's name:

- **MacOS:** `FT232R USB UART (cu.usbserial-XXXXXXXX)`
- **Linux:** `FT232R USB UART (ttyUSB0)`
- **Windows:** a `COM*` port - check `Device Manager` if you're not sure which one (see [[Connecting-Radios]])

The hint under the port selector will read "No radio detected. If this port is your radio, choose its protocol below…" and the port won't show a ✓. That's expected - the **Protocol** selector below the port list should already show `ICOM (DV Gateway)`, so just connect. If you've used a Kenwood radio with RefConnect before, the selector will show `Kenwood (MMDVM)` instead. Switch it to `ICOM (DV Gateway)` once and RefConnect will remember it.

If the radio's own USB cable is also plugged in, RefConnect lists that port with the radio's name but won't select it, since it's **not** the gateway port. RefConnect can also pick a different port if a radio it recognizes (like an ID-52) is plugged in at the same time, or if other USB serial devices are plugged in. In that case, unplug the other device or select the cable's port yourself (see [Choosing a Port Manually](Connecting-Radios#choosing-a-port-manually)).
