# Architecture

For the user NX Control is one product. Inside, it has five parts that share one folder on the SD card.

```
                 ┌─────────────────────────── Nintendo Switch ───────────────────────────┐
                 │                                                                        │
  Home Assistant │   NX Control service (sysmodule, starts with the console)              │
  (optional) ◄───┼──►  • rules engine & tracking   • send to HOME   • on-screen time bar  │
   REST + SSE    │     • local API :8460 + mDNS   • usage history  • chime / touch input │
                 │              ▲  config.json / state.json / inbox/*.json                │
                 │              │                                                         │
                 │   NX Control app (Borealis)          Quick panel (Tesla overlay)       │
                 └────────────────────────────────────────────────────────────────────────┘
```

| Part | Role |
|---|---|
| Service | Detects the game and user on screen, counts time, applies rules, sends the game to HOME, draws the time bar, serves the API |
| App | Setup, profiles and rules, reports, requests, PIN, Home Assistant pairing, diagnostics |
| Quick panel | Status and time requests over games |
| Home Assistant | Integration (HACS), dashboard card, blueprints |

### How the parts talk

- **App / quick panel → service:** JSON commands dropped in `config/nxcontrol/inbox/`.
- **Service → app / quick panel:** `state.json`, rewritten on changes.
- **Settings:** `config.json`, written by the app, hot-reloaded by the service.
- **Network:** REST API + Server-Sent Events + mDNS, only on the LAN.

### Sending to HOME instead of closing

When time is up the service asks the system to bring up the HOME menu, so the game stays suspended
exactly as if the player had pressed HOME. If the game is opened again, it is sent back.

