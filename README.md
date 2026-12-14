# 🚗 UK Driving Test Simulator

A free browser game to practise for the **UK practical driving test**. It covers driving on the left, roundabouts, traffic lights, junctions, zebra crossings, speed limits and the test exercises. You're marked like a real examiner, with driving, serious and dangerous faults.

**▶ Play now:** https://aakash3592.github.io/uk-driving-simulator/

Works on desktop and mobile. No install, no sign-up, no internet connection needed once the page has loaded.

> ⚠️ This is a practice aid for learning the rules and routines. It does not replace lessons with a qualified driving instructor. Always check the official Highway Code.

---

## ✨ Features

### Road features
- Roundabouts (including one on a dual carriageway) and a mini-roundabout
- Traffic lights with the UK sequence: red → red + amber → green → amber
- STOP junction and GIVE WAY junctions
- Zebra crossings with pedestrians, zig-zag lines and flashing beacons
- Speed limits: 10 mph (car park), 20 (school lane), 30, 40, 50, national speed limit (60) and a 70 mph dual carriageway
- Computer-controlled traffic that signals, queues, obeys the lights and gives way

### Mock driving test
- A "tell me" question before you drive off, and a "show me" task while driving
- Independent driving with spoken sat-nav directions (e.g. "At the roundabout, take the 2nd exit")
- Pull up on the left, emergency stop and reverse bay park
- A pass/fail report with every fault and tips on how to improve
- Pass mark as in the real test: **15 or fewer driving faults and no serious or dangerous faults**

### What the examiner marks
Mirrors, signals (missing, misleading or not cancelled), use of speed, positioning and lane discipline, traffic lights, STOP lines, giving way at junctions and roundabouts, turning right across oncoming traffic, pedestrian crossings, following distance, progress and hesitation, moving off safely, emergency stop reaction, pull-up position and bay park accuracy.

### Camera views
- **Top-down map**
- **Car-behind** (rotating map)
- **First-person dashboard**: right-hand-drive seat with a 3D view, rear-view and door mirrors, speedometer, rev counter, steering wheel and a look-over-the-shoulder view when reversing

### Also included
- Free practice mode
- Highway Code essentials page
- Examiner voice, engine sound and indicator tick
- Touch controls on mobile

---

## 🎮 Controls

| Key | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake |
| `A` / `←` | Steer left |
| `D` / `→` | Steer right |
| `Q` | Left indicator (press again to cancel) |
| `E` | Right indicator (press again to cancel) |
| `M` | Check mirrors / blind spot |
| `R` | Switch Drive ⇄ Reverse (when stopped) |
| `H` | Horn |
| `L` | Dipped headlights |
| `U` | Windscreen washers |
| `N` | Rear demister |
| `V` | Change camera view |
| `P` / `Esc` | Pause |

**Practice mode extras:** `1` emergency stop · `2` pull up on the left · `3` drive back for the bay park · `4` show me question

**Mobile:** turn your phone to landscape. On-screen buttons appear for steering, accelerating (GO), braking (BRK), indicators, mirrors, reverse, horn, pause and camera.

### Driving tips
- Use **Mirrors → Signal → Position → Speed → Look**: press `M` before you signal or turn.
- The car is an automatic, and the indicators cancel themselves after a turn.

---

## 🚀 Run locally

The whole game is a single file, `index.html`, written in plain HTML, CSS and JavaScript with no dependencies.

```bash
git clone https://github.com/Aakash3592/uk-driving-simulator.git
cd uk-driving-simulator
# Open index.html in your browser, or serve it:
python -m http.server 8000
# then visit http://localhost:8000
```

Or click **Code → Download ZIP** and open `index.html`.

---

## 🛠️ Tech overview

- **Rendering:** HTML5 Canvas 2D, including a simple custom 3D projection for the first-person view
- **Audio:** Web Audio API for the engine, horn and indicator sounds; Web Speech API for the examiner's voice
- **Code layout:** everything is in one `<script>` block in `index.html`, split into sections:
  - `WORLD` – road network, junctions and crossings
  - `STATE` – game state
  - Traffic and pedestrian AI
  - `FAULTS` – fault marking
  - `ROUTE` – sat-nav routing
  - `GAME FLOW` – test sequence
  - `PLAYER` – car physics and rules
  - `EVENTS` – exercises
  - `RENDER` – top-down and chase views
  - `FIRST-PERSON 3D VIEW`
  - `INPUT` – keyboard and touch controls

---

## 🤝 Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-improvement`
3. Commit your changes and open a pull request.

Ideas: more road types (bus lanes, box junctions, pelican and puffin crossings), parallel parking and forward bay parking, weather and night driving, a manual gearbox, more show me / tell me questions, and other languages.

Please report bugs through **Issues**. Include your browser and device, and the steps that cause the problem.

---

## 📄 Licence

Released under the [MIT License](LICENSE).
