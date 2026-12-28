# smartup-video-library

`videos.json` feeds the YouTube video cards in the Today app. Edit it on `main`; the app picks changes up on its next background refresh (no app release needed).

- `version`: bump on every change.
- `channel`: your YouTube channel URL (https). Leave empty to hide the "Channel" link.
- `videos[].id`: the 11-character YouTube id. `type`: `video` or `short`.
- `videos[].dates`: list of `MM-DD` days it appears on (e.g. `["01-26"]`).
- `day` is a free-text note (name of the day), ignored by the app.
- `duration`, `lang`, `order` are optional (`order`: lower shows first).
- `videos[].visible`: `true` to show, `false` to hide (e.g. video removed from YouTube, or skip for now). Required: entries without `"visible": true` are not shown.
