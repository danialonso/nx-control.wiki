# Roadmap

What exists today and what is coming next.

## Available

- Profiles linked to console users, four modes
- Daily time per weekday, allowed hours, per-game limits
- Warnings, grace period, send to HOME (no lost progress), optional close
- On-screen time bar with chime, tap to ask for time, ZL+ZR shortcut
- Time requests, approval in the app or Home Assistant
- Block today, console lock, no limits until 0:00
- PIN screen in the console style (control stick and keypad)
- Reports with game icons and avatars
- Quick panel (Tesla)
- Local API with pairing, SSE events and mDNS
- Home Assistant integration (HACS): sensors, switches, buttons, actions, events, configurable card,
  offline cache, blueprints
- English, Spanish, French, German, Italian and Portuguese

## Coming

- Local **web panel** to edit rules from any browser (and `PUT /profiles/{id}` in the API)
- **Weekly budgets**, special days and per-category limits
- **Session length** limits with mandatory breaks
- **Commitment mode**: relaxing a rule takes effect after 24 h, tightening is immediate
- Import the console's own play history
- Detection of clock changes and of play while NX Control was disabled
- "Turn off limits until 0:00" from Home Assistant
- More languages: Brazilian Portuguese, Dutch, Japanese (see [[Languages]])
