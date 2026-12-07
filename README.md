<p align="center">
  <img src="assets/icon.png" alt="SteadyDim" width="132" />
</p>

<h1 align="center">SteadyDim</h1>

<p align="center"><b>Flicker-free dimming for the OLED MacBook Pro.</b></p>

SteadyDim is a small macOS menu bar app that removes PWM flicker on the PROLED (tandem OLED) MacBook Pro. It keeps the panel at 100% hardware brightness, where it runs steady, and dims the picture in software instead.

## The problem

The tandem OLED display in the latest MacBook Pro dims using pulse width modulation (PWM). Below 100% brightness the panel pulses its own light at about 240 Hz with a deep modulation (independent measurements put it near 56%). A low frequency and a large swing is the combination that triggers eye strain, headaches and fatigue for people sensitive to flicker, even when no flicker is consciously visible. At 100% brightness the panel runs steady, with no pulsing.

## How it works

SteadyDim pins the hardware brightness at 100%, the one setting where the panel does not pulse, and dims what you see with a black, click-through overlay on top of the screen. You get a darker image while the panel keeps running in its steady state, so the PWM never comes back. The brightness keys still work; they move the software dimming instead of the panel.

Nothing is written to the display hardware and nothing is permanent. Pause or quit the app, or restart the Mac, and everything returns to stock.

## Mesh Dimming (experimental)

New in 1.1.0. Normal dimming darkens every pixel. Mesh Dimming switches a share of the pixels fully off in a fine pattern and leaves the rest at full strength, so the pixels that stay lit keep being driven hard. Your eye blends the pattern into a dimmer picture.

Turn it on with the MESH DIMMING checkbox in the menu bar panel; the "?" next to it explains the method. It applies to the built-in display at its default resolution, and the pattern moves by one pixel every minute so all pixels share the work.

It is an experiment. The idea comes from camera tests, not a lab measurement, and whether it lowers the flicker that reaches your eyes has not been measured yet. Text loses some sharpness, most at low brightness, and it works best with light themes.

## Features

- Menu bar app with a circular brightness dial
- Brightness keys drive the software dimming, hardware stays at 100%
- Mesh Dimming, an experimental mode that dims with a fine pixel pattern
- Optional toggle to disable temporal dithering
- Built-in Help panel explaining the fix
- Launch at login
- No sudo, no kernel extensions, nothing persistent

## Requirements

- An Apple Silicon MacBook Pro with the PROLED (tandem OLED) display
- Xcode command line tools, for building
- It also runs on other Macs if a different display bothers you, though most non-OLED panels pulse far less, or not at all

## Build and install

```
git clone https://github.com/pjc-dev/steadydim.git
cd steadydim/app
bash build.sh
```

`build.sh` compiles the app, signs it ad-hoc, installs it to `/Applications` and launches it. It also resets the Accessibility permission for the app so macOS re-prompts you. Grant Accessibility so SteadyDim can read the brightness keys.

### Just want the app

Grab the `.dmg` from the [latest release](https://github.com/pjc-dev/steadydim/releases/latest), drag SteadyDim to Applications, and open it. Because it is not notarized, the first launch is blocked: open System Settings, go to Privacy and Security, scroll down and click "Open Anyway". Then grant Accessibility when asked.

## Usage

Open SteadyDim from the menu bar. Drag the ring or use the brightness keys to dim. The badge reads ACTIVE while it is running. Pause hands the display back to stock; Quit restores everything.

## Safety

SteadyDim uses only public macOS APIs. It holds hardware brightness at its maximum and dims the picture, which puts less total light through the panel than normal bright use, so there is no added wear. It does not modify firmware or driver state, and it writes nothing persistent.

## Notes and caveats

- Because the overlay sits on top of the screen, screenshots and screen recordings capture it as a darkened layer.
- Mesh Dimming needs the built-in display at its default resolution. At a scaled resolution the app falls back to normal dimming.
- The published flicker measurements were taken on the 14-inch model. The 16-inch panel has not been formally measured, though owners report the same symptoms.

## Credits

Built for the PWM-sensitivity community. Inspired by projects like Stillcolor. PWM measurements referenced from Notebookcheck.

## License

MIT. See [LICENSE](LICENSE).
