# Local API

The service offers a small REST API on your **local network**, used by Home Assistant and available
for your own tools.

- Base URL: `http://<console-ip>:8460/api/v1`
- Discovery: mDNS `_nxcontrol._tcp.local.`
- JSON, durations in seconds.
- Can be turned off in *Settings → Network and Home Assistant*.

## Pairing

1. In the app: *Set up Home Assistant → Create pairing code* (6 digits, 5 minutes).
2. `POST /pair` with `{"code": "482913", "client_name": "My tool"}` → `{"token": "…"}`.
3. Send `Authorization: Bearer <token>` on every other request.

## Endpoints at a glance

| Method | Path | |
|---|---|---|
| GET | `/info` | Public: name, console id, version |
| POST | `/pair` | Public: exchange a code for a token |
| GET | `/status` | Live state: session, profiles, lock, pause |
| GET | `/profiles`, `/profiles/{id}` | Profiles and rules |
| POST | `/profiles/{id}/grant` | `{"seconds": 900}` extra time today |
| POST | `/profiles/{id}/block`, `/unblock` | Block today (or `{"minutes": 60}`) |
| GET | `/usage?profile=&from=&to=&group=day\|game` | Play history |
| GET | `/requests?status=pending` | Time requests |
| POST | `/requests/{id}/approve`, `/deny` | Answer a request |
| POST | `/console/lock`, `/unlock` | Lock everyone |
| POST | `/console/pause` | `{"until": "midnight"}` or `{"seconds": 3600}`; `{"seconds": 0}` ends it |
| GET | `/events` | Server-Sent Events stream |
| GET | `/icons/{program id}.jpg`, `/avatars/{user id}.jpg` | Images |

## Quick test

```sh
curl http://192.168.1.40:8460/api/v1/info
curl -H "Authorization: Bearer $TOKEN" http://192.168.1.40:8460/api/v1/status
```

The console goes off the network in sleep mode; clients should retry.
