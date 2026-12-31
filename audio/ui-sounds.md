# UI Audio & Sound Design

Interactive interfaces should **sound as tactile as they look**. Pair jelly animations with subtle, organic UI sounds.

## 1. Sourcing Rule (Real Audio Assets First)

- **Fetch real UI sound files from the internet** and bundle them locally in the project (e.g., `assets/sounds/*.mp3` or `*.wav` / `*.ogg`).
  - Good royalty-free sources: Mixkit UI sounds, Pixabay SFX, Freesound (CC0), Material / Kenney UI packs.
- **NEVER call OS system sounds** (`MessageBeep`, Windows system chime aliases, `SystemSounds.Beep`, default OS alert bells). They sound cheap, jarring, and break the app's atmosphere.
- **Preload audio buffers** on startup/first interaction so playback has zero latency.
- Only fall back to procedural Web Audio synthesis if the environment has no network access to fetch sound files.

## 2. Sound Character

- **Tactile & soft:** Glassy taps, muted wooden/bubble pops, soft marimba/air clicks.
- **Short:** `15ms–80ms` for clicks/toggles; `100ms–180ms` for modals/success chimes.
- **Quiet:** Keep playback volume low (`0.15–0.30` master gain for UI SFX). Sounds should be *felt*, never startling.
- **Micro-variation:** Slightly randomize `playbackRate` (`0.96–1.04`) on repeated clicks so rapid interaction feels organic, not robotic.
- **Forbidden:** Harsh 8-bit beeps, loud mouse-click stock samples, long reverb tails, hover spam on every text link.

## 3. Sound Map (When to Play What)

| Event | File / Character | Notes |
| :--- | :--- | :--- |
| **Button Click / Tap** | `click.mp3` — soft bubble/glass pop | Short, muted, low volume |
| **Toggle ON** | `toggle-on.mp3` — crisp upward pop | Slightly brighter pitch |
| **Toggle OFF** | `toggle-off.mp3` — soft downward pop | Slightly lower pitch |
| **Tab / Pill Switch** | `tab.mp3` — light tactile tick | Very quiet, fast |
| **Modal / Drawer Open** | `open.mp3` — soft airy whoosh-pop | Subtle, <150ms |
| **Success** | `success.mp3` — warm soft chime | Gentle decay |
| **Error / Blocked** | `error.mp3` — muted low thud | Never a harsh buzzer |

## 4. Playback Wrapper (Web / Electron / Tauri)

```ts
class SoundPlayer {
  private cache = new Map<string, HTMLAudioElement>();
  public enabled = true;
  public volume = 0.22;

  preload(sounds: Record<string, string>) {
    for (const [key, url] of Object.entries(sounds)) {
      const audio = new Audio(url);
      audio.preload = "auto";
      this.cache.set(key, audio);
    }
  }

  play(key: string, rateJitter = 0.04) {
    if (!this.enabled) return;
    const base = this.cache.get(key);
    if (!base) return;
    const node = base.cloneNode(true) as HTMLAudioElement;
    node.volume = this.volume;
    node.playbackRate = 1 + (Math.random() * 2 - 1) * rateJitter;
    node.play().catch(() => {});
  }
}

export const sfx = new SoundPlayer();
```

## 5. Native / Desktop / Game UI
- Bundle `.wav`/`.ogg` files in the app's assets folder and play via `miniaudio`, `SDL_mixer`, `NAudio`, or `AVAudioEngine`.
- Always provide a mute toggle in settings.
