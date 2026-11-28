# Apex F1 Timing & Data Lab for your AI

Connect Claude, ChatGPT or any AI app that speaks [MCP](https://modelcontextprotocol.io) to the [Apex Insiders](https://apexinsiders.com) F1 live timing and the [Apex Data Lab](https://apexinsiders.com/data/), and ask it about the session that is on right now, any session of the 2026 season, or the season as a whole.

```
https://timing.apexinsiders.com/mcp
```

Free, no sign-in, read-only.

## What you can ask

- "Did Antonelli have more time in him after Q2? Where was he losing it?"
- "Compare Norris and Verstappen sector by sector in this session."
- "Who did race simulations in FP2, and what pace were they on?"
- "How many new tyre sets does each driver have left for the race?"
- "How did the gap between Leclerc and Hamilton change around the pit stops?"
- "Was there a penalty for the lap 17 incident? What did race control say?"
- "Who is on the oldest tyres right now, and how are their lap times holding up?"
- "How did qualifying at Monza go this year?"
- "Who has the best race pace after Friday practice, and how fast are the tyres going off?"
- "Where on the lap is Russell quicker than Antonelli, corner by corner?"
- "Who is winning the qualifying battle at Ferrari this season, and by how much?"
- "Which team has had the fastest car on Sundays, and has that changed since the summer?"
- "Who makes up the most places on the first lap?"

Your AI picks the right data itself. You don't need to know what any of the tools below are called.

## How to connect

### Claude (web, desktop and phone apps)

1. Open **Settings**, then **Connectors**.
2. Choose **Add custom connector**.
3. Name it `Apex F1 Timing & Data Lab` and paste `https://timing.apexinsiders.com/mcp` as the address.
4. Start a chat and ask an F1 question. Claude asks before using it the first time.

Custom connectors may need a paid Claude plan.

### Claude Code

```bash
claude mcp add --transport http apex-f1 https://timing.apexinsiders.com/mcp
```

### ChatGPT

In **Settings**, look under **Apps & Connectors** for the option to add a custom connector or MCP server (on some plans you first switch on developer mode under the advanced settings). Paste `https://timing.apexinsiders.com/mcp` and choose no authentication.

### Cursor, VS Code and other apps

Anything that accepts a remote MCP server over HTTP works. In Cursor's `mcp.json`:

```json
{
  "mcpServers": {
    "apex-f1": {
      "url": "https://timing.apexinsiders.com/mcp"
    }
  }
}
```

In VS Code's `mcp.json`:

```json
{
  "servers": {
    "apex-f1": {
      "type": "http",
      "url": "https://timing.apexinsiders.com/mcp"
    }
  }
}
```

There is nothing to install and no key to enter.

## What it can look up

| Tool | What it gives |
| --- | --- |
| `list_sessions` | Every session of the season, with what is live, available or coming up |
| `get_session` | Overview of a session: status, clock, flags and safety cars, weather, fastest lap |
| `get_classification` | The timing tower while a session runs, the result once it is over |
| `get_driver_laps` | Every lap one driver has done: time, three sectors, tyre and its age, deleted times, their ideal lap |
| `compare_drivers` | Two to six drivers side by side: best laps sector by sector, and the pace each still has in hand |
| `get_stints` | Runs and tyre stints, with long-run pace; practice runs labelled as qualifying or race simulations |
| `get_gaps` | Race gaps every few seconds: undercuts, who is catching whom |
| `get_tyre_sets` | Each driver's tyre sets across the weekend: laps on every used set, and what is left |
| `get_lap_chart` | A race lap by lap: every driver's position, grid slot and pit stops |
| `get_race_control` | Race control messages: flags, penalties, deleted laps, investigations |
| `get_team_radio` | Team radio, transcribed, with a link to each clip |

Every tool answers for the session that is on now (or the most recent one) unless your AI asks for another.

### From the Apex Data Lab

Deeper analysis, published about 40 minutes after each session ends:

| Tool | What it gives |
| --- | --- |
| `get_pace_analysis` | Clean-lap race pace per driver, pace on each tyre compound, tyre degradation per stint, time spent in traffic |
| `get_speed_profile` | Speed trap and straight-line speeds, time at full throttle and on the brakes, g-forces, and corner-by-corner speeds for two to four drivers |
| `get_race_analysis` | Pit stops ranked, places gained and lost, first-lap gains, and where each driver ran during the race |
| `get_weekend_overview` | Every driver's position, best lap and ideal lap in each session of a weekend |
| `get_teammate_comparison` | Team-mate head-to-heads over the season in qualifying, race pace or practice |
| `get_season_driver_stats` | Each driver's season: wins, podiums, points, average grid and finish, first-lap and race gains |
| `get_team_pace_trend` | Each team's gap to the fastest car at every event, in race and qualifying trim |

## Good to know

- **Live means live.** During a session the numbers are real time, which can be ahead of a delayed TV stream. Your AI may spoil something you haven't seen yet.
- **The live side is timing data only.** Lap and sector times, tyres, pit stops, gaps, race control and radio. Speeds, g-forces and corner analysis come from the Data Lab after a session, never live.
- **The Data Lab is not live.** Its analysis of a session appears about 40 minutes after the flag, and its season tables run up to the latest event it has analysed. Ask for it during a session and your AI is told to use the live tools instead.
- **Older sessions carry a little less.** Sessions from late October 2026 onwards come from our own recordings of the live timing. Earlier 2026 sessions come from the [OpenF1](https://openf1.org) archive, which has no pit lane times. A session nobody has asked for yet takes a minute or two to load the first time.
- **Some things are worked out, not given.** Tyre sets "left" assume the usual allocation for the weekend, and nothing in the data says which sets a team handed back after practice. The labels on practice runs are our own rules of thumb from the lap times. The answers say so where it matters.
- **Radio transcripts are automatic**, so the odd word will be wrong.
- **Fair use.** Requests are limited per address so one busy script can't spoil it for everyone. Normal use never gets near the limit.
- **Privacy.** There are no accounts. We count how much the connector is used each day; we don't keep addresses or what was asked.

## Questions and problems

Open an issue on this page, or ask in the [Apex Insiders](https://apexinsiders.com) community.

---

Unofficial. Apex Insiders is not associated in any way with the Formula 1 companies. F1, FORMULA ONE, FORMULA 1, FIA FORMULA ONE WORLD CHAMPIONSHIP, GRAND PRIX and related marks are trade marks of Formula One Licensing B.V.
