# Troubleshooting

## Radio Connection Hints

RefConnect shows a hint just below the radio port selector explaining the state of the selected port. Here's what each one means and how to fix it.

| Hint | What it means | What to do |
|---|---|---|
| *(Radio)* is connected and responding. | Your radio answered RefConnect's DV Gateway check. | Nothing - you're ready to connect to a reflector! |
| Checking *(Radio)*… | RefConnect is checking whether your radio is ready. | Wait a few seconds. On Linux this can take up to 30 seconds after plugging in while ModemManager releases the port. |
| No radio detected. Connect your radio with a USB cable and turn it on. | No serial ports were found at all. | Check your cable and that your radio is powered on - see [[Connecting-Radios]]. |
| No radio detected. If this port is your radio, choose its protocol below; otherwise connect your radio with a USB cable and turn it on. | No recognized radio is plugged in, so RefConnect selected another port (usually the one you used last, or an unrecognized USB serial device). | If this is your radio's port (for example the IC-9700's data cable, or Bluetooth on Windows), check the **Protocol** selector and connect. Otherwise plug in and turn on your radio - see [[Connecting-Radios]]. |
| A radio is connected, but a different port is selected. | A radio was detected, but you've selected another port. | Select the port labelled with your radio's name, or press the refresh button to go back to the automatic selection. |
| This is the radio's CI-V control port. Choose its DV data port instead. | Your radio has two ports and you've selected the control port. | Select the port labelled `DV data`. |
| *(Radio)* found but not answering. *(Setup instructions for your radio)* | An Icom radio was found but didn't respond to RefConnect. | Follow the instructions in the hint, and make sure your radio's DV Gateway Terminal Mode is set up - see [[ICOM-IC-705]]. RefConnect checks again every 15 seconds, so the hint clears on its own once the radio is in Terminal mode. |
| *(Radio)* found. Put it in Reflector TERM mode (Menu 650) with Menu 985 set to USB/Bluetooth before connecting. | A Kenwood radio was found. | Follow the radio settings on the [[Kenwood-TH-D75]] page. |
| *(Radio)* found, but another program is using it. Close other radio software, then press refresh. | Another application has your radio's port open. | Close any other radio software (programming software, other gateway applications, etc.), then press the refresh button. |
| No permission to open *(port)*. Run "sudo usermod -aG dialout $USER", then log out and back in. | (Linux) Your user isn't allowed to open serial devices. | Run the command shown, then log out and back in. |
| Disconnect from the reflector to change radios. | The port selector is locked while you're connected. | Disconnect from the reflector to change your radio port. |

## Radio Disconnects

If your Kenwood radio is power cycled, unplugged, or loses its Bluetooth connection while you're linked to a reflector, RefConnect will log "Radio disconnected — reconnecting…" and keep trying to reopen the port. Once the radio is back you'll see "Radio reconnected." in the log - no need to reconnect manually.

## Link Messages

These messages show up in the log or status panel while you're connecting to a reflector or repeater, or while you're linked. See [[Linking-Reflectors]] for how linking works.

| Message | What it means | What to do |
|---|---|---|
| Linked to *(host)* module *(X)* (read-only: gateway may not relay your transmissions) | A DPlus gateway accepted your link, but only for listening. | You'll hear traffic, but your transmissions may not go out, and the gateway may drop you if you transmit. Make sure your callsign is registered with the [DStar Gateway system](https://regist.dstargateway.org/Dstar.do) and that registration has had time to propagate. |
| Link lost: no traffic from *(host)* for 30s | Nothing has come back from the reflector or gateway for 30 seconds. | Disconnect and connect again. If it keeps happening, check your internet connection and whether the reflector or repeater is up. If the link was read-only, the gateway probably dropped you for transmitting. |
| Link closed by the far end | The reflector or gateway ended your link. | Connect again. If it happens straight away, check the module and, for repeaters, the callsign. |
| connect rejected: no such repeater module | (DCS) The repeater gateway doesn't have the module you chose. | Check the repeater's callsign and module. |
| Your radio's UR is set to "       E" (echo test)… sent as CQCQCQ | Your radio tried to send a gateway command (echo, info, unlink) over the link. Gateways only accept these from their own RF users. | Set your radio's UR to `CQCQCQ`. For an echo test, link to a reflector's echo module (`E`). |
| Reflector audio from *(callsign)* paused for *(N)*s mid-transmission (network delay) — resumed. | A transmission stalled on the network for over a second, then carried on. RefConnect sent the header to your radio again so it keeps playing the audio. | Nothing - this is informational. If you see it a lot, the reflector or your network is congested. |
| Receiving voice from the reflector without a valid header — the radio may not play it. | Audio arrived without the header your radio needs. | Usually happens if you link part-way through someone's transmission. The next transmission should play normally. |
| *(XLX reflector)* may be behind a proxy… Try setting the Host field to the reflector's registry IP: *(IP)* | The XLX reflector's hostname points at a web proxy that doesn't carry reflector traffic. | Put the suggested IP in the Host field and connect again. |

## Updates

If the log says "Managed install detected — update via the package manager." and the update popup says the in-app updater is disabled, that's on purpose: RefConnect was installed from a `.deb`/`.rpm` package or an AppImage. Update with your package manager or download the new AppImage instead - see [Updates](Home#updates).

## Reporting an Unrecognized Radio

If your radio isn't recognized by RefConnect, please open an [issue](https://github.com/S7R4nG3/refconnect/issues) with your radio's model and the `detect:` lines from the RefConnect log. These include the USB details RefConnect needs to add support for your radio.
