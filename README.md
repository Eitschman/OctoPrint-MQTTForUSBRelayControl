# MQTT for USB Relay Control

Control your 3D printer's USB relays from Home Assistant using MQTT and automatic
device discovery.

MQTT for USB Relay Control bridges the existing OctoPrint USB Relay Control and
OctoPrint-MQTT plugins without requiring additional hardware, MQTT connections or
manual Home Assistant YAML configuration.

**Stable release: [0.1.0](https://github.com/Eitschman/OctoPrint-MQTTForUSBRelayControl/releases/tag/0.1.0).**
The owner confirms human review, successful real-hardware use and installation from
the public beta URL. See the [release notes](docs/public/release-notes-0.1.0.md).
Licensed under [AGPL-3.0-or-later](LICENSE). Maintainer: Eitschman.
Official OctoPrint Plugin Repository registration was submitted on 2026-11-27
in [PR #1523](https://github.com/OctoPrint/plugins.octoprint.org/pull/1523)
and is awaiting review.

## Typical use cases

- Automate 3D printer enclosure lighting.
- Control printer enclosure ventilation and exhaust fans.
- Expose USB relay channels as Home Assistant switches, lights or fans.
- Integrate supported USB HID relays into smart home automations.
- Control and monitor OctoPrint USB relays through MQTT.

## Key features

- Automatic Home Assistant MQTT discovery.
- Relay state feedback verified by controller readback.
- Independent control of configured relay channels.
- Event-driven operation without hardware polling.
- Reuses the existing OctoPrint-MQTT connection.
- No additional USB drivers required by this companion.
- Works with Docker-based OctoPrint when USB Relay Control already has working USB access.

Switch, Light and Fan entities provide binary ON/OFF control. Controller readback
confirms reported relay state bits, not electrical power at the connected load.

The companion uses existing relay objects and MQTT helpers. It never opens USB
or a second MQTT connection, polls hardware, changes the original plugin on disk,
or calls another plugin over HTTP. ON and OFF are verified by reading the
controller-reported relay state. Unknown state stays unknown. Retained commands
are rejected.

MQTT helper acceptance does not prove delivery. Subscriptions use the upstream
helper's effective QoS 0. Publications request QoS 0, retained storage and no offline
queue. Reconnection reads current state instead of replaying a message history.

## Development

Python 3.11 or later is required. The primary contract targets OctoPrint 2.0.1,
USB Relay Control 1.0.0 and OctoPrint-MQTT 0.8.19 or 0.8.20.

```sh
uv sync --group dev
uv run python tools/prepare_upstream.py
uv run pytest
uv run ruff check .
```

Source preparation downloads checksum-pinned public upstream fixtures explicitly.
Tests use synthetic hardware and require no private tools, services or credentials.
Do not point integration tests at an existing printer or Home Assistant instance.

## User and maintainer documentation

- [Installation and configuration](docs/public/installation.md) · [Deutsche Anleitung](docs/public/installation-de.md)
- [MQTT topics and availability](docs/public/mqtt-topics.md)
- [Compatibility and actual test matrix](docs/public/compatibility.md)
- [Architecture](docs/public/architecture.md) · [14 design decisions](docs/adr/0001-companion.md)
- [Troubleshooting](docs/public/troubleshooting.md) · [Privacy](docs/public/privacy.md)
- [Portable development and tests](docs/public/development.md)
- [Authorized hardware test plan](docs/public/manual-test-plan.md) · [Development report](docs/public/development-report.md)
- [Contributing](CONTRIBUTING.md), [support](SUPPORT.md), [security](SECURITY.md), [changelog](CHANGELOG.md)
- [Screenshots](docs/public/screenshots.md) · [Release notes](docs/public/release-notes-0.1.0.md)
- [Upstream notices](THIRD_PARTY_NOTICES.md)

Expose individual channels as binary switches, lights or fans. Integration starts
disabled; original configuration and hardware ownership remain with USB Relay Control.
Active Low is applied to logical state. Multiple channels are independent, but identical
VID/PID boards cannot be selected independently by the original driver.

Without polling, only observed software operations and defined reconciliation events
refresh state. Arbitrary untouched hardware faults or external state changes may remain
undetected. A filesystem clone must receive a confirmed new offline instance identity
before MQTT use. See the installation guide for safe cleanup and uninstall behavior.

Development is AI-assisted. The owner has confirmed human review and real-hardware
installation/testing; detailed case-by-case results are not claimed. The update hook
points to this public repository and uses normal OctoPrint release checks. Install
only a tag listed on the releases page; branch snapshots are development sources.

## Architecture and prerequisites

```mermaid
flowchart LR
    HA[Home Assistant] <--> Broker[Existing MQTT broker]
    Broker <--> MQTT[OctoPrint-MQTT]
    MQTT <-->|Existing helpers and Plugin Messages| Companion[Companion worker]
    Companion <-->|Instance adapter and verified reads| Original[USB Relay Control]
    Original <--> USB[Existing relay objects and hardware]
    Companion -->|Plugin Messages| UI[Companion and original browser views]
```

Use an existing supported OctoPrint installation, USB Relay Control 1.0.0 and MQTT
0.8.19/0.8.20 with its Last Will enabled. The software-tested OctoPrint minimum is
1.11.2; the primary matrix uses 2.0.1. Home Assistant must already consume the same
broker with discovery enabled. No broker in the printer's Docker host and no extra
MQTT credentials are needed: connection, authentication and TLS remain owned by MQTT.
Original USB access and permissions must already work; this companion installs no
drivers and makes no host permission changes.

## Installation and configuration

In OctoPrint, open **Settings → Plugin Manager → Get More → from URL** and paste:

```text
https://github.com/Eitschman/OctoPrint-MQTTForUSBRelayControl/archive/refs/tags/0.1.0.zip
```

Install, restart OctoPrint and confirm version **0.1.0**. Existing companion settings
are preserved when upgrading from the beta. Back up the OctoPrint configuration
before upgrading. See the [English instructions](docs/public/installation.md) or
[German instructions](docs/public/installation-de.md).

Open **Settings → MQTT for USB Relay Control**, enable integration and select each
existing channel to expose. Choose a binary Switch, Light or Fan and optional HA name,
then Save. No second physical-device configuration or manual HA YAML is required.
Active High/Low, VID/PID and channel are inherited from the original configuration.
Use Read current states for an explicit resync; it reads and does not apply defaults.
Missing prerequisites, unknown readback and helper failures remain visible diagnostics.

## MQTT and discovery example

For a synthetic UUID `11111111-2222-4333-8444-555555555555`, default base `octoPrint`
and channel 1 on `16c0:05df`, topics are:

```text
octoPrint/usbrelay/11111111-2222-4333-8444-555555555555/16c0-05df/1/set
octoPrint/usbrelay/11111111-2222-4333-8444-555555555555/16c0-05df/1/state
octoPrint/usbrelay/11111111-2222-4333-8444-555555555555/16c0-05df/1/availability
```

Send exact, **non-retained** `ON` or `OFF` only to `/set`. The discovery identifier is
the UUID without hyphens followed by normalized VID, PID and channel. The generated
configuration contains `command_topic`, `state_topic`, `payload_on: ON`,
`payload_off: OFF`, `retain: false`, `optimistic: false`, `qos: 0`, one shared instance
device and both availability sources with `availability_mode: all`. Light and Fan
remain binary: no brightness, color or speed features are advertised. Full payload
examples and cleanup rules are in [MQTT topics](docs/public/mqtt-topics.md).

Retained replay is rejected before hardware access. MQTT can deliver a *live* retained
publication to an existing subscriber with its retained flag cleared; the public
helper cannot distinguish it from a fresh command. Always configure senders with retain
disabled and remove old retained command payloads before enabling the channel.

Read the [dependency review](docs/public/dependency-review.md) before considering any
deployment: the fixed upstream test baseline has unresolved advisories. Functional
compatibility is not a security endorsement. See [release readiness](docs/public/release-readiness.md)
for the recorded release approvals, remaining evidence and future release requirements.

[Plugin quality and registry checks](https://github.com/Eitschman/OctoPrint-MQTTForUSBRelayControl/actions/workflows/quality.yml)
run software tests and the official registry validator/site build. The separate
[Plugin security checks](https://github.com/Eitschman/OctoPrint-MQTTForUSBRelayControl/actions/workflows/dependency-audit.yml)
checks runtime code, authorization and additional known dependency findings against
the same official host. Inherited host findings remain visible. See the
[security review](docs/public/security-review.md) for scope and limitations and
[registry preparation](docs/public/registry.md) for official listing checks.
