# VeSync with Cosori Turbo Tower Pro

[![GitHub stars](https://img.shields.io/github/stars/KindOfNerdy/ha-vesync-turbotower?style=social)](https://github.com/KindOfNerdy/ha-vesync-turbotower)

[Deutsch](README.de.md)

> **Built with AI.** The code and docs added on top of the official integration are written with AI. I test them on my own Turbo Tower Pro.

Fork of the official Home Assistant **VeSync** integration that adds support for the **Cosori Turbo Tower Pro Smart** (CAF-DC111S-AEU / CAF-DC113S-ADE), a dual-basket air fryer.

> **Unofficial.** Replaces the built-in VeSync integration (same domain `vesync`). Your existing login and devices (e.g. purifiers) are kept. The goal is to upstream everything to [pyvesync](https://github.com/webdjoe/pyvesync) and Home Assistant Core, which will make this fork obsolete. Not affiliated with or endorsed by VeSync or COSORI; product names are trademarks of their respective owners.

## Safety

> [!WARNING]
> **Remote start is at your own risk.** *Start* and `vesync.start_cook` with `send_only: false` start heating immediately, without anyone at the appliance. In the EU, the VeSync app asks you to start cooking with the Start/Pause button on the appliance (IEC/EN 60335-1, IEC/EN 60335-2-9). *Send to appliance* and `vesync.start_cook` by default do that: the settings are transferred, and cooking starts when you press the button. The *Start* and *Start both* buttons are therefore disabled for new installations; enable them under the device's entities if you want to start remotely. Never leave the appliance unattended while cooking.
>
> This integration is provided as is, without warranty or liability, as stated in the [license](LICENSE).

## Added

Based on the VeSync integration of Home Assistant 2026.12, which already has per basket: cooking status, set temperature and time, current temperature, cooking end, Pause/Resume/Stop buttons and the Sync sensor. Built like the Core integrations for ovens (Home Connect, Miele), so it can move into Core later without big changes. On top of that:

- A program chosen on the fryer but not started stays visible (status "Standby" with its values)
- Faster polling while a basket is active
- Program (dropdown), temperature and time per basket; values come from the fryer's presets
- Buttons per basket: **Start** (starts right away, disabled by default), **Send to fryer** (start with the button on the fryer)
- For both baskets: start mode (Separate, Sync = finish together, Match), Start both, Send both to fryer, Pause all, Resume all, Stop all, Leave Sync
- Events per basket for automations: ready, started, paused, resumed, basket out, finished, stopped
- Firmware shown for the air fryer
- Actions for recipes:
  - `vesync.start_cook` – one basket or both (separate, Sync, Match); empty values = fryer preset; only sends to the fryer by default; `send_only: false` starts right away
  - `vesync.set_preset`, `vesync.reset_preset` – change/reset the fryer's program presets

Good to know: a program chosen on the control panel but not started can only be cancelled on the fryer – the cloud refuses to stop it. Anything sent from Home Assistant can be stopped.

Example recipe script:

```yaml
action: vesync.start_cook
data:
  basket: "1"
  program: airfry
  temperature: 200
  duration: 18
```

### Card and recipes

For a ready-made dashboard there is a separate card, [VeSync Air Fryer Card](https://github.com/KindOfNerdy/vesync-airfryer-card): status, controls for both baskets and a recipe list in one card, installable from the Marketplace. The same repository has a script blueprint ("Turbo Tower recipe") that creates recipes like the example above without writing YAML.

### Upgrading to 0.6.0

Version 0.6.0 needs Home Assistant 2026.12 and is based on its VeSync integration. Pause, Resume and Stop per basket are now Core's buttons; existing ones keep their entity IDs. The "preheating set time" sensor is only created for fryers with a preheat function, so it may show as no longer provided – you can remove it under *Settings → Devices*.

### Upgrading from 0.3.x

Version 0.4.0 renames "zone" to "basket" and replaces entities: new entity IDs, the "Direct start" switch is gone (use the "Send to fryer" buttons), pause and resume are separate buttons, the actions `stop`, `pause`, `resume` and `quit_sync` are gone (use the buttons). In `start_cook`, `zone` is now `basket` and `direct_start` became `send_only`. Remove the old entities under *Settings → Devices* and update dashboards/automations.

## Fixes on top of pyvesync 3.6.0

Based on pyvesync 3.6.0, which now includes pause/resume, Sync/Match, `cookEnd` and sending a program to the fryer (`ready_start`) from our contributions. Only applied while pyvesync still needs them:

- Bake from 80 °C as in the manual ([#598](https://github.com/webdjoe/pyvesync/issues/598), [#613](https://github.com/webdjoe/pyvesync/pull/613))
- Air fryer firmware is checked too ([#601](https://github.com/webdjoe/pyvesync/pull/601))
- A program chosen on the control panel but not started keeps its values (instead of looking like "off")

## Installation

**Home Assistant 2026.11 and later (Marketplace):**

1. Add the repository (*Add from link*, `https://github.com/KindOfNerdy/ha-vesync-turbotower`, type *Integration*):

   [![Open your Home Assistant instance and show your custom repositories in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repositories.svg)](https://my.home-assistant.io/redirect/marketplace_repositories/)

2. Install "VeSync (Turbo Tower)" and confirm replacing the built-in integration:

   [![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=KindOfNerdy&repository=ha-vesync-turbotower&category=integration)

3. Restart Home Assistant.
4. Set up the integration (skip this if VeSync is already set up):

   [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=vesync)

**Earlier versions:** in HACS, add this repository as a custom repository of type *Integration*, then install it:

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=KindOfNerdy&repository=ha-vesync-turbotower&category=integration)

To go back to the official integration, remove it in the Marketplace and restart.

## Support

If this saves you time, a ⭐ on GitHub helps others find the integration. And if you like, you can [buy me a coffee on Ko-fi](https://ko-fi.com/kindofnerdy) ☕

## License

Apache-2.0, like Home Assistant Core. Based on `homeassistant/components/vesync` from home-assistant/core (see `custom_components/vesync/UPSTREAM.md`).
