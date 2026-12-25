# SignStory Studio

**Sign in. Speak out. Publish both.**

A two-way sign-language caption studio powered by the Sign-Speak IRIS 5 API,
built for the IRIS 5 hackathon.

- **Two-way conversation** — one WebRTC call, three modalities: signing is
  recognized (`iris.5.glance` + `glimpse` interim) and can be spoken aloud
  (TTS), speech is heard (`asr.1`) and signed back by the live `slg.3` avatar.
  Typed text and voice notes work as fallbacks; the transcript exports as
  text or SRT.
- **Live camera → captions** — realtime ASL recognition over WebRTC.
- **Text → signing avatar** — `slg.3` generation, avatar picker from
  `GET /avatars`, replaceable solid backdrop on v2 avatars, karaoke segments.
- **Signed video → captions** — `iris.5.view` translation from URL or
  `POST /files` upload, confidence-scored segments plus an SRT `caption_file`.
- **Caption editor** — confidence-threshold review queue, per-segment
  feedback to Sign-Speak (`POST /feedback`), find & replace, caption
  translation to Spanish/Indonesian, SRT/WebVTT import and export, project JSON.

Static site, no build step. It calls `api.sign-speak.com/v1` directly with a
publishable key capped at 100 credits / 30 days (the documented browser
pattern). The secret key never touches this page.

Live demo: https://buahrasa01-hub.github.io/signstory-studio/
