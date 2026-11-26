# Alpha status

`alpha_status.json` is read by Project Cyber Pizza alpha builds when they start and each time they return to the main menu. A run already under way is never cut short. The file can close builds early, but it can't keep a build going past its 21 days.

- `open`: `false` closes every build. The field must be present: a file without `open` counts as unreachable, and builds then fall back to the 21-day rule.
- `minBuildUtc`: an ISO 8601 UTC time such as `"2026-12-01T00:00:00Z"`. Builds made before it are closed; newer builds stay open. Empty closes none, and so does a value that isn't a time.
- `message`: when not empty, replaces the text on the closed screen. It never shows on the screen for a build that ended after its 21 days.

A change can take up to 5 minutes to reach players, because raw.githubusercontent.com caches the file.

Until 2026-12-17 05:05 UTC, builds made before this repo existed still read the old status gist. Make every change there too, with the same content.
