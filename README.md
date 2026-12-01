# Monitor Brightness Plus for Stream Deck

![Monitor Brightness Plus](images/cover.png)

Control the brightness of your external monitors (DDC/CI) and Windows Night Light right from your Stream Deck.

Works on every Stream Deck model with keys. On a Stream Deck +, you can also use the dials and the touch strip.

## Made for the Stream Deck display
- **Smooth animations at 30 fps:** the brightness ring fills up and the number glides to each new value; Night Light fades between on and off.
- **The sun follows the brightness:** its rays grow and the key glows brighter as the monitor gets brighter.
- **Press feedback:** every key press answers with a short ripple, and the touch strip lights up when you press the dial.
- **Touch strip (Stream Deck +):** a brightness slider with the monitor's name, and a Night Light slider that shows the colour you get, from cool daylight to warm orange.
- **Your touch strip background, if you prefer:** make the strip transparent and the slider sits on top of the background you picked in Stream Deck.
- **Prefer the old look?** Set **Style → Classic** and any key or dial looks exactly as it did in version 1.1.

## Brightness on a dial (Stream Deck +)
- **Rotate:** adjust brightness by a configurable step (1–25%)
- **Press or tap:** 100%
- **Hold or long-tap:** 0%

![Brightness on the Stream Deck + dials](images/dial.png)

## Brightness on a key
Choose what each key does:
- **Press: 100% · Hold: 0%**
- **Increase or decrease brightness** (hold the key to keep changing)
- **Set a fixed level**, e.g. 70%
- **Cycle through levels**, e.g. `100, 50, 0`

The key shows the current brightness in a ring around the sun, and its title.

![Brightness keys](images/keys.png)

## Night Light
- **On a key:** toggle, turn on or turn off Windows Night Light. The key shows *ON* with the strength, or *OFF*.
- **On a dial:** rotate to change its strength, press or tap to turn it on or off
- **Schedule:** turn Night Light on and off at set times, e.g. on at 21:00 and off at 07:00. It follows the Windows clock, and you can still switch it by hand in between.

The key and the touch strip show whether Night Light is on, also when it is changed in Windows.

![Night Light on keys and dials](images/night-light.png)

![Night Light schedule](images/schedule.png)

## Several monitors
Set **Monitor #** to control one monitor per key or dial, or `0` to control all DDC/CI monitors together. The touch strip shows which monitor a dial controls.

![Every monitor on its own dial](images/monitors.png)

## Touch strip background
Every dial can use the plugin's own glowing background (default) or be **transparent**, so your own Stream Deck touch strip background shows behind the slider, as in version 1.1. Turn on **Background → Transparent** in the dial's settings. The text gets a soft outline so it stays readable on any picture.

![Transparent touch strip](images/transparent.png)

## Classic style
Used to the look of version 1.1? Set **Style → Classic (version 1.1)** in a key's or dial's settings. Brightness keys go back to the plain logo with the level as the key title, Night Light keys to the plain moon, and dials to Stream Deck's standard layout on your own touch strip background. Everything else works the same. You can choose the style for each key and dial on its own.

![Modern and Classic style side by side](images/classic.png)

## Settings
- **Style:** *Modern* (default) or *Classic (version 1.1)*, the look of earlier versions
- **Title:** the name shown on the key or the touch strip
- **Monitor #:** `0` controls all DDC/CI monitors together; enter `1`, `2`, … to control one monitor. With several monitors, add one action per monitor.
- **Key action**, **Level**, **Levels**, **Show level** (brightness key)
- **Step / Dial step:** percentage per key press or dial click
- **Hold time:** how long to hold before brightness goes to 0%
- **Background → Transparent** (dials): show your Stream Deck touch strip background behind the slider instead of the plugin's own
- **Schedule**, **Turn on at**, **Turn off at** (Night Light, shared by all Night Light keys and dials)

## Setup
1. Turn on **DDC/CI** in your monitor's on-screen menu (often under *Setup*, *System* or *Others*). Many monitors have it on by default.
2. Drag the **Brightness** action onto a key or a dial, pick the monitor, and on a key choose what it does.
3. Optional: drag the **Night Light** action onto a key or a dial. To switch it automatically, turn on **Schedule** in its settings.

If the action shows a warning triangle, the monitor did not answer. Check that DDC/CI is on, connect the monitor directly (some docks and adapters don't pass DDC/CI through), and turn off dynamic contrast, eco or HDR picture modes, which can lock brightness.

If Night Light is also scheduled in Windows Settings, turn that schedule off so the two don't conflict.

> **Note:** a few seconds after the Night Light strength changes, Windows re-applies the display colours once. This can show as a brief flicker. Windows' own Night Light slider does the same, so it is expected.

## Requirements
- Windows 10 / 11, Stream Deck 6.9 or later
- For brightness: an external monitor with DDC/CI enabled. Built-in laptop displays are not supported.
- Night Light needs no administrator rights.

No data leaves your computer.

## Release notes

### 1.2.0
- **New look:** every key and the touch strip are redrawn, with smooth 30 fps animations. The brightness ring fills up and the number glides to each new value, the sun's rays grow with the brightness, and every press answers with a ripple.
- **New touch strip:** a brightness slider with the monitor's name and a glow that follows the brightness. Night Light gets a slider that shows the colour you get, from cool to warm.
- **New Night Light key:** a moon with *ON · strength* or *OFF*, fading between the two.
- **Transparent touch strip, if you prefer:** turn on *Background → Transparent* in a dial's settings to keep your own touch strip background, as in 1.1.
- **Classic style:** prefer the look you are used to? Set *Style → Classic (version 1.1)* on any key or dial to bring back the 1.1 look.
- The key title is now set with **Title** in the action's settings, on keys as well as dials.
- **Fix: Night Light works again on current Windows 11 builds.** It now uses the same Night Light settings as Windows Settings, so a new strength shows right away.

### 1.1.0
- **New: Night Light schedule.** Turn on **Schedule** in the settings of any Night Light key or dial and pick when Night Light turns on and off, for example on at 21:00 and off at 07:00.
- The schedule follows the Windows clock and is shared by all Night Light keys and dials. It keeps running even when no Night Light action is on screen.
- Night Light switches only at the set times, so you can still change it by hand in between.
- A switch missed while the PC was asleep or Stream Deck was closed is applied when it wakes or starts.

### 1.0.0
- First release: monitor brightness on Stream Deck + dials and on keys (press for 100% / hold for 0%, increase, decrease, set a level, cycle through levels), and Windows Night Light on keys and dials.

## Support
Open an issue on this page.

## License
Copyright © 2026 NiQzen. All rights reserved. See [LICENSE](LICENSE).
