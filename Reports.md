# Reports

NX Control records play time per player and per game from the first day.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-reports.jpg" alt="Reports on the console"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/ha-card-week.png" alt="Last 7 days in Home Assistant" width="300"> |
| On the console | In the Home Assistant card |

## In the app

**Reports** tab:

- Period: **Today**, **Yesterday**, **Last 7 days**, **Last 30 days**.
- For each player: avatar, name and total.
- Horizontal bars per game with the **game icon**, top 10 games.

**Today** tab: time played and time remaining for each profile, and what is being played right now.

## In Home Assistant

The card shows today's games (with icons) and the last 7 days: a bar per day and the games of the
week. The data and images are kept in Home Assistant, so reports still show when the console is
**off**. See [[Dashboard card|Home-Assistant-Card]].

Sensors such as *(player) played today* are recorded by Home Assistant like any other sensor, so you
can build your own history graphs and long-term statistics.

## The raw data

- `/config/nxcontrol/usage/history.csv` – one line per day, player and game: `date,user,program_id,seconds`.
- `/config/nxcontrol/usage/today.json` – today so far.

Open the CSV in Excel or LibreOffice for your own analysis. The [[Local API|Local-API]] serves the same
data at `GET /usage`.
