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

## Next: 0.3.0

- **Updates from the console, always your choice**: NX Control never installs anything by itself.
  When a new version is known, the app shows a discreet notice with what is new (from the changelog)
  and **Install**, **Later** or **Skip this version**. Nothing appears during games or on the time bar.
  The official zip is checked with a digital signature, settings and statistics are kept, and the
  previous version is saved. How NX Control learns about new versions is up to you: the *Check for
  updates* button, an optional weekly check (**off** unless you turn it on; asked once at setup), or
  Home Assistant if it is linked. Nothing about you is sent.
- **Updates through Home Assistant**: the console shows up in *Settings → Updates*. Home Assistant can
  tell the console that a new version exists and, only when you choose to install, download it and
  pass it over the local network, so the console never needs the Internet.
- **Console and Home Assistant at different versions keep working**: each side says what it supports
  and the other adapts. If an update is needed for a feature, Home Assistant says so in *Repairs*
  instead of failing.

- **PIN entry your way**: choose in the app whether the PIN is typed with the **number pad** or the
  **joystick** by default, and whether the screen shows each key you press. With the console on the
  TV, the screen can show nothing while you type, so nobody watching learns the PIN. Each of these is
  a setting.

## Coming

- Local **web panel** to edit rules from any browser (and `PUT /profiles/{id}` in the API)
- **Weekly budgets**, special days and per-category limits
- **Session length** limits with mandatory breaks
- **Commitment mode**: relaxing a rule takes effect after 24 h, tightening is immediate
- Import the console's own play history
- Detection of clock changes and of play while NX Control was disabled
- "Turn off limits until 0:00" from Home Assistant
- More languages: Brazilian Portuguese, Dutch, Japanese (see [[Languages]])
