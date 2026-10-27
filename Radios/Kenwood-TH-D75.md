# Kenwood TH-D75

The Kenwood TH-D75 is another great radio with a variety of connection methods available for its DV Gateway Terminal mode.

Depending on what type of machine you'll be using with RefConnect, you can connect your radio via USB-C or potentially Bluetooth!

This guide will walk you through all the necessary settings on your radio to use its DV Gateway Terminal mode with the RefConnect application to link to reflectors around the world via the internet!

## DStar Registration

Depending on the reflectors you're intending to connect to, it is highly recommended that you complete registration with the DStar system to allow connectivity with all standard REF reflectors.

You can follow the simple "New User Registration" instructions directly on the [DStar Gateway system](https://regist.dstargateway.org/Dstar.do).

Once you have registered, there is generally a propagation time that is required to propagate your registration details to all of the REF reflectors, so keep that in mind if you're attempting to register and immediately jump on the air! (See the new user registration details for more information)

## Radio Settings

**DStar Settings**
[610]  Menu -> Digital -> TX/RX -> My Callsign -> (Your Callsign)
[611]  Menu -> Digital -> TX/RX -> TX Message -> (Optional TX Message)

**DV Gateway Settings**
[651]  Menu -> Digital -> DV Gateway -> My Callsign -> (Your Callsign)
[652]  Menu -> Digital -> DV Gateway -> RPT1 -> DIRECT
[653]  Menu -> Digital -> DV Gateway -> RPT2 -> DIRECT
[654]  Menu -> Digital -> DV Gateway -> Device Information -> TH-D75

Before enabling the DV Gateway Terminal mode, you must identify the method you want to use to connect your radio to the RefConnect application - either USB or Bluetooth. You must set this connection method under the DV Gateway Interface settings:

[985]  Menu -> Configuration -> Interface -> DV Gateway -> (Bluetooth/USB)

Finally enable DV Gateway Terminal Mode:
[650]  Menu -> Digital -> DV Gateway -> DV Gateway Mode -> Reflector TERM Mode

Update your reflector destination to Use Reflector:
Select Channel A (A/B Button) -> Hold UP Arrow on D-Pad -> Reflector -> Use Reflector

You're now ready to connect your radio to your machine, start RefConnect, and get linked up!

## Connecting

Windows and Linux machines both support the ability to use the TH-D75 over USB **AND** Bluetooth! Unfortunately MacOS has a driver limitation that cannot be worked around...

For more details instructions on connecting via USB & Bluetooth, see the [Connecting-Radios page](./Connecting-Radios.md).

If your radio drops off while you're linked to a reflector (power cycled, USB unplugged, or Bluetooth disconnected), you don't need to reconnect manually. RefConnect will log "Radio disconnected — reconnecting…" and keep trying to reopen the port, then log "Radio reconnected." once the radio is back.