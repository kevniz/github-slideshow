# Sofia's Golf Games: Project Brief

## Goal
Build a games app for Sofia that works with her **Garmin R10** launch monitor, played on her **phone**. Score each shot from real launch monitor data instead of her tapping Point / No point. Any automation that works gets added back into her practice journal later.

## Current setup
- **Practice journal (live):** https://kevniz.github.io/github-slideshow/sofia-journal/
- **Code:** GitHub repository `kevniz/github-slideshow`, file `sofia-journal/index.html`, branch `claude/confident-turing-yb9nd4`
- **Coach view:** https://claude.ai/artifact/JPzCqW1NdPmxUV2BLAUa2d. Kevin pastes Sofia's texts here.
- The journal is a single web page. Her data is saved on her phone. No login.

## The games

### 1. Distance wedge game
- **Range:** 40–100 yds. Each shot gets a random target, any whole yard.
- **Shots:** 15
- **Scoring:** carry within **±3 yds** of the target = 1 point, otherwise 0.
- **Max score:** 15
- **Data needed per shot:** carry distance

### 2. Mid iron distance control
- **Range:** 100–160 yds. Each shot gets a random target, any whole yard.
- **Shots:** 15
- **Scoring:** carry within **±5 yds** of the target = 1 point, otherwise 0.
- **Max score:** 15
- **Data needed per shot:** carry distance

### 3. Don't cross the line game
- **Setup:** she picks a target line and enters her club once per game.
- **Shots:** 10
- **Scoring by where the ball finishes relative to the line:**
  - Within 2 yds left or right: **+10**
  - More than 2 yds but less than 6 yds right: **+5**
  - 6 yds or more right: **0**
  - More than 2 yds left (crossed the line): **−5**
- **Max score:** 100. Scores can go below zero.
- **Data needed per shot:** left/right distance from the target line. Check what the Garmin Golf app calls this and which side it treats as negative.

### Other competitive drills (manual, no game logic)
- **Putting test:** 20 putts from 8 ft or the end of the putting mat. Score = putts made out of 20.
- **9-hole sim round:** round score (lower is better).

## Features already in the journal's games (keep these)
- **Rules** dropdown on each game.
- Big target display with the shot number and running score.
- **Undo last shot** brings the same target back.
- Keeps her place if she leaves the page or reloads.
- Restart needs two taps.
- Unfinished games save as "unfinished" and don't count toward best scores or trends.
- History keeps every shot: the target and point for wedge and iron, the result and points for the line game.

## Garmin R10 notes
- The R10 connects by Bluetooth to the **Garmin Golf** app. Garmin doesn't offer a public way for other apps to read shots live.
- Community connectors that relay R10 shots, usually to simulator software like GSPro, run on a **PC/laptop with Bluetooth**, not a phone.
- iPhone web pages can't use Bluetooth. Android Chrome supports Web Bluetooth, but the R10's connection is private.
- **Phone-only option:** she types the carry (and left/right) from the Garmin app and the game scores it. The downside is switching apps after every shot. A second device running the game makes this easier.
- **Laptop option:** R10 → community connector → small helper program → game page, with automatic scoring. This needs a laptop at the range.
- **To check first:**
  - What the Garmin Golf app shows per shot: the carry and left/right labels, and their sign convention.
  - Whether the R10 can connect to the Garmin app and a connector at the same time.
  - Whether a laptop at the range is realistic for her.

## Bringing results back into the journal
The journal shares sessions as text ending in a code line `SJ1.<base64>.`. The base64 is UTF-8 JSON in this shape:

```
{ "v":1, "g":<weekly goal 1-7>, "s":[ <session>, ... ] }
```

Each session looks like this:

```
{
  "date": "YYYY-MM-DD",
  "saved": <unique id, ms timestamp>,
  "notes": "",
  "reps":   { "full":n, "lead":n, "trail":n, "normal":n },
  "tnotes": { "<same keys>": "note" },
  "scores": { "wedge15":n, "iron15":n, "line10":n, "putt20":n, "sim":n },
  "games": {
    "wedge15": [ { "y":<target yds>, "hit":true|false }, ... ],
    "iron15":  [ ... same ... ],
    "line10":  [ { "r":"c"|"r5"|"r6"|"l", "p":10|5|0|-5 }, ... ]
  },
  "clubs": { "line10": "7 iron" }
}
```

- A score only appears in `scores` when the game is complete (15, 15 or 10 shots).
- `saved` is the session's id. The coach view skips sessions it already has and replaces a session sent again with the same id.
- To add launch monitor data later, extend each shot with fields like `{ "carry":75.4, "side":-1.2 }`. Older pages can ignore them safely.

## First decision for the new project
Phone-only (typed numbers) or a laptop at the range (automatic). That decides everything else.
