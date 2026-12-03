# Christmas Challenge Spinner 🎄

A big-screen challenge randomizer for the **Brar Mortgages Partner Appreciation Christmas Party**.
It's built for a projector and a wireless presentation clicker, and runs **100% offline**: no internet, no install, no server.

---

## 1. How to open and run it

1. Copy the whole `christmas-spinner` folder to the show laptop. Keep `index.html` and the `assets` folder together.
2. Double-click **`index.html`**. It should open in **Google Chrome**. If another browser opens, right-click → *Open with* → Chrome.
3. A branded screen says **"Press any key to begin"**. Press any key (or click). Browsers block sound until the first key press, and this step unlocks it. You'll hear a short sparkle chime, which confirms that sound works.
4. Press **F** for fullscreen. You're on the start screen with soft background music.

**Pre-show checklist:** connect the laptop to the PA, do one test spin, reset with **Shift + 0 → Enter**, set the volume with ↑/↓, and turn off sleep, screensaver and notifications.

Progress is saved automatically. If the page is refreshed or closed by accident, re-open it, press any key, and the used challenges are still crossed off.

---

## 2. Controls cheat sheet

> A **one-page printable version** is in **`HOST-CHEATSHEET.html`**. Open it in Chrome and press Ctrl+P (fits on A4 or Letter).

| Key | Clicker button | Action |
|---|---|---|
| **SPACE**, **→**, **Page Down** (or Enter) | Next | Spin. On a challenge screen, returns to the spin screen. |
| **T** | – | Start/restart the timer ("ready… GO!", then countdown). Only for timed challenges. |
| **R** | – | Re-spin: put the current challenge back in the pool and spin again (lands on a different one). |
| **←**, **Page Up** | Back | Go back to the previous screen (e.g. show the last challenge again). |
| **M** | – | Mute / unmute everything (speaker icon top-right). |
| **↑ / ↓** | – | Master volume up/down (on-screen indicator). |
| **F** | – | Toggle fullscreen. |
| **Shift + 0** | – | Full reset. Shows an on-screen confirmation: press Shift + 0 again or Enter to confirm, any other key cancels. |

- A small controls hint bar appears at the bottom when you press a key or move the mouse, and fades after 4 seconds.
- The mouse cursor hides after 2 seconds without movement.
- Keys are ignored during the ~4-second spin, so double-clicks on the clicker can't skip anything.
- Timed challenges: #1 Breaking News (1 min), #2 Movie Dialogue (1 min), #3 Human Statue (2 min), #4 Secret Talent (1 min), #5 Rock Paper Scissors (2 min), #6 Christmas Advertisement (2 min), #7 Auctioneer (2 min), #8 Red Challenge (1 min), #9 Colour Match Dance (1 min), #11 Prime Minister (30 s), #12 Mortgage Challenge (30 s). #10 Guess the Movie has no timer.. The timer never starts by itself. Press **T** when the guest is ready. The ring turns red, with accelerating clock ticks, in the last 5 seconds, then the buzzer sounds.

---

## 3. Sounds

All sounds are **original and generated live in the browser** (Web Audio API), so they work offline and are synchronised to the animation. For example, the drumroll is generated to last exactly as long as the spin, the wheel clicks are timed to each item passing the pointer, and the cymbal/fanfare hits the instant the reel stops. No copyrighted music is used: the background music is an original music-box carol.

For previewing, every built-in sound has also been exported to **`assets/sounds/`**:

| File | When it plays |
|---|---|
| `music.wav` | Background music loop on the start screen (fades out during spin/reveal/timer, back in on the start screen) |
| `whoosh.wav` | Spin starts |
| `drumroll.wav` | Builds during the spin (generated to match `spinSeconds`) |
| `tick.wav` | One wheel click (plays each time an item passes the pointer, slowing with the reel) |
| `reveal.wav` | Cymbal crash + "ta-da" brass fanfare + sparkle chime |
| `timerStart.wav` | "Ready – GO!" bell when you press T |
| `clockTick.wav` | One clock tick (last 5 seconds, getting faster) |
| `buzzer.wav` | Timer hits zero |
| `respin.wav` | Re-spin (R): rewind + "woop" |
| `endScreen.wav` | Finale fanfare + sleigh bells + applause |
| `reset.wav` | Full-reset sleigh-bell jingle |

**To swap a sound for your own file:**
1. Put your file (`.mp3`, `.wav` or `.ogg`) in `assets/sounds/`.
2. In `index.html`, find `soundFiles:` in the config block at the top and set the path, e.g.
   ```js
   reveal: "assets/sounds/my-tada.mp3",
   ```
3. Leave a sound as `""` to keep the built-in one.

Notes: a replacement `drumroll` should last about `spinSeconds` (4.4 s by default). A replacement `music` file is looped automatically. Custom files play slightly less tightly synced than the built-in sounds, because browsers add a few milliseconds of delay when playing audio files.

**Volume levels** (config): `masterVolume` (default 0.85, also adjustable live with ↑/↓), `musicVolume` (0.30, kept quieter) and `sfxVolume` (1.0).

---

## 4. Reusing it for another client or event

Everything client-specific is in **one clearly marked `CONFIG` block at the very top of `index.html`**. Open the file in any text editor (Notepad, TextEdit, VS Code), edit only that block, and save.

### Challenges
```js
challenges: [
  { icon: "📰", title: "Breaking News", description: "Announce live breaking news that ..." },
  { icon: "🎩", title: "Secret Talent", description: "Reveal a hidden talent in 30 seconds.", timer: 30 },
  ...
]
```
- `icon`: any emoji (a full colour-emoji font is bundled, so it looks the same on every laptop).
- `timer`: seconds. Leave it out for no timer.
- The challenge number is its position in the list. Any number of challenges works; the tracker adapts.
- Use `“`/`”` or plain quotes inside descriptions; plain `"` must be written as `\"`.
- Editing the list automatically starts a fresh game (saved progress belongs to the old list).

### Logos
- Put the new files in `assets/logos/` and update `clientLogo` / `creatorLogo`.
- `clientLogoBadge` / `creatorLogoBadge`: set to `true` if the logo has a non-transparent background or dark text that won't show on the dark-green background. It's then placed on a clean white rounded badge. Use `false` for round or badge-style logos like the Brar one, which get a gold ring instead.
- Square or round PNGs with transparency work best for the client logo.

### Text
`clientName`, `eventName`, `screenTitle`, `endTitle`, `endMessage`, `creatorText`.
In `screenTitle`, the part before " – " is automatically shown in gold.

### Colours
```js
colors: { red, redDark, green, greenDark, gold, goldDeep, cream, ink, alert }
```
Keep backgrounds dark (`greenDark`) and text bright (`gold`, white) for projector contrast. `cream` and `ink` are the challenge card and its text.

### Spin length
`spinSeconds` (3–5). The drumroll and clicks re-time themselves automatically.

---

## 5. Technical notes

- Plain HTML/CSS/JS in a single `index.html`, with fonts, logos and sounds in `/assets`. No CDNs or web requests; it works from a USB stick with Wi-Fi off.
- Designed on a 1920×1080 stage that scales to any screen. Other aspect ratios are letterboxed, never cropped. Challenge title ≈ 8% and description ≈ 5% of screen height.
- Fonts (SIL Open Font License): Playfair Display (headings), Montserrat (challenge text), Noto Color Emoji (icons). See `assets/fonts/FONTS-LICENSE.txt`.
- Progress, volume and mute are saved in the browser's localStorage. If storage is blocked, the app still works; it just won't remember progress after a refresh.
- Tested in Chromium: every key, the no-repeat logic, re-spin, all three timers, mute/volume, the end screen, reset, refresh-recovery and fullscreen.
