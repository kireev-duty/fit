# fit

A small offline-first workout app for the phone: legs, glutes, core, pelvic floor and bike intervals.

- Today's workout: 2, 3 or 4 days a week (X/Y full body, A → B → C, or A → bike → B → C), gym or home, with start/end photos and technique cues for every exercise
- My gym: tick the equipment your club has (trap bar, rack, cables, leg press, dip bars, sauna…) and missing exercises swap themselves for an equivalent
- Ramp-up: the first two weeks are 2 easy sets with a "find your working weight" cue, then a 4-week cycle (3 working weeks + 1 deload) counted automatically
- "To 100" tab: a 15-minute test every 4 weeks (weight, waist, InBody fat and muscle, grip, pull-ups, push-ups, plank, 20-min bike, resting HR, VO2max from the watch or estimated from resting HR), charts and traffic-light targets (VO2max: Mandsager 2018, grip: Leong 2015, activity: WHO 2020)
- Bottom tab bar, back-button aware screens, and a gym mode: exercises as an accordion that opens the next one when you finish
- Exercise swaps (same muscles), per-exercise notes, last-3-sessions view, workout history and personal records
- Set logging with +/− buttons, last-session prefill, double-progression hints, rest timer, plate calculator and warm-up sets
- Progress charts (working weight, body weight, sessions per week, Kegel streak) drawn as plain SVG
- Coach notes and per-exercise targets read from the private repo (`coach/next.json`)
- Pelvis tab: Kegel timer, a 10-minute guided hip and pelvis mobility flow with photos, and a paced breathing timer (6 breaths/min)
- 4×4 / 30-30 bike interval timer with sound
- One-tap workout report shared to any messenger
- Works without internet after the first visit (service worker), installable to the home screen

Open: https://kireev-duty.github.io/fit/ → browser menu → **Add to Home screen**.

Exercise photos: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (Unlicense, public domain).
Everything else is plain HTML/CSS/JS, no build step.

## Reports

"Save workout" queues the report on the phone and, once online, commits it as a Markdown file to a private repo
(`fit-log/reports/`). The access key is a fine-grained GitHub token limited to that one repo (Contents: read/write),
entered in Settings and stored only in the phone's localStorage — it is never part of this repository.
