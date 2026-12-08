<p align="center">
  <img src="custom_components/homeconnect/brand/icon.png" alt="Home Connect" width="128" height="128"/>
</p>

<p align="center">
  <a href="https://github.com/renaudallard/homeassistant_homeconnect/releases/latest">
    <img src="https://img.shields.io/github/v/release/renaudallard/homeassistant_homeconnect?label=version&style=flat-square&sort=semver" alt="Latest release"/>
  </a>
  <a href="https://github.com/renaudallard/homeassistant_homeconnect/releases">
    <img src="https://img.shields.io/github/downloads/renaudallard/homeassistant_homeconnect/total?style=flat-square&label=downloads" alt="Downloads"/>
  </a>
  <a href="https://github.com/renaudallard/homeassistant_homeconnect/actions/workflows/validate.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/renaudallard/homeassistant_homeconnect/validate.yml?style=flat-square&label=hacs%20%2F%20hassfest" alt="Validate"/>
  </a>
  <a href="https://github.com/renaudallard/homeassistant_homeconnect/actions/workflows/test.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/renaudallard/homeassistant_homeconnect/test.yml?style=flat-square&label=tests" alt="Tests"/>
  </a>
  <a href="https://www.home-assistant.io/">
    <img src="https://img.shields.io/badge/Home%20Assistant-2026.9%2B-41BDF5?logo=home-assistant&logoColor=white&style=flat-square" alt="Home Assistant"/>
  </a>
  <a href="https://hacs.xyz">
    <img src="https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square" alt="HACS"/>
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/github/license/renaudallard/homeassistant_homeconnect?style=flat-square" alt="License"/>
  </a>
</p>

---


---

**Home Connect NG** brings your **Bosch, Siemens, Neff, Gaggenau, Thermador
and Balay** appliances into Home Assistant: washers, dryers, dishwashers,
ovens, hobs, hoods, fridges, coffee machines and more.

- **Sign in with your normal Home Connect account.** No developer account,
  no API keys to create.
- **Cloud or local.** Reach your appliances through the Home Connect cloud,
  or directly over your own network, so they keep working when the internet
  is down.
- **Everything the appliance offers.** Entities are built from the
  appliance's own description, so you get its settings, options, programmes
  and commands, even on models nobody has tested.
- **Live updates.** A finished wash shows up the moment it happens.
- **Dashboard cards** that look like the Home Connect app, for dishwashers,
  hobs, fridges and every other programme appliance.

> Unofficial. Not affiliated with, endorsed by, or supported by BSH Hausgeräte
> or any of its brands. Needs Home Assistant **2026.9 or newer**.

## Contents

- [Installing](#installing)
- [Setting up](#setting-up)
- [Cloud or local](#cloud-or-local)
- [What you get](#what-you-get)
- [Dashboard cards](#dashboard-cards)
- [Troubleshooting](#troubleshooting)
- [Reporting a problem](#reporting-a-problem)
- [Compared to the built-in integration](#compared-to-the-built-in-integration)

## Installing

**With HACS (recommended):** search for **Home Connect NG** in
[HACS](https://hacs.xyz), install it and restart Home Assistant.

**By hand:** copy `custom_components/homeconnect` from the
[latest release](https://github.com/renaudallard/homeassistant_homeconnect/releases/latest)
into the `custom_components` folder of your Home Assistant configuration, and
restart.

This integration's domain is `homeconnect`, so it can be installed next to the
built-in Home Connect integration (`home_connect`).

## Setting up

Pair your appliances with the Home Connect app first. Then:

1. Go to **Settings → Devices & services → Add integration** and pick
   **Home Connect NG**. Home Assistant often offers it by itself once it
   notices an appliance on your network.
2. Open the link the setup form shows and sign in with the account you use in
   the Home Connect app.
3. You end up on a Home Connect page that may show a QR code. **Ignore the
   page and copy the full address from your browser's address bar.**
4. Paste that address into the setup form.

That's the only time you sign in. If the login ever stops working, Home
Assistant asks you to sign in again. You have to use the same account.

The sign-in page is protected by a captcha, so there is no way to skip the
browser step.

## Cloud or local

You choose how Home Assistant reaches your appliances during setup. You can
change it later with **Reconfigure** on the integration, without signing in
again or losing any entities or history.

| Option | What it does |
| --- | --- |
| **Straight to the appliances where possible, the cloud for the rest** (default) | Appliances found on your network are reached directly, the rest through the cloud. |
| **Straight to the appliances, on this network** | Every appliance is reached directly. One that can't be reached that way stays unavailable, with a repair notice saying why. |
| **Through the Home Connect cloud** | Every appliance is reached through the cloud. |

|  | Cloud | Direct (local) |
| --- | --- | --- |
| Works away from home | yes | no, Home Assistant must be on the same network |
| Works when the internet is down | no | yes |
| Counts against Home Connect's daily request limit | yes | practically not |
| Programme and value names | in your language | as the appliance's own keys, e.g. `GC40` |

**For local control:**

- Home Assistant must be on the same network as the appliances. Appliances
  announce themselves with mDNS (`_homeconnect._tcp`), and that is how Home
  Assistant finds them. When running Home Assistant in Docker or Podman, use
  host networking, or it won't see those announcements.
- An account is still needed. Each appliance's key and description are
  downloaded once from your account and kept. After that, the cloud is only
  asked for the list of appliances every 30 minutes.

**One appliance misbehaving locally?** With "where possible", open
**Configure** on the integration and tick the appliances that should always go
through the cloud.

## What you get

Every appliance becomes a device, with entities for whatever it offers:

| The appliance has | You get |
| --- | --- |
| settings and options you can change | switches, selects, numbers and text boxes |
| readings | sensors and binary sensors |
| programmes | a **Programme** select, plus **Start programme** and **Stop programme** buttons |
| commands | a button each |
| warnings (door open, salt low, ...) | a binary sensor each |
| a programme finishing | a **Programme** event: `finished`, `aborted`, `preheat_finished` or `alarm_clock_elapsed` |
| time remaining | a duration sensor and a **Finish at** timestamp |
| lights | a light entity, with brightness and colour where available |

Every appliance also gets:

- **Connection**: whether the appliance is answering right now.
- **Transport**: whether it is reached through the `cloud` or `local`ly.

**Delayed start:** set the **Start in relative** or **Finish in relative**
time entity, then press
**Start programme**. The delay is sent along with the start.

**For automations**, use the **Programme** event to react to a programme
finishing. Readings with a fixed set of values also carry a `value` attribute
with the appliance's own key, such as
`BSH.Common.EnumType.OperationState.Run`, which stays the same whatever
language Home Assistant is set to.

A few commands are disabled by default because they are hard to undo: factory
reset, firmware download and update, switching off the appliance's Wi-Fi, and
contacting customer service. Enable one on the appliance's device page if you
need it.

## Dashboard cards

The integration comes with four dashboard cards. They are registered
automatically; after installing or upgrading, reload your browser once and
they appear in the card picker.

| Card | For | Shows |
| --- | --- | --- |
| `custom:homeconnect-dishwasher-card` | dishwashers | programme, energy and water forecast, options, power, child lock, start and stop |
| `custom:homeconnect-appliance-card` | washers, dryers, ovens, coffee machines and other programme appliances | programme, forecast, the programme's options, power, start and stop |
| `custom:homeconnect-hob-card` | hobs | each cooking zone, laid out the way your hob's zones really are (display only) |
| `custom:homeconnect-cooling-card` | fridges and freezers | each compartment's temperature, and modes such as super, eco and holiday |

<p align="center">
  <img src="images/dishwasher-card.png" alt="The dishwasher card" width="320"/>
  &nbsp;&nbsp;
  <img src="images/hob-card.png" alt="The hob card" width="400"/>
</p>

With one appliance of a kind, the card finds it by itself:

```yaml
type: custom:homeconnect-dishwasher-card
```

With more than one, pick the device in the card editor, or in YAML:

```yaml
type: custom:homeconnect-dishwasher-card
device: <device id>
name: Kitchen dishwasher
```

If your dashboard resources are managed in YAML, add each card as a resource
of type `module` yourself, at `/homeconnect/homeconnect-<name>-card.js`.

The hob card is a display only: a hob confirms every change at its own panel,
so you are standing there anyway. Tap a zone to see its history.

## Troubleshooting

**All controls are unavailable.** Remote control isn't enabled on the
appliance. Turn on remote control (or remote start) on the appliance's own
panel; the Home Connect app greys out the same controls. **Start programme**
needs remote start on top of that.

**Every entity is unavailable.** Check the **Connection** sensor. Through the
cloud, the appliance may have lost its Wi-Fi connection. Locally, Home
Assistant may not see it on the network; see [Cloud or local](#cloud-or-local).

**The programme list is empty or short.** That's the appliance's choice: it
offers nothing while it is off or its door is open, and only the running
programme while it is busy.

**An option is unavailable.** It doesn't belong to the selected programme. A
wool wash, for example, has no spin speed setting. Pick a programme that has
it.

**A repair says an appliance has never answered.** Usually the appliance is
switched off. Some appliances, hobs above all, only connect to the cloud while
in use. The notice disappears once the appliance answers.

**Values show as codes like `GC40` instead of `40 °C`.** That's normal for
local control: appliances don't send translations, and names come from the
appliance's own description.

**Wi-Fi signal strength is disabled for a local appliance.** Appliances report
it as zero over a local connection, so it's off by default.

**An action is refused.** The appliance gives a reason, and Home Assistant
shows it. It usually says what to do, such as closing the door.

## Reporting a problem

Open an [issue](https://github.com/renaudallard/homeassistant_homeconnect/issues)
and attach the **diagnostics** from the appliance's device page (**⋮ →
Download diagnostics**). They contain everything the appliance said about
itself, with tokens and serial numbers removed. For an appliance model the
integration hasn't seen before, a report can't be looked into without them.

For problems with a control, also include a debug log:

```yaml
logger:
  logs:
    custom_components.homeconnect: debug
```

## Compared to the built-in integration

Home Assistant's own Home Connect integration uses the public developer API,
through the cloud only, and supports a fixed list of features. This one:

- builds entities from everything the appliance describes. On one Bosch
  dishwasher it creates 49 entities before the first reading even arrives;
  the built-in integration covers 19 of that dishwasher's features;
- can work without the cloud;
- needs no developer account. The developer API allows 1000 requests a day,
  after which the account is blocked for up to a day. Reached locally, this
  integration makes 48 requests a day in total.

---

How it all works, from the login to every endpoint it calls, is in
[docs/how-it-works.md](docs/how-it-works.md). Want to help? See
[CONTRIBUTING.md](CONTRIBUTING.md).
