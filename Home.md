Welcome to the RefConnect wiki!

The RefConnect application was built to be a platform-agnostic tool to allow you to link to DStar reflectors to your radios via an internet connection, avoiding any RF transmission.

By making the application platform-agnostic, you only have to learn how the application functions once and can use it on a wide variety of devices and machines with a uniform interface and controls.


## Getting Started

If you're new to DStar and have not yet configured/connected your radios, I would recommend checking out the [[Connecting-Radios]] page for details on how to connect your radio to your computer, then checking out the individual [[Kenwood-TH-D75]] or [[ICOM-IC-705]] pages for settings unique to those radios.

## Installation

The RefConnect application is a single executable compiled for multiple different Operating Systems. Simply run the executable to start the application!

Mac & Linux:

```shell
curl -fsSL https://raw.githubusercontent.com/S7R4nG3/refconnect/main/configs/setup.sh | sh
```

Windows (Powershell):

```powershell
iwr -useb https://raw.githubusercontent.com/S7R4nG3/refconnect/main/configs/setup.ps1 | iex
```

Additionally you can check out the latest [Releases](https://github.com/S7R4nG3/refconnect/releases) page to download a zip bundle containing the executable for your Operating System and processor type.

## Initial Setup

Setup within the RefConnect application is minimal, at a minimum you'll need to provide your callsign in the "Callsign" field, select the Reflector Type, Reflector ID, and Reflector Module, then plug in your radio and turn it on. RefConnect will detect your radio and select the correct serial port for you automatically - check that the hint under the port selector says your radio was found and hit Connect!

Additional configuration is available for Callsign Suffixes and Reflector Domains (for XRF/XLX reflectors).

Your reflector and callsign configuration are saved into a config file on your local machine under your user's home directory:

```
$HOME/.config/refconnect/config.yaml
```

You can specify different reflector configurations within this file and update the "last_used_reflector" to load a particular reflector configuration on-launch. Check out the project's [README](https://github.com/S7R4nG3/refconnect/blob/main/README.md) for specific details on the config file parameters.

