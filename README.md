# ATS-Mini-V4-Paper-EInk
• Custom E-Ink Paper Firmware for ATS-Mini V4 (ESP32-S3 + SI4732): 30 kHz - 108 MHz, EIBI-500 + 500 User Slots, 0.1 dB RF Radar, 7 Themes, Attenuator/MAX+90
# ATS-Mini V4 — Paper E-Ink & RF Lab Firmware (`UA1222SWL`)

Official binary release repository for the custom **Paper E-Ink & RF Lab Firmware** engineered for the **ATS-Mini V4** pocket DSP receiver (**ESP32-S3 + SI4732 + 8-bit Parallel ST7789 320×170**).

- **Author & Developer:** Artem Alekseev (born 2014)
- **Callsign / QTH:** `UA1222SWL` // `KO59` (Saint Petersburg, Russia)
- **Distribution:** Freeware Closed-Source Binary Release (free to download and flash for personal radio hobby use)

---

## 1. Target Hardware & Exact Pinout (`ATS-Mini V4`)

Compiled specifically for the **ATS-Mini V4** hardware revision (compatible with LilyGO T-Display-S3 / ATS-Mini V4 8-bit parallel LCD bus architecture):

| Subsystem | Specification / Exact GPIO Mapping |
| :--- | :--- |
| **Main MCU** | **Espressif ESP32-S3** (Dual-Core Xtensa LX7 @ 240 MHz, 8 MB QIO Flash, 320 KB Internal SRAM, zero PSRAM dependency) |
| **DSP Radio Tuner** | **Silicon Labs SI4732-A10 / SI4735-D60** (`I2C SDA = GPIO 18`, `I2C SCL = GPIO 17` @ 100 kHz, `RESET = GPIO 16`, Analog Audio Out) |
| **Display Panel** | **Sitronix ST7789** (`170 × 320` native portrait rotated to `320 × 170` landscape, `offset_x = 35`, `offset_y = 0`, `invert = true`, 16 MHz write clock) |
| **8-Bit Parallel LCD Bus** | `D0 = GPIO 39`, `D1 = GPIO 40`, `D2 = GPIO 41`, `D3 = GPIO 42`, `D4 = GPIO 45`, `D5 = GPIO 46`, `D6 = GPIO 47`, `D7 = GPIO 48` |
| **LCD Control & Backlight** | `WR = GPIO 8`, `RD = GPIO 9`, `RS (DC) = GPIO 7`, `CS = GPIO 6`, `RST = GPIO 5`, `BL (PWM Ch.7 @ 44.1 kHz) = GPIO 38` |
| **Power & Audio Stage** | `BOARD POWER_ON = GPIO 15` (High-latch), `AMP_EN = GPIO 10`, `HARDWARE MUTE = GPIO 3` (Active-Low) |
| **Rotary Encoder** | `ENC_A = GPIO 2`, `ENC_B = GPIO 1`, `ENC_BTN = GPIO 21` (internal pull-ups, hardware debounce) |
| **Battery Telemetry** | `BAT_ADC = GPIO 4` (12-bit ADC voltage divider calibrated for `3.30 V – 4.18 V` single-cell Li-Ion) |

---

## 2. Controls & User Interface Navigation

| Screen / Mode | Rotate Encoder | Short Click (`ENC_BTN`) | Long Hold (`ENC_BTN`) |
| :--- | :--- | :--- | :--- |
| **Main VFO Screen** | Tune frequency by active step (`100 Hz` – `250 kHz`) | Cycle tuning step (`100Hz / 1k / 5k / 9k` on SW; `50k / 100k / 250k` on FM/TV) | Open / Close **Main Settings Menu** |
| **Anti-Radar (`RDR`)** | Tune RF sensor frequency (`30 – 108 MHz`) | Reset **`PEAK`** hold marker to current delta | Open **Main Settings Menu** |
| **Settings Menu (12 items)** | Scroll up/down through menu items | Execute / cycle selected parameter | Save settings to NVS & exit to VFO |
| **1,000-CH Memory Bank** | Browse channels **`CH-0001` – `CH-1000`** | **Load** selected channel into VFO & exit | **Save/Overwrite** current VFO frequency & mode into selected slot |
| **About & Exp. Lab** | Switch between **QR Operator Card** (`0`) and **Lab Toggles** (`1..4`) | Toggle selected experimental DSP/UI feature ON/OFF | Save & return to Main VFO |

---

## 3. Complete Band Plan & 24 Quick-Jump Presets

The firmware provides **continuous gap-free tuning from `30 kHz` to `108 MHz`**, automatic header band recognition, and 24 one-click presets in **Quick Band Jump**:

| Band Tag | Preset Frequency | Default Mode | Step | Description |
| :--- | :--- | :--- | :--- | :--- |
| `WIRE` / `LW` | `153.00 kHz` | `AM` | `1 kHz` | VLF / Wire / Longwave Broadcast |
| `MW-BC` | `999.00 kHz` | `AM` | `9 kHz` | Mediumwave AM Broadcast (`531–1602 kHz`) |
| `160M` | `1850.00 kHz` | `LSB` | `1 kHz` | 160m Amateur Top Band |
| `80M` | `3650.00 kHz` | `LSB` | `1 kHz` | 80m Amateur Band |
| `70M` | `4300.00 kHz` | `USB` | `1 kHz` | 70m Utility / Fixed-Mobile Band |
| `SW` | `4625.00 kHz` | `USB` | `1 kHz` | UVB-76 / Utility HF |
| `49M-BC` | `6050.00 kHz` | `AM` | `5 kHz` | 49m Shortwave International Broadcast |
| `40M` | `7100.00 kHz` | `LSB` | `1 kHz` | 40m Amateur Band |
| `41M-BC` | `7325.00 kHz` | `AM` | `5 kHz` | 41m Shortwave International Broadcast |
| `31M-BC` | `9550.00 kHz` | `AM` | `5 kHz` | 31m Shortwave International Broadcast |
| `25M-BC` | `11800.00 kHz` | `AM` | `5 kHz` | 25m Shortwave International Broadcast |
| `22M-BC` | `13750.00 kHz` | `AM` | `5 kHz` | 22m Shortwave International Broadcast |
| `20M` | `14150.00 kHz` | `USB` | `1 kHz` | 20m Amateur Worldwide DX Band |
| `19M-BC` | `15300.00 kHz` | `AM` | `5 kHz` | 19m Shortwave International Broadcast |
| `16M-BC` | `17650.00 kHz` | `AM` | `5 kHz` | 16m Shortwave International Broadcast |
| `15M` | `21200.00 kHz` | `USB` | `1 kHz` | 15m Amateur Solar DX Band |
| `13M-BC` | `21630.00 kHz` | `AM` | `5 kHz` | 13m Shortwave International Broadcast |
| `11M-CB` | `27135.00 kHz` | `NFM` | `5 kHz` | 11m Citizens Band (`27 MHz` Truckers / DX) |
| `10M` | `28500.00 kHz` | `USB` | `1 kHz` | 10m Amateur Band |
| `VHF-TV` | `49.75 / 59.25 MHz` | `TV` | `250 kHz` | VHF Low TV Band (`CH-R1` / `CH-R2` with live analog static simulation) |
| `R-BAND` | `69.47 MHz` | `FM` | `50 kHz` | OIRT / R-Band (`65.8 – 74.0 MHz`) |
| `R-RADAR` | `73.50 MHz` | `RDR` | `250 kHz` | High-Speed `0.1 dB` RF Peak Detector |
| `FM-BC` | `99.60 MHz` | `FM` | `100 kHz` | CCIR FM Broadcast (`87.5 – 108.0 MHz`) with live `RDS PS/RT` |

---

## 4. DSP Engine, Memory Architecture & Experimental Lab

- **E-Ink Paper Display Engine (`LovyanGFX` 8-bit Sprite Double-Buffering):**
  - Renders flicker-free `320×170` frames into internal SRAM (`canvas` + `ghostCanvas`) and executes authentic E-Ink full-screen inversion waveforms at user-defined intervals (`1s`, `2s`, `5s`, `10s`, `20s`, `30s`, `1m`, `2m`, `10m`, or `OFF`).
  - **7 Built-in Palettes:** `E-INK PAPER`, `E-INK DARK`, `DEFAULT`, `FOREST`, `CYBERPUNK`, `NEON`, and `AMBER-CRT`.
- **1,000-Channel Hybrid NVS + PROGMEM Memory Bank:**
  - **`CH-0001` – `CH-0500`:** Stored in Flash `PROGMEM` from the **EIBI** schedule (LW/MW/SW broadcast, time signals, VOLMET, weather fax, maritime, and ham DX frequencies — zero FM clutter).
  - **`CH-0501` – `CH-1000`:** 500 non-volatile user slots stored in the `mem1000` NVS namespace (any slot from `0001` to `1000` can also be overwritten by the user via long-press).
  - **Auto-Save VFO State:** Automatically commits last frequency, step, modulation, bandwidth, gain mode, antenna setting, volume, and theme to NVS (`ua1222swl`) 3 seconds after the last user input (`M` indicator in header).
- **SI4732 Front-End & IF Control:**
  - **Attenuator & IF Gain (`ATT / GAIN`):** `AUTO` (85 dB AVC), `MAX+90` (0 dB att + 90 dB max AVC), `ATT-6`, `ATT-12`, `ATT-18`, `ATT-26`.
  - **Antenna Impedance Matching:** `AUTO`, `50R-SW`, `75R-FM`, `HiZ-10k` (controls SI4732 internal antenna tuning varactor).
  - **IF Filter Bandwidths:** Full SSB (`4.0k` down to `0.5k` via loaded SSB patch + sub-kHz BFO), AM (`6.0k` down to `1.0k`), FM (`AUTO`, `110k`, `84k`, `60k`, `40k`), plus wide **`20.0M`** span view and `1s RSSI LOG` history bar graph.
- **Anti-Radar / RF Peak Detector (`RDR`):**
  - Polls RSSI + SNR every `120 ms`, tracks an adaptive moving RF noise baseline, and computes instantaneous field delta to **`0.1 dB` precision** (`-5.0 dB` to `+35.0 dB`) with a peak-hold triangle marker.
- **Experimental Lab (`About` -> Scroll Down):**
  1. `Turbo DX Gain (+12dB)` — boosts AVC ceiling and audio stage gain for weak DX signals.
  2. `Raw FM Audio (0-DeEmphasis)` — disables FM de-emphasis filter for flat wideband audio.
  3. `Force FM Stereo Blend` — forces stereo decoding thresholds down to `0` on weak FM DX signals.
  4. `E-Ink Ghosting Trails` — blends residual previous frame pixels into E-Ink themes.

---

## 5. How to Flash (`ATS-Mini-EInk-FULL-0x0.bin`)

1. Download **`ATS-Mini-EInk-FULL-0x0.bin`** from the **[Releases](../../releases)** page.
2. Open **[ESP Web Tool (espressif.github.io/esptool-js)](https://github.io "ESP Web Tool")** in Google Chrome or Microsoft Edge.
3. Connect your **ATS-Mini V4** via USB-C and click **Connect**.
4. Set flash offset address to **`0x0`**, select **`ATS-Mini-EInk-FULL-0x0.bin`**, and click **Program**.
5. Reset or power-cycle the receiver.
