# Languages

NX Control speaks your language without any setting: the console follows the **system language**
(System Settings → System → Language) and Home Assistant follows the **language of your user profile**.

| Language | Console (app, time bar, quick panel) | Home Assistant (integration and card) |
|---|:---:|:---:|
| English | ✅ | ✅ |
| Español | ✅ | ✅ |
| Français | ✅ | ✅ |
| Deutsch | ✅ | ✅ |
| Italiano | ✅ | ✅ |
| Português (Portugal) | ✅ | ✅ |
| Português (Brasil) | 🔜 | 🔜 |
| Nederlands | 🔜 | 🔜 |
| 日本語 | 🔜 | 🔜 |

✅ Included · 🔜 Coming soon

The console follows the **system language** and Home Assistant follows **your profile language**. Any
other language falls back to English; Brazilian Portuguese uses Portuguese (Portugal) for now.

## What is translated

| Part | Translated |
|---|---|
| NX Control app (all screens, PIN screen, diagnostics) | ✅ |
| On-screen time bar (warnings, requests, "Time's up for now!") | ✅ |
| Quick panel | ✅ |
| Home Assistant: setup, entities, actions | ✅ |
| Home Assistant: dashboard card and its visual editor | ✅ |
| Notifications blueprint | English (you can edit the texts in the automation) |

Game names come from the games themselves, in the console language.

## Improve a translation or add a language

French, German, Italian and Portuguese are new: if something sounds odd, please tell us.

1. Open an [issue](https://github.com/danialonso/nx-control/issues) titled *Translation: <language>*.
2. You will get the English texts as a simple file (one line per text).
3. Send it back translated; it will be included in the next version, with credit.

Rules of thumb: keep it short (the time bar has limited room), use the words the console itself uses
(HOME menu, control stick, user…) and keep symbols such as `%d`, `{profile}` or `{minutes}` as they are.
