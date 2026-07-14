# leap-browser

Browser hand tracking straight from the **Ultraleap Leap Motion** sensor — no
Python, no build step, no extra server process. The Leap Motion service already
exposes a WebSocket on `ws://127.0.0.1:6437`; the browser connects to it
directly via [`leap-browser.js`](leap-browser.js).

A self-contained, dependency-free ES module. It delivers the **full, raw Leap
data** every frame — nothing is dropped and nothing is remapped to another
skeleton format.

Unlike an RGB webcam pipeline, the Leap sensor uses active IR + depth, so it
does not lose hands when they blend into the background or move away from a
camera. Trade-off: it tracks a **maximum of 2 hands**.

## Why the browser-direct approach

This machine runs the older **Leap Motion Core Services** (v5.0.0-preview), which
serves the legacy WebSocket API on port 6437. The browser reads hand data
directly — the cleanest option here, since the Python `leapc` bindings would
need a matching precompiled module (only shipped for Python 3.8 on Gemini 5.17+)
or compiling from C source, neither available on this setup.

## Quick start

1. Make sure the Leap Motion service is running and tracks your hand in the
   **Ultraleap Control Panel / Visualizer**.
2. Serve this folder over HTTP (browsers block ES module imports from
   `file://`):
   ```powershell
   npm run demo          # -> npx serve .
   # or: python -m http.server 8000
   ```
3. Open `leap-demo.html` (e.g. http://localhost:3000/leap-demo.html). Hold a
   hand over the sensor — the skeleton is drawn live from Leap's own joints,
   with grab/pinch readouts.

## Usage

```js
import { LeapHandSource, FINGER_NAMES, FINGER_JOINTS } from "./leap-browser.js";

const leap = new LeapHandSource({
  onStatus: (s) => console.log("leap:", s),   // connecting | connected | disconnected
  onFrame: ({ hands, frameId, frameRate }) => {
    for (const h of hands) {
      // h.palmPosition, h.wrist, h.grabStrength, h.pinchStrength, ...
      for (const f of h.fingers) {
        // f.type (0 thumb .. 4 pinky), f.extended, f.mcpPosition, f.btipPosition, ...
      }
    }
  },
  // optional: called once per hand per frame
  onHand: (hand, frame) => {},
});
leap.connect();
// leap.disconnect();  // stop + prevent auto-reconnect
```

Auto-reconnects if the service drops. Constructor options: `url`, `onFrame`,
`onHand`, `onStatus`, `reconnectMs`, `interactionBox`.

### Opt-in helpers (borrowed from leapjs)

The raw data is the default; these pure helpers are there when you want them:

```js
import { normalizePoint, handAngles, DEFAULT_INTERACTION_BOX } from "./leap-browser.js";

// mm -> [0,1] within an interaction box (leapjs InteractionBox.normalizePoint).
// y stays UP; unclamped by default. Flip y for screen space.
const n = normalizePoint(hand.palmPosition);            // { x, y, z } in ~[0,1]
const nClamped = normalizePoint(p, DEFAULT_INTERACTION_BOX, { clamp: true });

// Or via the instance, which prefers the frame's own interaction box if present:
const n2 = leap.normalize(hand.palmPosition);

// Euler angles (radians) from palmNormal + direction (leapjs hand.roll/pitch/yaw).
const { roll, pitch, yaw } = handAngles(hand);
```

`normalizePoint` replaces ad-hoc scale factors for mapping hand position to the
screen — `leap-demo.html` uses it for its projection.

## Frame data (raw Leap, millimeters)

`onFrame` receives `{ frameId, timestamp, frameRate, hands }`. Each hand is the
raw Leap object with its fingers grouped in for convenience:

**Hand:** `id`, `type` (`"left"`/`"right"`), `confidence`, `grabStrength`,
`grabAngle`, `pinchStrength`, `pinchDistance`, `palmPosition`, `palmNormal`,
`palmVelocity`, `palmWidth`, `direction`, `wrist`, `elbow`, `armWidth`,
`armBasis`, `timeVisible`, and `fingers[]`.

**Finger** (`fingers`, ordered thumb→pinky): `type`, `extended`, `direction`,
`length`, `width`, joint positions `carpPosition`, `mcpPosition`, `pipPosition`,
`dipPosition`, `btipPosition`/`tipPosition`, and per-bone orientation `bases`.

Positions are `[x, y, z]` in millimeters from the device origin (X = right,
Y = height, Z = toward the user). Orientations (`armBasis`, finger `bases`) are
3×3 rotation matrices.

Exported helpers: `FINGER_NAMES` (`["thumb","index","middle","ring","pinky"]`)
and `FINGER_JOINTS` (`["carpPosition","mcpPosition","pipPosition","dipPosition","btipPosition"]`,
base→tip) for iterating/drawing, plus `normalizePoint`, `handAngles`, and
`DEFAULT_INTERACTION_BOX` (see Usage).

> Note: the legacy stream's `confidence` is unreliable (often `0.0` even with a
> clear hand) — do **not** filter on it.

## Files

| File | Purpose |
|---|---|
| `leap-browser.js` | The package: connects to `:6437`, parses frames, emits raw Leap data. Auto-reconnects. |
| `leap-demo.html` | Canvas visualizer (draws from Leap's native joints) to verify tracking. |
| `package.json` | Standalone ES-module package metadata. |

Sensor placement assumed: **flat on the desk, facing up**.
