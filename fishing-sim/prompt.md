Build a complete, playable Stardew Valley-inspired fishing game in a single self-contained HTML file (`index.html`) using vanilla HTML5 Canvas, CSS, and JavaScript. Do not use external libraries, CDNs, images, or audio files.

### 1. Core Loop & State Machine
Implement a clean state machine with delta-time (`dt`, clamped to max 0.05s) physics and zero leaked timers between rounds:
- **IDLE**: Fisherman on a wooden dock beside animated water. Hold `Space` or Left Click to charge an oscillating cast-power bar; release to cast.
- **CASTING & WAITING**: Bobber arcs into the water (distance scales with cast power) with a ripple splash. After a random 1.5–4.0s wait, show a `!` alert above the bobber and play a bite chime. The player has 0.8s to press `Space` or click to hook the fish; otherwise it escapes and returns to IDLE.
- **REELING**: Display the vertical fishing mini-game overlay next to the bobber.
- **RESULT**: Show a summary card with species, length (inches), quality tier (Normal, Silver, or Gold—Gold requires a "Perfect Catch" where the fish never leaves the bar, or high cast power + fast catch), gold earned, and any treasure loot. Clicking or pressing `Space` starts the next round cleanly.

### 2. Reeling Physics & Mechanics
Use a normalized vertical track (0 = bottom, 100 = top):
- **Catch Bar**: Green bar spanning 22% of the track. Holding input accelerates it upward; releasing applies downward gravity. Hitting the bottom triggers a dampened bounce (velocity reverses at 40% magnitude) instead of stopping dead; hitting the top clamps velocity to 0.
- **Fish AI (4 Species)**: Pick a species weighted loosely by cast distance, each with distinct movement physics (do not just use random jitter):
  1. *Carp* (Easy): Slow, smooth drifting near the bottom half.
  2. *Bass* (Medium): Steady glides to target depths with brief pauses.
  3. *Catfish* (Hard): Sudden darts with momentum and occasional fake-outs.
  4. *Legend* (Very Hard): High-speed, high-amplitude darts and rapid reversals.
- **Progress Gauge**: Adjacent vertical meter starting at 30%. Fills while the fish overlaps the catch bar (bar glows/pulses) and drains slightly slower when outside (bar dims/shakes slightly). Reaching 100% catches the fish; 0% loses it.
- **Treasure Chest**: 35% chance to appear at a fixed track position during reeling. Overlapping it fills a separate ring/bar; opening it AND successfully catching the fish awards bonus gold.

### 3. Visuals, Audio & Persistence
- **Canvas Art**: Cozy pixel-inspired or crisp hand-drawn aesthetic—sky gradient, parallax clouds or hills, animated water shimmer, dock, fishing line curve, and bobber splash particles.
- **Procedural Audio**: Synthesize cast whoosh, water splash, bite alert, subtle reeling tick, treasure chime, and catch/fail jingles via Web Audio API. Unlock `AudioContext` safely on first gesture and include a mute toggle.
- **HUD & Edge Cases**: Display total Gold, Catch Streak, and a toggleable Collection Log (species caught + personal best size). Handle `pointerup`/`mouseup` outside the canvas and window blur so inputs never get stuck.