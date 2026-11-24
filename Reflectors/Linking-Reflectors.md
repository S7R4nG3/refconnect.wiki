# Linking to Reflectors & Repeaters

RefConnect can link your radio to a DStar **reflector** (REF, XRF, XLX or DCS) or straight to a **repeater's gateway**. You pick which one with the **Reflector ⟷ Repeater** switch at the top of the Connect panel.

Before linking, make sure your radio is connected and the hint under the port selector says it's ready - see [[Connecting-Radios]].

## The Connect Panel

| Field | Reflector mode | Repeater mode |
|---|---|---|
| **Profile** | Your saved reflector profiles | Your saved repeater profiles |
| **Type** | `REF`, `XRF`, `XLX` or `DCS` - sets the protocol and port | *(hidden)* |
| **Protocol** | *(hidden)* | `DPlus` (default), `DExtra` or `DCS` |
| **ID** / **Repeater** | The reflector number, e.g. `001` | The repeater's callsign **without** the module, e.g. `W4ABC` |
| **Host** | Filled in for you from the Type and ID | The repeater gateway's hostname or IP - you have to enter this |
| **Link** | A clickable copy of the Host so you can check it and open the reflector's status page |  |
| **Module** | The reflector module, `A`-`Z` | The repeater module, `A`-`Z` |
| **Callsign** | Your callsign, plus the gateway suffix selector next to it | Same |

Your callsign and suffix are shared by every profile. The suffix is the 8th character of your callsign as it appears in the Via/Peer column on reflector dashboards (`D` by default).

> **NOTE!**
> The Reflector ⟷ Repeater switch is locked from the moment you press Connect until you Disconnect.

## Linking to a Reflector

1. Leave the switch on **Reflector**.
2. Choose the reflector **Type**. RefConnect uses the matching protocol and port:

    | Type | Protocol | Port | Default host |
    |---|---|---|---|
    | REF | DPlus | 20001 | `ref<ID>.dstargateway.org` |
    | XRF | DExtra | 30001 | `xrf<ID>.openquad.net` |
    | XLX | DExtra | 30001 | `xlx<ID>` - finish the hostname yourself |
    | DCS | DCS | 30051 | `dcs<ID>.xreflector.net` |

3. Enter the reflector **ID** (e.g. `001`). The **Host** updates as you type.
4. Choose the **Module** (e.g. `C`).
5. Press **Connect**.

**Using a different host**

The Host field is fully editable. If the default hostname is wrong for your reflector, or you need to use an IP address, type it in. Once you've edited the host, changing the ID won't overwrite it, but changing the Type will reset it.

Some XLX reflectors sit behind a web proxy such as Cloudflare. The hostname resolves, but the proxy doesn't pass the reflector's UDP traffic. If an XLX link fails, RefConnect looks the reflector up in the XLX registry. If it finds a different address, it logs a message like "XLX123 may be behind a proxy… Try setting the Host field to the reflector's registry IP: …". Put that IP in the Host field and connect again.

**REF reflectors and DStar registration**

Before each DPlus (REF) link, RefConnect checks in your callsign with the DStar gateway authentication server (`auth.dstargateway.org`), just like other DPlus clients do. If your callsign isn't registered, REF reflectors and DPlus gateways may refuse the link or give you a read-only link. Register first - see the "DStar Registration" section on the [[ICOM-IC-705]] or [[Kenwood-TH-D75]] page.

## Linking to a Repeater

*Added in v0.16.0*

RefConnect can link directly to a repeater's gateway, so you can talk through a repeater from anywhere.

1. Flip the switch at the top of the Connect panel to **Repeater**.
2. Enter the repeater's callsign in the **Repeater** field, **without** the module (e.g. `W4ABC`, up to 7 characters).
3. Enter the repeater gateway's address in **Host**. RefConnect can't work this out from the callsign, so you'll need it from the repeater's dashboard or its sysop.
4. Choose the **Module**. Most repeaters use `A` for 23cm, `B` for 70cm and `C` for 2m.
5. Choose the **Protocol**. `DPlus` is the default and works with most repeater gateways (ircDDBGateway, DStarGateway, QnetGateway and Icom G2). Use `DExtra` or `DCS` if the repeater's sysop tells you to.
6. Press **Connect**.

Things to know about repeater links:

- **Echo tests and other UR commands don't work over a link.** Gateways only accept one-letter UR commands (like `E` for echo, `I` for info or `U` for unlink) from their own RF users. If your radio's UR is set to one of these, RefConnect sends `CQCQCQ` instead and logs a note. For an echo test, link to a reflector's echo module (`E`) with UR set to `CQCQCQ`.
- **Some gateways only give out read-only links.** If the log shows "(read-only: gateway may not relay your transmissions)", you'll hear the repeater, but your transmissions may not go out on the air, and the gateway may drop you if you transmit. This usually means your callsign isn't registered with the DStar gateway system.
- **ircDDB.** RefConnect doesn't announce you on ircDDB while you're on a repeater link. The repeater's own gateway does that.

## Saving Profiles

Profiles let you save a reflector or repeater and switch back to it with one click from the **Profile** dropdown. They're stored in your `config.yaml` (see [[Home]]), so you can copy that file to another machine to bring your profiles with you.

- **Save profile** - saves the current fields. A popup asks for a friendly name. Keep the default or type something like `Club net`. The dropdown then shows it as `Club net (REF001 C)`. Saving the same reflector/module or repeater/module again updates the existing profile.
- **Delete profile** - removes the selected profile.
- **Sorting** - the three icon buttons at the top right of the panel sort the dropdown by saved order, A-Z, or most recently connected. Hover over a button to see which is which. Your choice is remembered.

Reflector and repeater profiles are kept in separate lists. The dropdown only shows profiles for the mode you're in, and each mode remembers which profile you had selected. RefConnect always starts in Reflector mode with your last-used reflector selected. Switching to Repeater mode opens your last-used repeater profile.

## Link Status

The status panel and log show the state of your link:

- "Linked to *(host)* module *(X)*" - you're connected.
- "Link lost: no traffic from *(host)* for 30s" - the reflector or gateway has gone quiet. Disconnect and connect again.
- "Link closed by the far end" - the reflector or gateway dropped your link.

See [[Troubleshooting]] for other messages and what to do about them.
