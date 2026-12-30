# UI Audio & Sound Design

Interactive interfaces should **sound as tactile as they look**. Pair jelly animations with subtle, organic UI sounds.

## 1. Sound Character

- **Tactile & soft:** Glassy taps, muted wooden/bubble pops, soft marimba/sine thuds.
- **Short:** `15ms–80ms` for clicks/toggles; `100ms–180ms` for modals/success chimes.
- **Quiet:** Keep gain low (`0.06–0.18`). Sounds should be *felt* subconsciously, never startling.
- **Micro-variation:** Randomize pitch by `±3–5%` on repeated clicks so rapid interaction feels organic, not robotic.
- **Forbidden:** Harsh square-wave 8-bit beeps, loud mouse-click stock samples, long reverb tails, annoying hover spam on every text link.

## 2. Sound Map (When to Play What)

| Event | Sound Character | Pitch / Envelope |
| :--- | :--- | :--- |
| **Button Click / Tap** | Soft bubble/glass pop | Short sine/triangle pitch drop (`520Hz -> 240Hz`, 35ms) |
| **Toggle ON** | Crisp upward pop | Rising pitch (`340Hz -> 580Hz`, 45ms) |
| **Toggle OFF** | Soft downward pop | Falling pitch (`480Hz -> 260Hz`, 45ms) |
| **Tab / Pill Switch** | Light tactile tick | High soft tap (`680Hz -> 420Hz`, 25ms, very low gain) |
| **Modal / Drawer Open** | Soft airy swell-pop | Gentle low-to-mid sine (`220Hz -> 400Hz`, 90ms) |
| **Hover (Key Controls Only)** | Barely audible micro-tick | Ultra-quiet (`gain: 0.025`, 12ms) — only on primary buttons/nav |
| **Success** | Warm two-note chime | Soft fifth interval (`523Hz` then `659Hz`, gentle decay) |
| **Error / Blocked** | Muted low thud | Low dampened bump (`160Hz -> 95Hz`, 70ms) |

## 3. Zero-Dependency Web Audio Engine (Drop-In)

Use this procedural synth in Web / Electron / Tauri apps so UI sounds work immediately without external `.mp3`/`.wav` assets. Always initialize/resume `AudioContext` on first user gesture and provide a mute toggle in settings.

```ts
class UISound {
  private ctx: AudioContext | null = null;
  public enabled = true;

  private init() {
    if (!this.enabled) return null;
    if (!this.ctx) this.ctx = new AudioContext();
    if (this.ctx.state === "suspended") this.ctx.resume();
    return this.ctx;
  }

  private jitter(base: number, pct = 0.04) {
    return base * (1 + (Math.random() * 2 - 1) * pct);
  }

  private pop(fStart: number, fEnd: number, dur = 0.04, gainVal = 0.12) {
    const ctx = this.init();
    if (!ctx) return;
    const now = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = "sine";
    osc.frequency.setValueAtTime(this.jitter(fStart), now);
    osc.frequency.exponentialRampToValueAtTime(this.jitter(fEnd), now + dur);
    gain.gain.setValueAtTime(0.001, now);
    gain.gain.linearRampToValueAtTime(gainVal, now + 0.005);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + dur);
    osc.connect(gain).connect(ctx.destination);
    osc.start(now);
    osc.stop(now + dur + 0.01);
  }

  click()     { this.pop(520, 240, 0.038, 0.12); }
  toggleOn()  { this.pop(340, 580, 0.045, 0.11); }
  toggleOff() { this.pop(480, 260, 0.045, 0.10); }
  tab()       { this.pop(660, 420, 0.025, 0.07); }
  hover()     { this.pop(740, 620, 0.014, 0.025); }
  open()      { this.pop(240, 440, 0.085, 0.09); }
  error()     { this.pop(160, 95,  0.075, 0.13); }
}

export const uiSound = new UISound();
```

## 4. Native / Desktop / Game UI
- Use the same envelope & pitch principles via `miniaudio`, `SDL_mixer`, `NAudio`, or `AVAudioEngine`.
- Keep UI SFX on a dedicated channel with independent volume control.
