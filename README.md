# Alpha status

`alpha_status.json` is read by alpha builds at start to check whether the alpha is still open.

- `open`: false closes every build.
- `minBuildUtc`: builds made before this UTC time are closed.
- `message`: optional text shown with the closed screen.
