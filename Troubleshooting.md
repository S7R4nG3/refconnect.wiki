# Troubleshooting

## Radio Connection Hints

RefConnect shows a hint just below the radio port selector explaining the state of the selected port. Here's what each one means and how to fix it.

| Hint | What it means | What to do |
|---|---|---|
| *(Radio)* is connected and responding. | Your radio answered RefConnect's DV Gateway check. | Nothing - you're ready to connect to a reflector! |
| Checking *(Radio)*… | RefConnect is checking whether your radio is ready. | Wait a few seconds. |
| No radio detected. Connect your radio with a USB cable and turn it on. | No known radio was found on any port. | Check your cable and that your radio is powered on. If you're using Bluetooth on Windows, or a radio RefConnect doesn't recognize, select its port and choose its protocol yourself - see [[Connecting-Radios]]. |
| A radio is connected, but a different port is selected. | A radio was detected, but you've selected another port. | Select the port labelled with your radio's name, or press the refresh button to go back to the automatic selection. |
| This is the radio's CI-V control port. Choose its DV data port instead. | Your radio has two ports and you've selected the control port. | Select the port labelled `DV data`. |
| *(Radio)* found but not answering. *(Setup instructions for your radio)* | An Icom radio was found but didn't respond to RefConnect. | Follow the instructions in the hint, and make sure your radio's DV Gateway Terminal Mode is set up - see [[ICOM-IC-705]]. |
| *(Radio)* found. Put it in Reflector TERM mode (Menu 650) with Menu 985 set to USB/Bluetooth before connecting. | A Kenwood radio was found. | Follow the radio settings on the [[Kenwood-TH-D75]] page. |
| *(Radio)* found, but another program is using it. Close other radio software, then press refresh. | Another application has your radio's port open. | Close any other radio software (programming software, other gateway applications, etc.), then press the refresh button. |
| No permission to open *(port)*. Run "sudo usermod -aG dialout $USER", then log out and back in. | (Linux) Your user isn't allowed to open serial devices. | Run the command shown, then log out and back in. |
| Disconnect from the reflector to change radios. | The port selector is locked while you're connected. | Disconnect from the reflector to change your radio port. |

## Radio Disconnects

If your Kenwood radio is power cycled, unplugged, or loses its Bluetooth connection while you're linked to a reflector, RefConnect will log "Radio disconnected — reconnecting…" and keep trying to reopen the port. Once the radio is back you'll see "Radio reconnected." in the log - no need to reconnect manually.

## Reporting an Unrecognized Radio

If your radio isn't recognized by RefConnect, please open an [issue](https://github.com/S7R4nG3/refconnect/issues) with your radio's model and the `detect:` lines from the RefConnect log. These include the USB details RefConnect needs to add support for your radio.
