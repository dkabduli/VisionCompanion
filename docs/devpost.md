# Devpost draft: SeeWalk

> Draft for the Hack the Hill III submission. Fill the `TODO`s after filming. **Submit by 9:30 AM Sunday** (hard deadline 10:00).

**Name:** SeeWalk
**Tagline:** A white cane finds the ground. SeeWalk finds everything else.

---

## Inspiration

A white cane is excellent at the ground in front of you: curbs, steps, the edge of the path. It can't tell you about the bike coming toward you, the car pulling into the crosswalk, or the branch at head height that the cane passes right under.

Existing "AI eyes" apps tend to describe everything ("a sunny street with trees and a red building…"), which is exhausting to listen to while walking, and they sometimes guess. We wanted something that stays quiet until it matters, says it in four words, and admits when it can't see.

## What it does

SeeWalk runs on a phone worn on the chest, facing forward, with open-ear headphones so the walker can still hear traffic.

- **Speaks only what matters.** People, bikes, cars, crosswalks, stop signs, curbs, potholes, stairs, obstacles in the path and **obstacles at head height**. Nothing off the path, and never scenery.
- **Four words max, hazard first.** "Bike on your left." "Obstacle at head height."
- **Left/right tones.** A short tone panned to the hazard's side plays before the phrase, so direction registers instantly.
- **Knows what's approaching.** Each request compares the current snapshot with the previous one.
- **"SeeWalk, what's ahead?"** Ask hands-free, or tap the lower half of the screen.
- **Bilingual from day one.** English and French, in the same voice.
- **Never guesses.** Low-confidence hazards are dropped. When asked about an unreadable scene, it says "Unclear", and it never says "safe" or "clear".
- **Fails out loud.** If the connection drops it says "No connection, I can't see right now" (and "Connection back" when it returns). A covered lens gives "Camera blocked". Silence never means all clear by accident.
- **Private.** Snapshots are processed and discarded, and people are never identified.

## How we built it

```
Camera → Gemini (sees) → SeeWalk (decides) → ElevenLabs (speaks) → headphones
```

- **Phone app:** React + Vite + TypeScript in iPhone Safari. `getUserMedia` streams the rear camera. Every ~1.5 s a frame is drawn to a canvas and sent as a 768 px JPEG, with only one request in flight at a time.
- **Backend:** FastAPI (Python), which holds the API keys and exposes `/analyze`, `/tts`, `/listen` and `/health`.
- **Gemini 3.5 Flash-Lite (multimodal vision):** we send the prompt plus **both the previous and current snapshot in one request**, with `thinking_level: "minimal"` and a JSON schema. Gemini returns structured hazards (`type`, `direction`, `distance`, `urgency`, `confidence`, `approaching`, `phrase`), so the phone never parses free text. Two frames cost no extra latency (~1.35 s vs ~1.3 s).
- **Gemini for voice commands:** iOS blocks Safari's speech recognition, so the app records the mic itself and Gemini listens for the wake phrase "SeeWalk, what's ahead?".
- **ElevenLabs Flash v2.5:** speaks each alert live in the "River" voice (one multilingual voice for EN + FR) in ~0.2 s to first audio, with results cached per phrase.
- **ElevenLabs Multilingual v2:** 48 pre-generated clips bundled in the app, played when the network is down.
- **Web Audio API:** panned left/center/right tones and speech playback.
- **Alert filter:** confidence ≥ 0.6, the same hazard is not repeated within 5 s, and the most urgent one wins.
- **Cloudflare Tunnel:** HTTPS so iPhones can use the camera during development.

**End to end: camera → walker hears it in ≈ 1.5–1.8 s.**

## Challenges we ran into

- **Latency.** A hazard warning is useless if it arrives after the hazard. We measured every option:
  - Gemini 3.8 Flash: **3.9–37.7 s per frame** (its lowest thinking level is "low"), far too slow.
  - Gemini 3.8 Live speaking for itself: ~1.1 s to first audio, but it replaced our chosen voice, answers ran ~4 s long, and it was hard to control what it said.
  - Gemini 3.8 Live → transcript → ElevenLabs: ~1.3–1.5 s, but it needs a WebSocket relay, and Live can't return text directly.
  - **Gemini 3.5 Flash-Lite with minimal thinking: 1.16–1.31 s**, with structured JSON. This is what we chose, paired with ElevenLabs Flash (~0.2 s).
- **iOS Safari.** It blocks speech recognition, so we built our own mic capture and send the audio to Gemini. Hash changes don't reload the page, and the screen locking silently freezes the app.
- **Detecting a covered lens.** We tuned the brightness threshold from real iPhone data so "Camera blocked" fires when the lens is covered but not in shade.
- **Not guessing.** We tuned the prompt against our own chest-height photos (glass doors, bike racks, protruding water fountains, stop signs, cracked sidewalks) until it stopped inventing hazards.

## Accomplishments that we're proud of

- A real, working walk: point the phone at a stop sign and hear "Stop sign ahead" in under two seconds.
- An assistant that is honest about what it can't see, and fails out loud.
- Bilingual in the same voice, from the first version.
- TODO: add a highlight from filming.

## What we learned

- Picking the model is a latency problem before it's an accuracy problem. Measure first.
- For accessibility, what you *don't* say matters as much as what you do.
- Structured output turns a vision model into something you can build reliable UX on.

## What's next for SeeWalk

- Transit: read bus numbers as they pull in.
- An on-device fast layer (COCO-SSD) for bikes and cars in ~0.2 s.
- A dedicated wearable instead of a phone on a lanyard.
- A crowd-sourced hazard map (potholes, construction) shared with the city.
- Night and rain support.

## Built with

`gemini-api` · `elevenlabs` · `fastapi` · `python` · `react` · `typescript` · `vite` · `web-audio-api` · `cloudflare`

---

## Submission checklist

- [ ] Video link (YouTube, unlisted is fine): TODO
- [ ] GitHub: <https://github.com/dkabduli/SeeWalk>
- [ ] All 4 teammates added and **accepted**: Aroha, Abdul, Jibril, Siddig
- [ ] Prizes: Best Use of Gemini API, Best Use of ElevenLabs, Best UI/UX (+ Vultr / GoDaddy / Tiger Data **only if actually used**)
- [ ] Screenshots: app screen with a caption, the 3D model
- [ ] Double-check every claim above against what the final build actually does (tones, EN/FR, "What's ahead?" voice command)
- [ ] **Submitted by 9:30 AM Sunday**
