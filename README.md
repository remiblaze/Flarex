# Flarex: Stereo Imaging & Width

![Flarex free stereo imaging & width plugin UI](https://raw.githubusercontent.com/RemiBlaze/Flarex/main/flarex-ui-screenshot.png)

**Widen, narrow, and mono-check your mix, with a live vectorscope watching your back.**

Flarex is a mid/side stereo imaging tool. Push width from full mono up to 200% with mono-compatible all-pass widening, keep the low end tight with a Linkwitz-Riley bass-mono crossover, and read your stereo picture in real time on the built-in vectorscope and correlation meter.

**macOS** (Apple Silicon and Intel): AU, VST3, CLAP, AAX, Standalone. Signed and notarized by Apple.

**Windows** 10 and 11, 64-bit: VST3, CLAP, Standalone. Authenticode signed.

AAX ships on macOS only.

---

## 🚀 Download & Install

Go to the [latest release](https://github.com/RemiBlaze/Flarex/releases/latest) and pick your platform.

**macOS**
1. Download **`Flarex_Installer.pkg`**.
2. Double-click it and follow the installer. It is signed and notarized by Apple, so it installs cleanly with no security warnings.
3. Restart your DAW and rescan plug-ins. Flarex appears under **Remi Blaze**.

**Windows 10 and 11, 64-bit**
1. Download **`Flarex_Installer.exe`**.
2. Run it and follow the installer. It is Authenticode signed.
3. Restart your DAW and rescan plug-ins. Flarex appears under **Remi Blaze**.

No dongle and no extra account on either platform.

Full guide: **[remiblaze.com/support](https://remiblaze.com/support/)**.

---

## 🎛️ Features
- **Width** (0–200%): 0% collapses to mono, 100% is unity passthrough, and 100–200% widens using mono-compatible all-pass decorrelation.
- **Mid Gain** (±12 dB): boost or cut the center of the stereo field.
- **Side Gain** (±12 dB): boost or cut the stereo (side) content independently.
- **Bass Mono**: a Linkwitz-Riley crossover mono-izes everything below an adjustable frequency (20–500 Hz) to keep the low end tight and centered.
- **Mono Check**: collapse to mono for compatibility checks without changing your printed output.
- **Output** (-24 to +6 dB): level trim for honest A/B comparison.
- **Bypass**: click-free A/B via a crossfaded bypass.
- **Live Vectorscope**: real-time XY display with a "Cloud Density" heatmap showing where your energy sits in the stereo field.
- **Correlation Meter**: phase-correlation readout from -1 to +1 with a MONO SAFE / CAUTION / RISK indicator.
- **SNAP**: freeze a ghost snapshot of the current stereo image and correlation to compare against as you tweak.
- **A/B**: store and recall two full parameter states.
- **Randomize**: instantly roll a new set of imaging settings.
- **11 Factory Presets** plus user preset **save / load** to disk.

---

## 🔬 Under the Hood
- **Power-constant M/S width**: the 0–100% range uses a cos/sin law so perceived loudness stays stable as you narrow or widen.
- **Mono-compatible widening**: above 100%, six-stage all-pass decorrelation adds width that survives a mono fold-down.
- **Bass Mono crossover**: a 2nd-order Linkwitz-Riley split keeps low frequencies mono while the rest of the spectrum stays wide.
- **Phase-Lock Sentinel**: automatically eases width back when correlation drops into risky territory, protecting mono compatibility on the fly.
- **Click-free everywhere**: smoothed parameters and crossfaded toggles (bass mono, mono check, bypass, preset changes) mean no zipper noise or pops.

---

## 💻 System Requirements

**macOS**
- macOS 15.0 or later
- Apple Silicon or Intel Mac (Universal Binary)
- An AU, VST3, CLAP or AAX host

**Windows**
- Windows 10 or Windows 11, 64-bit
- A VST3 or CLAP host

---

## 🎚️ Factory Presets (11)

| Preset | Best For |
|--------|----------|
| Init | Neutral starting point |
| Mono | Full mono collapse |
| Subtle Wide | Gentle stereo enhancement |
| Wide | Noticeable widening |
| Extra Wide | Maximum 200% width |
| Narrow Focus | Tightening a busy image |
| Wide Pads | Lush, wide synth and pad beds |
| Bass Mono Only | Center the lows, leave width untouched |
| Mid Boost | Push the center forward |
| Side Boost | Emphasize the stereo sides |
| Remi Blaze Width | Signature imaging setting |

---

## 🐛 Bugs & Issues
Found a UI glitch, resize bug, or DAW-specific quirk? Open an issue on the **[Issues](https://github.com/RemiBlaze/Flarex/issues)** tab with your macOS or Windows version, DAW + version, and steps to reproduce.

---

## 📄 License & Credits
- **Plugin page:** [remiblaze.com/plugins/flarex/](https://remiblaze.com/plugins/flarex/).
- **Developer:** [Remi Blaze](https://remiblaze.com).
- **Framework:** [JUCE](https://juce.com).
- **License:** free under a proprietary [Freeware License](LICENSE) (see also our [terms](https://remiblaze.com/terms/)). Reverse-engineering, repackaging, binary redistribution, or reselling the compiled installer is strictly prohibited.

---

## Trademarks

All product names, company names, and logos mentioned herein are trademarks or registered trademarks of their respective owners. Any such references are used for descriptive or compatibility purposes only and do not imply affiliation with, endorsement by, or sponsorship from their owners.

VST is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.

Apple, macOS, Audio Units (AU), and Apple Silicon are trademarks of Apple Inc., registered in the U.S. and other countries.

AAX, Avid, and Pro Tools are trademarks or registered trademarks of Avid Technology, Inc. in the U.S. and other countries.

Microsoft and Windows are trademarks of the Microsoft group of companies.
