# Apex Live Timing for your AI

Connect Claude, ChatGPT or any AI app that speaks [MCP](https://modelcontextprotocol.io) to the [Apex Insiders](https://apexinsiders.com) F1 live timing, and ask it about the session that is on right now or any session of the 2026 season.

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

Your AI picks the right data itself. You don't need to know what any of the tools below are called.

## How to connect

### Claude (web, desktop and phone apps)

1. Open **Settings**, then **Connectors**.
2. Choose **Add custom connector**.
3. Name it `Apex Live Timing` and paste `https://timing.apexinsiders.com/mcp` as the address.
4. Start a chat and ask an F1 question. Claude asks before using it the first time.

Custom connectors may need a paid Claude plan.

### Claude Code

```bash
claude mcp add --transport http apex-timing https://timing.apexinsiders.com/mcp
```

### ChatGPT

In **Settings**, look under **Apps & Connectors** for the option to add a custom connector or MCP server (on some plans you first switch on developer mode under the advanced settings). Paste `https://timing.apexinsiders.com/mcp` and choose no authentication.

### Cursor, VS Code and other apps

Anything that accepts a remote MCP server over HTTP works. In Cursor's `mcp.json`:

```json
{
  "mcpServers": {
    "apex-timing": {
      "url": "https://timing.apexinsiders.com/mcp"
    }
  }
}
```

In VS Code's `mcp.json`:

```json
{
  "servers": {
    "apex-timing": {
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

## Good to know

- **Live means live.** During a session the numbers are real time, which can be ahead of a delayed TV stream. Your AI may spoil something you haven't seen yet.
- **Timing data only.** Lap and sector times, tyres, pit stops, gaps, race control and radio. There is no car telemetry and no positions on track.
- **Older sessions carry a little less.** Sessions from late October 2026 onwards come from our own recordings of the live timing. Earlier 2026 sessions come from the [OpenF1](https://openf1.org) archive, which has no pit lane times. A session nobody has asked for yet takes a minute or two to load the first time.
- **Some things are worked out, not given.** Tyre sets "left" assume the usual allocation for the weekend, and nothing in the data says which sets a team handed back after practice. The labels on practice runs are our own rules of thumb from the lap times. The answers say so where it matters.
- **Radio transcripts are automatic**, so the odd word will be wrong.
- **Fair use.** Requests are limited per address so one busy script can't spoil it for everyone. Normal use never gets near the limit.
- **Privacy.** There are no accounts. We count how much the connector is used each day; we don't keep addresses or what was asked.

## Questions and problems

Open an issue on this page, or ask in the [Apex Insiders](https://apexinsiders.com) community.

---

Unofficial. Apex Insiders is not associated in any way with the Formula 1 companies. F1, FORMULA ONE, FORMULA 1, FIA FORMULA ONE WORLD CHAMPIONSHIP, GRAND PRIX and related marks are trade marks of Formula One Licensing B.V.
