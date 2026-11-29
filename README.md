# Better Kumo for Home Assistant

A Home Assistant custom integration (HACS) that shows your [Kumospace](https://www.kumospace.com) presence in Home
Assistant and controls it, through the [Better Kumo](https://github.com/IgorKravtsov/better-kumo-app) relay on the
computer where Kumospace runs. The relay contract is in [docs/relay-api.md](docs/relay-api.md).

## What you get

One device, **Kumospace**, per relay:

| Entity | What it does |
|---|---|
| `sensor` Status | `available`, `away` or `focusing` |
| `select` Status | changes your status (keeps your status message; an older relay clears it) |
| `sensor` Room | name of the room you are in, empty outside rooms |
| `switch` Microphone, Camera | turn your mic and camera on or off, during a call only |
| `binary_sensor` In a call | on while you are in an audio/video conversation |
| `binary_sensor` Someone in earshot | on while you hear someone |
| `sensor` People in earshot | how many people you hear; attribute `names` lists them |
| `binary_sensor` At computer | on while someone used the keyboard, mouse or trackpad of the relay's computer recently ([details](#at-computer)) |
| `sensor` Idle time | diagnostic, disabled by default: seconds since that input |
| `binary_sensor` Using phone | on while the Better Kumo phone app was on screen recently, or a call is handed off to the phone ([details](#using-phone)) |
| `sensor` Phone idle time | diagnostic, disabled by default: seconds since the phone app was last on screen |
| `event` Messages | a chat message from someone else, in any channel (direct, group, public, threads) |
| `event` Office events | nudges, knocks, people entering or leaving rooms, joining a floor, going online or offline, changing status, nearby chat |

## Events

Every event the relay pushes (chat messages and office events) is fired on the event bus as `better_kumo_event`,
with the relay's event fields plus `config_entry_id`, and is shown by one of two event entities. Events arrive only
through the webhook, each `(boot, seq)` once; polling recovers state, not missed events, and never triggers the
event entities.

- **Messages** (`event.kumospace_messages`), event type `message`. Attributes: `sender`, `sender_id`, `chat` (the
  channel title), `text`, `channel` (the channel url), `channel_type` (as the relay sends it: `direct`,
  `group`, `channel` for a public channel, or `other`), `mentions_me`, `thread` and `at`. Filter on the attributes in a condition, for example
  `mentions_me` is `true` or `channel_type` is `direct`. Your own messages are not sent by the relay.
- **Office events** (`event.kumospace_office_events`), one event type per kind: `nudge`, `knock`,
  `entered_room`, `left_room`, `joined_floor`, `online`, `offline`, `status`, `nearby_chat`, `broadcast`
  (someone started a broadcast; `person` is the host, needs a relay that logs broadcasts). A kind this version
  does not know (from a newer relay) shows as `other`. Attributes: `kind`, `person`, `person_id`, `room`, `floor`,
  `status`, `chat`, `text` and `at`, each only when the event has it.

Attributes are capped so the recorder keeps them (it drops state attributes over 16 KiB): `text` to 1024
characters and every other string to 255, cut ones ending in `…`. `better_kumo_event` keeps the full text.

The event entities are unavailable when the other entities are. An event that arrives meanwhile is kept and shown
when they come back, so an automation that triggers on the entity's state should ignore changes from and to
`unavailable` (and to `unknown`). The last event is restored after a restart.

Example: notify on a direct message or a mention.

```yaml
triggers:
  - trigger: state
    entity_id: event.kumospace_messages
    not_from: [unavailable]
    not_to: [unavailable, unknown]
conditions:
  - condition: template
    value_template: >-
      {{ trigger.to_state.attributes.mentions_me
         or trigger.to_state.attributes.channel_type == 'direct' }}
actions:
  - action: notify.notify
    data:
      title: "{{ trigger.to_state.attributes.sender }}"
      message: "{{ trigger.to_state.attributes.text }}"
```

## At computer

**At computer** (`binary_sensor.kumospace_at_computer`, device class `occupancy`: on is "Detected") is on while the
relay's computer had keyboard, mouse or trackpad input less than **Away after idle** seconds ago (option, default
300). It comes from `idle_seconds` in the relay's `GET /v1/status`, polled on its own at the poll interval (webhooks
never carry it), so it follows the poll interval: with the default 30 s it turns on or off up to
30 s late. It uses occupancy rather than presence because presence reads Home / Away, which would be mistaken for
being at home.

- It does not need Kumospace: it stays available while Kumospace desktop is closed or not in a space, as long as the
  relay answers.
- **Unavailable** while the relay does not answer: the computer is asleep, off or has its lid closed, or is
  unreachable. Treat `unavailable` (and `unknown`) as **not at the computer** in automations: test for "not on"
  rather than for "off", for example

  ```yaml
  conditions:
    - condition: not
      conditions:
        - condition: state
          entity_id: binary_sensor.kumospace_at_computer
          state: "on"
  ```
- **Unknown** when the relay cannot tell: a relay older than
  [better-kumo-app#66](https://github.com/IgorKravtsov/better-kumo-app/pull/66), a relay on Linux, or a relay on
  Windows running as a service or as a task that runs whether or not you are logged on.
- macOS needs no permission prompt for it (no Accessibility or Input Monitoring). It counts physical input only, so
  an app that just keeps the screen awake does not count as you.

The **Idle time** sensor shows the raw value. It is disabled by default because it changes on every poll and would
fill the history; enable it under the device's diagnostic entities to tune **Away after idle**.

## Using phone

**Using phone** (`binary_sensor.kumospace_using_phone`, device class `occupancy` like **At computer**: on is
"Detected") is on while the Better Kumo phone app was in the foreground less than **Phone counts as in use for**
seconds ago (option, default 90), and while a Kumospace call is handed off to the phone. It comes from
`phone_idle_seconds` in the same `GET /v1/status` read as **At computer**, so it follows the poll interval too. The
phone app reports when it opens and then every 30 s while it is on screen, on any screen, and stops when it leaves
the foreground; the value can therefore be up to about 30 s behind the moment you put the phone away. The default
of 90 s covers that and a late poll. The phone reports through the relay, so it counts only while the phone can
reach the relay.

- **Off** when no phone has reported since the relay started (the relay sends `null`), including with a phone app
  too old to report: no report means you are not using the phone.
- **Unknown** with a relay that does not send `phone_idle_seconds` at all (older than
  [better-kumo-app#70](https://github.com/IgorKravtsov/better-kumo-app/pull/70)).
- **Unavailable** while the relay does not answer, the same as **At computer**. Treat `unavailable` (and `unknown`)
  as **not using the phone**.

The **Phone idle time** sensor shows the raw value (unknown until a phone reports). It is disabled by default for
the same reason as **Idle time**.

### Announce only when you are away from both

To act only when you are neither at the computer nor on the phone, require that neither sensor is `on`, so
`unavailable` and `unknown` count as away. For example, announce Kumospace office events on a speaker:

```yaml
triggers:
  - trigger: state
    entity_id: event.kumospace_office_events
    not_from: [unavailable]
    not_to: [unavailable, unknown]
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: binary_sensor.kumospace_at_computer
        state: "on"
      - condition: state
        entity_id: binary_sensor.kumospace_using_phone
        state: "on"
actions:
  - action: tts.speak
    target:
      entity_id: tts.home_assistant_cloud
    data:
      media_player_entity_id: media_player.living_room
      message: "{{ trigger.to_state.attributes.person }}: {{ trigger.to_state.attributes.event_type }}"
```

A `not` condition passes only when none of its conditions pass, so this runs only when neither sensor is `on`.

## Availability

When the relay is unreachable every entity is unavailable. When Kumospace desktop is not connected to it, every
entity except **At computer**, **Using phone** and the two idle time sensors is unavailable.
`In a call` and the earshot entities stay `unknown` with a relay older than these fields. Webhooks, earshot, the
call fields and keeping the status message need a relay with
[better-kumo-app#61](https://github.com/IgorKravtsov/better-kumo-app/pull/61).

A failed switch or select shows a fixed message built from the action and the HTTP status, for example
`Turning the microphone on failed: Kumospace desktop is not in a call (HTTP 503)`. Error answers' bodies never reach
messages, logs or diagnostics; see [error messages](docs/relay-api.md#error-messages).

## Install

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/IgorKravtsov/ha-better-kumo`, category
   **Integration**.
2. Install **Better Kumo** and restart Home Assistant.

## Pair

1. On the computer with the relay, open its **Pair a phone…** page and copy the pairing link
   (`kumowatch://relay?url=…&secret=…`).
2. Settings → Devices & services → **Add integration** → **Better Kumo**, and paste the link. Or leave the link
   empty and type the relay URL (for example `http://kumo-mac.local:8787`) and its secret.

Prefer the relay's Tailscale address, so Home Assistant keeps reaching the relay when the computer is away from
home. Pairing again with a new address or secret updates the existing entry.

## Options

- **Poll interval**: seconds between reads of the relay state, 1–3600, default 30.
- **Away after idle**: seconds without input on the relay's computer after which **At computer** turns off,
  30–3600, default 300.
- **Phone counts as in use for**: seconds after the phone app was last on screen after which **Using phone** turns
  off, 30–3600, default 90. The app reports every 30 s, so a value close to 30 can flicker off between reports.
- **Home Assistant URL for webhooks**: optional, for example `https://ha.example.com`. The relay tries it first.

## Push and polling

Home Assistant polls `GET /v1/desktop` and, separately, `GET /v1/status` (for the idle times) at the poll interval,
always; neither waits for the other. On top of that it registers a webhook in the
relay, so changes show up within a fraction of a second:

- A state delivery (`desktop` or `disconnected`) only tells Home Assistant that the state changed. It ignores the
  snapshot in the body and reads `GET /v1/desktop` right away; bursts of
  deliveries share one read. The read decides availability: if it fails, entities become unavailable. So a push
  helps only while Home Assistant can reach the relay; when it cannot, polling fails too and entities are
  unavailable. After every command the integration also reads the state again.

- On startup and every 10 minutes the integration sends the relay an ordered list of URLs for its webhook: the
  override from the options (if set), the internal URL of Home Assistant (or its detected LAN address when no
  internal URL is set), then its external URL (if any). The relay uses the first that answers and falls back
  through the rest, so a laptop away from home can still push through the external URL. The relay does not
  follow redirects, so each URL must reach Home Assistant directly (for example `https://`, not an `http://`
  address that redirects to it).
- Every delivery is signed with a per-entry secret (HMAC-SHA256). Deliveries with a bad signature are dropped. Because of the signature the webhook accepts requests from outside
  the local network, which the external URL and Tailscale addresses (not "local" to Home Assistant) need.
- If registration fails (for example an older relay without webhooks), the integration keeps working on polling
  and logs one warning. The webhook URLs are in the integration's diagnostics.
- Removing the integration removes its webhook from the relay.

## Blueprint: light while talking

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FIgorKravtsov%2Fha-better-kumo%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fbetter_kumo%2Ftalking_light.yaml)

Or import `https://github.com/IgorKravtsov/ha-better-kumo/blob/main/blueprints/automation/better_kumo/talking_light.yaml`
under Settings → Automations & scenes → Blueprints → **Import blueprint**.

Inputs: a light, the color to use while talking, the restore delay (default 30 s), and the **In a call** and
**Someone in earshot** sensors. When either sensor turns on, the automation saves the light's current state in a
temporary scene and sets the color. When both have been off for the delay, it restores the light from that scene.

## Development

```sh
uv venv -p 3.14 .venv
uv pip install -p .venv -r requirements_test.txt
.venv/bin/pytest
.venv/bin/ruff check . && .venv/bin/ruff format --check .
```
