# SPIN Tennis

A browser-based 3D tennis game where you can use your phone as a motion-controlled racket. Built with Next.js, React Three Fiber, and PeerJS WebRTC.

**Play live:** [https://tennis-spin.vercel.app](https://tennis-spin.vercel.app)

## Features

- **Phone as a racket:** Pair a phone by scanning the QR code on desktop (`/racket?code=XXXX`). Uses `DeviceMotionEvent` (`rotationRate`) over PeerJS WebRTC with haptic feedback on contact and a screen wake lock.
- **Auto-footwork & swing detection:** Your player moves to the ball automatically. Preparation and grip-adjustment movements between shots are ignored while the ball travels away, and a short input buffer handles swings near the green timing window.
- **Shot variety & stamina:** Play drives, topspin, slices, lobs, and smashes. Each player starts with 2 smash charges; 2 regular returns restore 1 charge.
- **4 AI difficulties:** Rookie, Club, Pro, and Elite, with distinct ball pace, reaction times, and swing windows. Bots can hit long, wide, into the net, and double fault—especially under pressure.
- **Motion practice:** Test swing direction, shot shape, and sensitivity on the **Motion** tab before starting a match.
- **Fallback controls:** Works with swipe controls on phones without motion access, or mouse/touch + `Space` on a single device.
- **Analytics:** Integrated with Vercel Web Analytics.

## How to play

### Using your phone as a racket (recommended)

1. Open [SPIN Tennis](https://tennis-spin.vercel.app) on your laptop or desktop.
2. Select **Use phone as racket** and scan the QR code with your phone (or open `/racket` and enter the 4-character room code).
3. Hold your phone in a neutral ready position, tap **Pair with laptop**, and allow motion access if prompted.
4. Wait for the countdown, then tap or swing to serve.

### Controls

| Input | Action |
|---|---|
| **Phone swing** | Sweep left or right to aim; upward for topspin/lob, downward for slice |
| **Phone swing + tap** | Upgrade a level drive to a smash (before contact) |
| **Phone touch fallback** | Swipe left/right to aim, up for a lob, down for a low shot; swipe sideways then tap for a smash |
| **Mouse / touch (single device)** | Click or tap either side of the court to aim and hit |
| **Keyboard** | Press `Space` to spend a smash charge |
| **Recenter** | Pause and reset your neutral grip position if it drifts |

### Scoring

- Either service box counts on serve; two faults lose the point.
- First to **7 points**, win by **2**.

> **Note:** The 1v1 online tab is currently hidden in the lobby UI (which displays **VS AI** and **Motion**), though direct multiplayer invite links (`/?room=XXXX`) remain supported.

## Local development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle |
| `npm start` | Serve the production build |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm test` | Compile and run the unit/simulation test suite (`tests/tennis.test.ts`) |

## Project structure

```text
src/
  app/
    page.tsx           # Main game view, desktop lobby & match loop
    racket/page.tsx    # Mobile racket controller route
    layout.tsx         # Root layout, metadata, fonts & Vercel Analytics
    globals.css        # Styling
  components/
    arena/             # 3D court, stadium, ball physics visuals & opponent avatar
    Lobby.tsx          # VS AI / Motion lobby and How to play dialog
    MotionPanel.tsx    # Motion calibration & practice panel
    SensitivityControl.tsx
    StaminaBar.tsx
    CameraSelect.tsx
    MatchClock.tsx
  hooks/
    useGyroPaddle.ts   # DeviceMotion / swipe sensor handling
  lib/
    aiBot.ts           # Difficulty tuning, shot selection & unforced errors
    audio.ts           # Web Audio sound effects
    flight.ts          # Ball trajectory & bounce physics
    gameRef.ts         # Shared game state & constants
    peerManager.ts     # PeerJS WebRTC pairing & messaging
    physics.ts         # Court dimensions, timing windows & tempo
    practice.ts        # Motion practice mode helpers
    racket.ts          # Racket orientation helpers
    swing.ts           # Swing detection & shot classification
tests/
  tennis.test.ts       # Physics, AI, stamina & swing-detection tests
```

## Tech stack

- [Next.js 16](https://nextjs.org/) & [React 19](https://react.dev/)
- [Three.js](https://threejs.org/), [React Three Fiber](https://r3f.docs.pmnd.rs/), & [Drei](https://drei.docs.pmnd.rs/)
- [PeerJS](https://peerjs.com/) (WebRTC) & [qrcode.react](https://github.com/zpao/qrcode.react)
- [Lucide React](https://lucide.dev/) & [Vercel Analytics](https://vercel.com/analytics)
