---
name: leaguenight
description: Fixtures, standings and dates with LeagueNight's tools (round robin schedule, standings table, match day plan, season plan). Use when someone asks for help with any of these.
---

# LeagueNight

The plugin connects the `leaguenight` MCP server. Pick the tool that matches the question:

- **Round robin schedule** (`round_robin_schedule`): Compute a round-robin fixture list (circle method) for 2-100 teams: every pair meets once, or twice home-and-away with second_leg; odd counts get one bye per round.
- **Standings table** (`standings_table`): Compute a league standings table from match results: played, W/D/L, goals for/against, goal difference and points, sorted by points, then goal difference, then goals for, then name.
- **Match day plan** (`match_day_plan`): Compute a one-day timetable: lay an ordered list of games onto parallel courts and fixed-length time slots from a start time, giving each game a court and HH:MM start, plus the end time.
- **Season plan** (`season_plan`): Estimate a season's size and calendar: total round-robin fixtures, games per match day (limited by courts, one slot per day), match days needed, every match-day date from start_date at a fixed interval, and the finish date.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
