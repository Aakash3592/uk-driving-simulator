# 🚗 UK Driving Test Simulator

A free browser game to practise for the **UK practical driving test** and the **theory test**. It covers driving on the left, roundabouts, traffic lights, junctions, zebra crossings, speed limits and the test exercises. You're marked like a real examiner, with driving, serious and dangerous faults.

**▶ Play now:** https://aakash3592.github.io/uk-driving-simulator/

Works on **desktop, iPhone, iPad and Android**. No install and no sign-up. You need an internet connection to open the game.

> ⚠️ This is a practice aid for learning the rules and routines. It does not replace lessons with a qualified driving instructor. Always check the official Highway Code. Not affiliated with or endorsed by the DVSA.

---

## ✨ Features

### Road features
- **5 roundabouts and 2 mini-roundabouts**, including four big two-lane roundabouts. One of them, Hospital Roundabout, has 5 exits
- Three roundabouts on the dual-carriageway bypass, where you need to choose the right approach lane
- Traffic lights with the UK sequence: red → red + amber → green → amber
- STOP junction and GIVE WAY junctions
- Zebra crossings with pedestrians, zig-zag lines and flashing beacons
- Speed limits: 10 mph (car park), 20 (school lane), 30, 40, 50, national speed limit (60) and a 70 mph dual carriageway
- Computer-controlled traffic that signals, queues, obeys the lights and gives way

### ⭕ Roundabout challenge
- Six destinations, routed mainly through roundabouts
- Marks give-way, approach speed, signals (left, straight and right), approach-lane choice and lane discipline on two-lane roundabouts
- A results report showing how many roundabouts you drove without a roundabout fault

### 📝 Theory test practice
- **117 original multiple-choice questions** across 14 topics, with an explanation for every answer
- **Mock theory test:** 50 random questions, a 57-minute timer, flag-for-review and a question grid; pass mark 43/50
- **Practise by topic** with instant feedback, and a review of every question you missed
- Your best scores are saved in the browser
- The questions are written for practice and are based on the Highway Code. They are not official DVSA questions

### Mock driving test
- A "tell me" question before you drive off, and a "show me" task while driving
- Independent driving with spoken sat-nav directions (e.g. "At the roundabout, take the 2nd exit")
- Pull up on the left, emergency stop and reverse bay park
- A pass/fail report with every fault and tips on how to improve
- Pass mark as in the real test: **15 or fewer driving faults and no serious or dangerous faults**

### What the examiner marks
Mirrors, signals (missing, misleading or not cancelled), roundabout lane choice, use of speed, positioning and lane discipline, traffic lights, STOP lines, giving way at junctions and roundabouts, turning right across oncoming traffic, pedestrian crossings, following distance, progress and hesitation, moving off safely, emergency stop reaction, pull-up position and bay park accuracy.

### Camera views
- **Top-down map**
- **Car-behind** (rotating map)
- **First-person dashboard**: right-hand-drive seat with a 3D view, rear-view and door mirrors, speedometer, rev counter, steering wheel and a look-over-the-shoulder view when reversing

---

## 📱 Playing on a phone or tablet

1. Open the play link in **Safari (iPhone/iPad)** or **Chrome (Android)**.
2. Hold the device **sideways (landscape)**. The game asks you to rotate it if you're holding it upright.
3. Tap **Start**. On Android the game goes full screen automatically.

**Install it like an app:**
- **iPhone/iPad:** Share button → **Add to Home Screen**
- **Android:** ⋮ menu → **Add to Home screen** or **Install app**

When opened from the home screen, it runs full screen with its own icon.

**Touch controls**

| Where | Buttons |
|---|---|
| Bottom left | ◀ ▶ steer · ⇦ M ⇨ (left indicator, mirrors, right indicator) |
| Bottom right | **GO** and **BRAKE** pedals · **R** (reverse) · **HORN** |
| Right-hand row | **LIGHTS** · **WASH** · **DE-MIST** · **VIEW** (camera) · **PAUSE** |
| Practice mode | **E-STOP** · **PULL UP** · **BAY** · **SHOW ME** |

**Mobile features**
- Multi-touch: steer and accelerate at the same time.
- Vibrates on faults (Android only).
- The screen stays on while you drive.
- The game pauses automatically if you take a call or switch apps.

**Tips**
- On iPhone, turn the **silent switch off** to hear the engine and the examiner.
- Tap any button once to start the sound.

---

## ⌨️ Keyboard controls

| Key | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake |
| `A` / `←` | Steer left |
| `D` / `→` | Steer right |
| `Q` / `E` | Left / right indicator (press again to cancel) |
| `M` | Check mirrors / blind spot |
| `R` | Switch Drive ⇄ Reverse (when stopped) |
| `H` | Horn |
| `L` | Dipped headlights |
| `U` | Windscreen washers |
| `N` | Rear demister |
| `V` | Change camera view |
| `P` / `Esc` | Pause |

**Practice mode extras:** `1` emergency stop · `2` pull up on the left · `3` drive back for the bay park · `4` show me question

### Driving tips
- Use **Mirrors → Signal → Position → Speed → Look**: press `M` before you signal or turn.
- The car is an automatic, and the indicators cancel themselves after a turn.

---

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | The whole game: HTML, CSS and JavaScript in one file, with no dependencies |
| `manifest.webmanifest` | Lets the game be installed to the home screen and open full screen in landscape |
| `icon-192.png`, `icon-512.png` | App icons for Android and browsers |
| `apple-touch-icon.png` | Home-screen icon for iPhone/iPad |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |

---

## 🚀 Run locally

```bash
git clone https://github.com/Aakash3592/uk-driving-simulator.git
cd uk-driving-simulator
python -m http.server 8000
# then visit http://localhost:8000
```

You can also open `index.html` directly in a browser. The home-screen install only works when the game is served over http(s), for example from GitHub Pages.

---

## 🛠️ Tech overview

- **Rendering:** HTML5 Canvas 2D, including a simple custom 3D projection for the first-person view
- **Audio:** Web Audio API for the engine, horn and indicator sounds; Web Speech API for the examiner's voice
- **Input:** Pointer Events for multi-touch buttons; keyboard on desktop
- **Mobile:** Screen Wake Lock, Vibration and Fullscreen APIs where the browser supports them, and safe-area insets for notched phones
- **Code layout:** everything is in one `<script>` block in `index.html`, split into sections:
  - `WORLD` – road network, junctions and crossings
  - `STATE` – game state
  - Traffic and pedestrian AI
  - `FAULTS` – fault marking
  - `ROUTE` – sat-nav routing
  - `MOBILE HELPERS` – wake lock and full screen
  - `GAME FLOW` – test sequence
  - `PLAYER` – car physics and rules
  - `EVENTS` – exercises
  - `RENDER` – top-down and chase views
  - `FIRST-PERSON 3D VIEW`
  - `INPUT` – keyboard and touch controls

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md). New to open source? Look for issues labelled **good first issue**.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-improvement`
3. Commit your changes and open a pull request.

Ideas: more road types (bus lanes, box junctions, pelican and puffin crossings), parallel parking and forward bay parking, weather and night driving, a manual gearbox, tilt-to-steer on phones, more show me / tell me questions, and other languages.

Please report bugs through **Issues**. Include your browser and device, and the steps that cause the problem.

---

## 📄 Licence

Released under the [MIT License](LICENSE).

Show me / tell me questions adapted from GOV.UK, used under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

