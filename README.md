# Nexus Lampe

A 3D printed shopware Nexus logo, lit from the inside by an ESP32 and ten
WS2812B pixels, that blinks when a pull request lands.

Built to be handed to colleagues: no credentials are baked into the firmware, so
each lamp is set up once by its own owner — over USB from a browser, or over the
lamp's own setup hotspot. Pull request events arrive over MQTT, which means no
port forwarding, no VPN and no Home Assistant required.

| | |
|---|---|
| [`firmware/`](firmware/) | ESPHome configuration, wiring notes, commissioning and troubleshooting |
| [`broker/`](broker/) | Mosquitto configuration and topic permissions for the self-hosted broker |
| [`installer/`](installer/) | Browser installer — flash and provision a lamp in one flow, no software to install |
| [`installer/architecture.html`](installer/architecture.html) | Illustrated overview: what talks to what, and the reasoning behind it |
| [`.github/workflows/release.yml`](.github/workflows/release.yml) | Builds the firmware and publishes the installer to GitHub Pages |
| [`.github/PR_FLASH_TESTLOG.md`](.github/PR_FLASH_TESTLOG.md) | Log of end-to-end checks of the PR-event automation |

## Set up a lamp

Open the installer page in Chrome or Edge, plug the lamp into a USB-C **data**
cable, and follow the two prompts. The lamp needs a 2.4 GHz network; the ESP32
has no 5 GHz radio.

What you should see: red, green, blue at power-on, then slow blue breathing while
it waits to be set up, then green once your password works, then white. From
there it is a lamp — and if you never connect it at all, it is still a lamp.
Later power-ons light the X from the crossing outwards, one ring per step
(running, WiFi, broker), so a lamp that hangs shows where.

## Updates

From 1.3.0 on, lamps install new firmware on their own. They check the
manifest on GitHub Pages every six hours, at power-on and at 03:00, and install
a newer version at 03:00 or, if they were off at night, within 15 minutes of
being switched on. They only ever move to a higher version.

A new image has 10 minutes after its first boot to reach the broker. If it does
not, the lamp reboots and the bootloader starts the previous image again; the
failed version is remembered and not tried a second time. This works on every
lamp, including those first flashed with 1.0.

Releasing therefore goes in two stages, both in
[`release.yml`](.github/workflows/release.yml):

1. Push a tag `v<project_version>`. The build lands in the **test channel**
   (`beta/manifest.json`) only; every other lamp keeps seeing the previous
   release. A lamp with the switch **Testkanal für Updates** turned on
   (Home Assistant, config section) checks it hourly and installs straight away.
2. Once the test lamp runs the new version and still blinks for pull requests,
   approve the waiting `approve-fleet` job in the Actions tab (environment
   `flotte`). The build then goes to the root manifest and reaches every lamp
   within a day.

## Security posture

The firmware image is published so that lamps in other people's homes can fetch
their own updates. That makes it downloadable by anyone, so everything inside it
is treated as public:

- The MQTT credential in the image is **subscribe-only** and restricted to
  `nexus/v1/pr/#`. Extracted from the binary, it lets someone read pull request
  events. It cannot publish, so it cannot fake them.
- The publish credential lives only in the n8n instance that turns GitHub
  events into MQTT messages, and never in an image.
- The API encryption key and the OTA password are LAN-scoped: using them requires
  already being on the same network as a lamp. For a desk ornament that is an
  accepted risk rather than an overlooked one.

## Topics

```
nexus/v1/pr/<repo>     n8n publishes here, never retained
nexus/v1/pr/+          every lamp subscribes here
{"event": "opened"}    opened | merged | closed | release | success | failure
```

Lamps ignore any other event, so the publisher can add new ones before every
lamp has the firmware that knows them (from 1.2.0 on; older lamps show unknown
events as `opened`).

## Watching a repository

Pull request events are published by an n8n workflow, not by workflow files in
the watched repositories: one GitHub trigger node per repository (events
`pull_request` and `release`) feeds a filter (`action` must be one of opened,
reopened, synchronize, closed, published), a small mapping step (`closed` +
`merged` → `merged`, a published release → `release`),
and an MQTT publish node using the publish-only credential — QoS 1 and
deliberately no retain flag, so a router reboot never replays last week's pull
request to the whole fleet. Adding a repository means adding one trigger node
in n8n; the repository itself needs no files, no secrets, and no setup.
