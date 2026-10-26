# Configuration file

Settings live in `/config/nxcontrol/config.json`. The app writes it; you normally never edit it by hand.
The service reloads it automatically within two seconds of a change. It is created with defaults the
first time the service runs and is **never** included in releases.

## Example

```json
{
  "version": 1,
  "pin_hash": "…",
  "pin_length": 4,
  "language": "auto",
  "network": { "enabled": true, "port": 8460 },
  "defaults": { "warnings_minutes": [15, 5, 1], "grace_seconds": 60, "close_after_minutes": 0 },
  "profiles": [
    {
      "user_id": "0123456789ABCDEF0123456789ABCDEF",
      "name": "Lucas",
      "mode": "supervised",
      "rules": {
        "daily_minutes": { "mon": 60, "tue": 60, "wed": 60, "thu": 60, "fri": 90, "sat": 120, "sun": 120 },
        "allowed_windows": [
          { "days": ["mon", "tue", "wed", "thu", "fri"], "from": "17:00", "to": "20:30" },
          { "days": ["sat", "sun"], "from": "09:00", "to": "21:00" }
        ],
        "game_limits": [ { "program_id": "0100000000010000", "daily_minutes": 30 } ],
        "grace_seconds": 60,
        "close_after_minutes": 0,
        "allow_requests": true,
        "requests_when_blocked": true
      }
    }
  ]
}
```

## Top level

| Key | Type | Meaning |
|---|---|---|
| `pin_hash` | string | Hash of the PIN. Empty = no PIN (the app asks to create one) |
| `pin_length` | number | Number of digits (for the dots on the PIN screen) |
| `language` | string | `auto`: texts follow the console language (reserved for future use) |
| `network.enabled` | bool | Local network access (API, Home Assistant) |
| `network.port` | number | Default 8460 |
| `defaults` | object | Default `warnings_minutes`, `grace_seconds`, `close_after_minutes` |

## Profile

| Key | Meaning |
|---|---|
| `user_id` | Console user id (32 hex characters) |
| `name` | Name (from the console) |
| `mode` | `supervised`, `self`, `analytics`, `none` |

## Rules

| Key | Type | Default | Meaning |
|---|---|---|---|
| `daily_minutes` | number or object `mon`…`sun` | unlimited | Daily budget. `0` = no play, `-1` = unlimited |
| `allowed_windows` | array | any time | `days` + `from` / `to` (`HH:MM`, `to` exclusive) |
| `game_limits` | array | – | `program_id` (16 hex) + `daily_minutes` |
| `warnings_minutes` | array | `[15, 5, 1]` | Warning thresholds sent as events |
| `grace_seconds` | number | 60 | Time to save before going to HOME |
| `close_after_minutes` | number | 0 | Close the suspended game after N minutes (0 = never) |
| `allow_requests` | bool | true | May ask for more time |
| `requests_when_blocked` | bool | true | …also when blocked for today |
