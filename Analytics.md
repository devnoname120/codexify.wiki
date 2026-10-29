# Analytics and statistics

Open **Statistics** beside the global settings cog, or **Settings → Analytics**. Opening the dashboard requests current data automatically; Refresh remains available for a manual recheck.

## Periods and metrics

Choose **1 day, 7 days, 30 days, 90 days, or Lifetime**. Seven days remains the default. One day means Today in the server's local timezone, not a rolling 24-hour window.

The dashboard includes turns, work tool calls, active time, completed goals, model/effort mix, daily activity, conversation leaderboards, streaks, records, and achievements.

- **Turns:** confirmed ChatGPT sends; pairing and duplicate confirmations are excluded.
- **Tool calls:** authenticated work calls, excluding idle chat waits and UI polling.
- **Active time:** an estimate based on confirmed sends and native tool activity, excluding waits and long unexplained idle gaps. It is not an internal model-reasoning timer, billed-token count, or OpenAI quota meter.
- **Completed goals:** persisted goal completion events, not merely an offline agent or a completed-looking ordinary reply.

Active time is aggregated across conversations, so overlapping tasks can add up to more than the wall-clock duration of the selected period.

Collection starts with new observed activity; historical chat text is not backfilled into invented usage. Older unattributed work can appear as Unattributed rather than receiving a guessed model. Statistics do not depend on enabling turn renewal or the progress journal.

Confirmed fallback sends are attributed to the actual model and effort, including effort-only downgrades and turn renewals. The conversation picker follows the same confirmed selection while preserving a newer manual change; unsent attempts are not counted as confirmed turns.

## Share a card

Choose **Share**, preview the selected range, then download **Static PNG** or **Animated SVG**, or copy the PNG when clipboard permission is available.

Cards include turns, tool calls, completed goals, **Thinking hours**, and the top model. Below 100 hours, time uses hours and minutes (`45h 1m`, `27h 23m`); at 100 hours or more it uses whole hours (`134h`), without decimals. The weekly recap also has its own time tile. Pro is formatted inline (for example `GPT-5.6 Sol Pro`); other effort labels use parentheses. The “Thinking hours” label is a presentation label for the same estimated active time, not a new measurement of hidden reasoning.

Generation happens in the browser. Cards omit conversation titles, project paths, and conversation URLs and create no hosted public link. The SVG is self-contained and its preview can be paused; use PNG in viewers that do not support SVG animation. The weekly recap can share its own exact completed-week dates and totals.

## Celebrations and recap

Statistics includes daily streaks, personal records, an achievement collection, and **Your week in review** for the latest completed Monday–Sunday week with activity. Historical milestones are initially recorded quietly; durable receipts avoid replay across clients or reloads.

Achievement notifications display for **7.2 seconds**. Other celebration kinds keep their own shorter duration. Fireworks respect reduced motion; local sounds require the browser's user-interaction/audio permission. Changing animation preference does not implicitly disable sound.

Under **Settings → Extras**, independently control achievements, animations, sounds, weekly recap popups, daily streak celebrations, and personal-record celebrations. These presentation settings apply immediately. They do not turn off collection, hide Statistics/sharing, or queue a later backlog of disabled celebrations.

## Model cutoff estimates

**Settings → Chats & goals** also shows inactivity-based cutoff estimates by actual model/effort. These summarize inferred unfinished stops using count, median, P90, and range. They exclude completed/input-waiting/stopped/blocked or otherwise ineligible turns and can be withdrawn when activity resumes. They do not prove a ChatGPT timeout and do not change configured turn limits automatically.

## Local data and privacy

Best-effort sidecars such as `usage-analytics.json`, `statistics-extras.json`, and `turn-cutoff-estimates.json` live with private task metadata. Counters and opaque IDs do not need message bodies or conversation URLs. Collection/read failures do not block messages or automation; buffered writes can lose the last few seconds after a crash.

There is no analytics collection toggle; the old `analyticsEnabled` setting is ignored. Optional Extras switches govern presentation instead. Protect the metadata directory and private owner-chat URL like the rest of the service account's state.

See [Agent chat](https://github.com/devnoname120/codexify/wiki/Agent-Chat), [Configuration](https://github.com/devnoname120/codexify/wiki/Configuration), and [Context and memory](https://github.com/devnoname120/codexify/wiki/Context-and-Memory).

---

Reviewed against **v2.3.24** on **29 October 2026**. Source: [src/usage_analytics.rs](https://github.com/devnoname120/codexify/blob/v2.3.24/src/usage_analytics.rs) · [src/analytics_ui.js](https://github.com/devnoname120/codexify/blob/v2.3.24/src/analytics_ui.js).
