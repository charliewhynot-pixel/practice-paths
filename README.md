# Practice Paths (working title)

Free, structured meditation courses built on talks from the [Dharma Seed](https://dharmaseed.org) archive.
No account, no tracking: progress is stored only on the visitor's device. Save it to your home screen to use it like an app.

Independent, non-commercial project; not made by Dharma Seed. Talks are streamed directly from Dharma Seed and remain the work of their teachers, shared under CC BY-NC-ND 4.0.

## Files
- `index.html`: the whole app, including course content
- `manifest.json`, `sw.js`, `icon-*.png`: home-screen install and offline app shell

## Courses
- Introduction to Mindfulness: Mark Nunberg, six-week course (Common Ground Meditation Center, 2020)
- Ānāpānasati, Mettā: planned

## Data notes
Dharma Seed's feed (`dharmaseed.org/api/1/talks/`, `/teachers/`) sends no CORS headers, so browsers can't call it directly.
Course talk details are copied into `index.html`; audio plays straight from Dharma Seed (no CORS needed for playback).
