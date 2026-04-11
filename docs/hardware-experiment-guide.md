# Mac Hardware Experimentation Guide

A map of every accessible hardware sensor on macOS and fun things you can build with each.

---

## IOKit HID

### Accelerometer — Bosch BMI286 IMU (X/Y/Z g-force, raw)
- **Tilt maze game** — physical MacBook tilt = game controller, roll a ball through a maze
- **Delivery abuse logger** — run it during shipping, review g-force spike history when package arrives
- **Seismograph** — log micro-vibrations and compare against USGS real-time earthquake feeds
- **Drunk typing detector** — correlate wrist tremor patterns with keystroke timing

### Gyroscope — same IMU (angular velocity)
- **6-DOF input device** — combine with trackpad for full spatial controller, no external hardware
- **"Stop fidgeting" focus enforcer** — detects laptop wobble, pauses music until you settle
- **Tilt-corrected drawing tool** — compensate canvas rotation based on how you're holding the Mac

### Ambient Light Sensor — raw lux value
- **Circadian rhythm logger** — track light exposure all day, generate a sleep-readiness score at night
- **Office lighting compliance checker** — alert when lux drops below healthy working levels
- **Candle flicker detector** — True Tone sees warm flicker, auto-triggers cozy mode (dim screen, lo-fi music)

### Trackpad — raw multitouch, pressure, palm rejection events
- **Weighing scale** — pressure under fingers maps to grams
- **Piano with velocity** — press harder = louder note, raw pressure = MIDI velocity
- **Fingerprint ridge analyzer** — study blob shape from multitouch contact geometry
- **Heartbeat detector** — press fingertip firmly, measure pulse oscillations in pressure signal

### Keyboard — individual key events, backlight control
- **Rage detector** — measure keystroke force/cadence, flash red when you're hammering keys
- **Typing rhythm game** — stay on beat or lose points, keyboard as a drum pad
- **Backlight morse code** — encode messages in keyboard backlight flashes
- **WPM biometric baseline** — your typing speed and rhythm is surprisingly unique, use as soft auth

### Battery — voltage, current, cycle count, temperature, charge state
- **Charge hygiene enforcer** — alert when sitting at 100% plugged in for too long
- **Meeting energy cost tracker** — measure mAh drain per calendar event, assign a cost to each meeting
- **"Anxiety logger"** — how many times did you open/close lid + charge cycles in a day tells a story

### Fans — RPM read/write
- **Mac Tamagotchi** — fan RPM = heart rate of a virtual pet, it panics when you stress the CPU
- **Fan-based ambient display** — fan speed visualized as wind in a live wallpaper
- **Force-spin stress test** — pin fans to max, measure how fast CPU recovers thermally

### USB/Thunderbolt — device attach/detach events, device descriptors
- **Desk presence detector** — specific USB device (keyboard/monitor) appearing = you sat down, log it
- **"Stranger plugged something in" alert** — unknown USB VID/PID triggers notification + screenshot
- **Auto-profile switcher** — dock connected = work mode, undocked = personal mode (wallpaper, DNS, etc.)

---

## SMC (System Management Controller)

### Thermal Sensors — 30+ temperature points
- **"Is my Mac lying?" detector** — cross-reference CPU temp with Activity Monitor's reported load
- **Crypto miner detector** — abnormal watt draw + thermal signature = something mining in background
- **Study session intensity logger** — correlate task type (coding vs browsing) with thermal signature over time

### Power Draw — wattage per subsystem
- **Per-app energy cost display** — show real watt cost of running Figma vs VS Code vs Chrome
- **"Green mode" enforcer** — alert when total draw exceeds a watt budget you set
- **Charging pattern optimizer** — learn your daily schedule, suggest when to unplug

### Fan Control — force RPM
- **Preemptive cooling** — detect a render/compile about to start, spin fans up before thermals spike
- **Quiet mode scheduler** — force fans low during meetings, restore after call ends
- **Fan speed as music visualizer** — sync RPM to BPM of whatever's playing (chaotic but fun)

### Lid Sensor — open/closed state
- **Lid anxiety tracker** — count open/close events per hour as a stress proxy
- **Auto-presence broadcaster** — lid open = post status to Slack as "at desk"
- **Timed focus enforcer** — lid close for < 2 min counts as a distraction break, log it

---

## AVFoundation

### Camera — raw frames, exposure, focus, white balance
- **rPPG heart rate monitor** — just your face, no wearable, skin color oscillations = pulse
- **Micro-expression mood journal** — silent hourly snapshot, classify emotion, graph your day
- **Posture cop** — detect slouch via head position relative to frame, buzz you back upright
- **"Is anyone watching?" screen locker** — no face detected for N seconds = blur screen

### Microphone — raw PCM audio buffers
- **Snore detector** — run during nap mode, log snoring events with timestamps
- **Baby cry classifier** — trained on cry patterns, alerts you from another room
- **"How loud is this coffee shop?" meter** — real-time ambient noise level with a historical graph

---

## CoreAudio

### Speakers — ultrasonic output (sonar mode)
- **Room occupancy detector** — emit 20kHz tone, mic detects reflection changes when someone walks in
- **Breathing rate monitor** — sit still, sonar picks up chest wall movement at ~0.5Hz
- **Contactless gesture detector** — wave hand, detect doppler shift in reflected ultrasound

### Microphone — low-latency tap access
- **Clap-to-action triggers** — clap once = mute Zoom, twice = next slide
- **Swear jar counter** — detect specific audio patterns, increment a counter and a jar graphic fills up
- **Beat-tap tempo detector** — tap a rhythm, extract BPM for musicians or DJ tools

---

## CoreWLAN

### Wi-Fi — scan nearby networks, RSSI per AP, channel, BSSID
- **Indoor position heatmap** — walk around with Mac, log RSSI from multiple APs, triangulate position
- **"Neighborhood watch" logger** — detect new BSSIDs appearing over time, alert on unknowns
- **Signal dead zone mapper** — walk your apartment, generate a floor plan heatmap of Wi-Fi strength

---

## IOBluetooth / CoreBluetooth

### Bluetooth — device discovery, RSSI, LE advertising
- **"Is my phone still with me?" alarm** — RSSI drops below threshold = phone left behind alert
- **Office presence heatmap** — log when known devices appear at your desk throughout the day
- **Pet location tracker** — BLE tag on collar, Mac logs timestamps when pet is in range
- **Custom BLE beacon broadcaster** — advertise your Mac as a named beacon, trigger actions on nearby devices

---

## CoreLocation

### Location — GPS/Wi-Fi triangulation
- **Commute pattern logger** — auto-detect home/office/cafe based on location clusters
- **"Did I leave the house?" geofence** — trigger automations when Mac leaves a defined zone
- **Location-based profile switcher** — office location = work DNS + VPN auto-connect

### Heading — magnetic compass
- **Desk orientation logger** — track which direction you face (useful for feng shui nerds)
- **Navigation overlay** — minimal compass HUD for hiking or urban wayfinding with MacBook
- **"True North" calibration tool** — cross-reference with True Tone and light sensor for time-of-day accuracy

---

## NearbyInteraction (M-series Macs)

### UWB chip — centimeter-level distance + direction to iPhone/AirTags
- **Room-aware audio** — shift speaker balance left/right based on exactly where you're sitting
- **Automatic app handoff** — not iCloud fuzzy handoff, but trigger on physical cm-level proximity
- **"Follow me" playlist** — music follows you room to room via UWB-detected movement
- **Precision desk lock** — Mac locks the moment your iPhone moves > 1.5 meters away

---

## IOKit Display / CoreDisplay

### True Tone Sensor — ambient color temperature
- **Smarter Night Shift** — shift display warmth based on actual measured ambient color, not just time
- **Candle vs LED vs sunlight classifier** — True Tone + lux together fingerprint light source type
- **"Healthy lighting" report** — log color temperature exposure throughout day, flag harsh blue light periods

### Display Brightness — read and set
- **Micro-nap detector** — if lux suddenly drops to zero and stays there, you probably closed your eyes
- **Brightness-based focus timer** — dim screen slowly over a Pomodoro, full bright = break time
- **Sync brightness to music mood** — slow sad song = dim warm, fast hype = bright cool

---

## NSEvent / Multitouch Private Framework

### Trackpad Pressure — Force Touch stage 1 & 2, continuous float
- **Stress ball with feedback** — squeeze pressure displayed as a crumpling face, harder = more stressed
- **"How nervous are you?" pre-meeting checker** — press and hold, variance in pressure = nerves
- **Pressure-sensitive drawing canvas** — line weight directly mapped to Force Touch float value

### Raw Multitouch — finger positions, size, angle
- **Finger count game controller** — 1 finger = walk, 2 = run, 3 = jump, 4 = attack
- **Chord recognition** — detect which fingers are down simultaneously, map to musical chords
- **Blob shape biometrics** — your finger contact geometry is unique enough to use as a soft identity signal

---

## Wildcard Combos

| Combo | What it unlocks |
|---|---|
| Accelerometer + Mic | Distinguish typing vs coughing vs desk slam vs earthquake |
| Sonar (speaker+mic) + Camera | Know someone is in the room AND who it is |
| rPPG (camera) + SMC thermal | Stress detector: heart rate + skin-adjacent temps fused |
| Gyroscope + Trackpad | Full 6-DOF spatial input, no extra hardware |
| BT RSSI + Lid sensor | "Did I forget my phone when I closed the laptop?" |
| True Tone + Lux + Time | Circadian health score updated every 15 minutes |
| UWB + CoreAudio | Spatial audio that actually knows where you are in the room |
