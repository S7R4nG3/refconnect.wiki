Welcome to the RefConnect wiki!

The RefConnect application was built to be a platform-agnostic tool to allow you to link your radios to DStar reflectors and repeaters via an internet connection, avoiding any RF transmission.

By making the application platform-agnostic, you only have to learn how the application functions once and can use it on a wide variety of devices and machines with a uniform interface and controls.


## Getting Started

If you're new to DStar and have not yet configured/connected your radios, I would recommend checking out the [[Connecting-Radios]] page for details on how to connect your radio to your computer, then checking out the individual [[Kenwood-TH-D75]], [[ICOM-IC-705]] or [[ICOM-IC-9700MK2]] pages for settings unique to those radios.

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

**Linux packages**

On Debian/Ubuntu and Fedora/RHEL you can install RefConnect from its signed package repositories (amd64 and arm64). After that, updates come through your normal system updates:

Debian/Ubuntu:

```shell
sudo curl -fsSLo /usr/share/keyrings/refconnect.gpg https://s7r4ng3.github.io/refconnect/refconnect.gpg
echo "deb [signed-by=/usr/share/keyrings/refconnect.gpg] https://s7r4ng3.github.io/refconnect/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/refconnect.list
sudo apt update && sudo apt install refconnect
```

Fedora/RHEL:

```shell
sudo curl -fsSLo /etc/yum.repos.d/refconnect.repo https://s7r4ng3.github.io/refconnect/rpm/refconnect.repo
sudo dnf install refconnect
```

Each [release](https://github.com/S7R4nG3/refconnect/releases) also has `.deb`, `.rpm` and `.AppImage` downloads. To run the AppImage, make it executable first (`chmod +x refconnect*.AppImage`).

> **NOTE!**
> The Linux builds need glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+, Fedora 36+). On older distributions `apt`/`dnf` will refuse to install the package.

## Updates

RefConnect checks for a new release every time it starts.

- **Installed with the setup script or a zip bundle** - RefConnect offers to install the update for you and restarts when it's done.
- **Installed from a `.deb`/`.rpm` package, the AUR, or an AppImage** - the in-app updater is turned off so it doesn't conflict with your package manager. Update with `sudo apt update && sudo apt upgrade`, `sudo dnf upgrade refconnect`, your AUR helper, or by downloading the new AppImage. If you installed a `.deb`/`.rpm` file by hand, add the package repository above so future updates arrive automatically.

## Initial Setup

Setup within the RefConnect application is minimal, at a minimum you'll need to provide your callsign in the "Callsign" field, select the Reflector Type, Reflector ID, and Reflector Module, then plug in your radio and turn it on. RefConnect will detect your radio and select the correct serial port for you automatically - check that the hint under the port selector says your radio was found and hit Connect!

Want to link to a repeater instead? Flip the **Reflector ⟷ Repeater** switch at the top of the Connect panel. Use **Save profile** to keep the reflectors and repeaters you use often. See [[Linking-Reflectors]] for both.

You can also set a callsign suffix, and you can edit the Host field if a reflector needs a different hostname or IP address.

Your reflector and callsign configuration are saved into a config file on your local machine under your user's home directory:

```
$HOME/.config/refconnect/config.yaml
```

Your saved reflector and repeater profiles live in this file under `reflectors`, along with their friendly names (`label`) and the profile sort order (`ui.profile_sort`). You can edit them by hand, or set `last_used_reflector` to choose which profile loads on launch. Check out the project's [README](https://github.com/S7R4nG3/refconnect/blob/main/README.md) for specific details on the config file parameters.

