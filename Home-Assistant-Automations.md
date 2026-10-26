# Automations and notifications

## Blueprints

Two ready-made blueprints are included in the repository.

### Time request notification (Approve / Deny on your phone)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/danialonso/nx-control/blob/main/blueprints/automation/nx_control/time_request_notification.yaml)

1. Import it (button above, or *Settings → Automations & scenes → Blueprints → Import* with
   `https://github.com/danialonso/nx-control/blob/main/blueprints/automation/nx_control/time_request_notification.yaml`).
2. Create an automation from it and choose your phone (Home Assistant Companion app).
3. When a player asks for time you get "🎮 Lucas asks for 30 min" with **Approve** and **Deny**.

If nobody answers within 15 minutes the request stays pending and can be answered from the card or the app.

### Someone started playing

`https://github.com/danialonso/nx-control/blob/main/blueprints/automation/nx_control/play_started_notification.yaml` – a notification when a
player starts a game.

## Example automations

Dim the living room lights when time is up:

```yaml
triggers:
  - trigger: state
    entity_id: sensor.lucas_state
    to: exhausted
actions:
  - action: light.turn_on
    target: { entity_id: light.living_room }
    data: { brightness_pct: 30 }
```

No games on school nights after 21:00 (block for the rest of the day):

```yaml
triggers:
  - trigger: time
    at: "21:00:00"
conditions:
  - condition: time
    weekday: [sun, mon, tue, wed, thu]
actions:
  - action: nx_control.block_profile
    data:
      profile_id: "<profile id>"
```

Give 30 extra minutes when homework is ticked off (an `input_boolean`):

```yaml
triggers:
  - trigger: state
    entity_id: input_boolean.lucas_homework_done
    to: "on"
actions:
  - action: nx_control.grant_time
    data:
      profile_id: "<profile id>"
      minutes: 30
```

Announce on a speaker when someone starts playing:

```yaml
triggers:
  - trigger: event
    event_type: nx_control_session_started
actions:
  - action: tts.speak
    target: { entity_id: tts.home_assistant_cloud }
    data:
      media_player_entity_id: media_player.kitchen
      message: "{{ trigger.event.data.profile_name }} is playing {{ trigger.event.data.game }}"
```

### Finding the profile id

Open the *(player) state* sensor → *Attributes* → `nx_control_profile_id`.
