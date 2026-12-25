# SignStory Studio

**Sign in. Speak out. Publish both.**

A two-way sign-language caption studio powered by the Sign-Speak IRIS 5 API,
built for the IRIS 5 hackathon.

- **Live camera → captions** — realtime ASL recognition over WebRTC
  (`iris.5.glance` final, `iris.5.glimpse` interim).
- **Text → signing avatar** — `slg.3` generation with timed, karaoke-playable segments.
- **Signed video → captions** — `iris.5.view` translation from URL or upload,
  with confidence-scored segments.
- **Caption editor** — confidence-threshold review queue, find & replace,
  SRT/WebVTT import and export, project JSON.

Static site, no build step. It calls `api.sign-speak.com/v1` directly with a
publishable key capped at 40 credits / 30 days (the documented browser pattern).
The secret key never touches this page.

Live demo: https://buahrasa01-hub.github.io/signstory-studio/
