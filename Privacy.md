# Privacy

NX Control is designed so that **your data never leaves your home**.

- No servers, no cloud, no accounts, no subscriptions.
- **No telemetry**, no analytics, no crash reporting to the developer.
- Play data is stored on the SD card (`config/nxcontrol/`) and only there.
- The local API answers only on your network, requires pairing, and can be turned off.
- Home Assistant keeps a copy of the data it shows (sensors, reports, icons and avatars) in your own
  Home Assistant.
- Game icons and avatars come from the console itself, not from the Internet.

Deleting `config/nxcontrol/` removes every bit of NX Control data from the console.
