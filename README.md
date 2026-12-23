# ATS-Mini-V4-Paper-EInk
• Custom E-Ink Paper Firmware for ATS-Mini V4 (ESP32-S3 + SI4732): 30 kHz - 108 MHz, EIBI-500 + 500 User Slots, 0.1 dB RF Radar, 7 Themes, Attenuator/MAX+90
# ATS-Mini V4 — Paper E-Ink & RF Lab Firmware (`UA1222SWL`)

Custom open-source firmware featuring a unique **E-Ink Paper Display Simulation** and extended RF capabilities for the **ATS-Mini V4** pocket receiver (**ESP32-S3 + SI4732 + ST7789 320×170**).

- **Developer:** Artem Alekseev (born 2014)
- **Callsign / QTH:** `UA1222SWL` // `KO59` (Saint Petersburg, Russia)

---

## Key Features

- **E-Ink Paper UI Simulation:** High-contrast paper-like rendering with configurable waveform full-screen refresh flashes (`1s` – `10m` or `OFF`) and optional **E-Ink Ghosting Trails**.
- **7 Built-in UI Themes:** `E-INK PAPER`, `E-INK DARK`, `DEFAULT`, `FOREST`, `CYBERPUNK`, `NEON`, and `AMBER-CRT`.
- **Continuous Coverage (`30 kHz – 108 MHz`):** Seamless tuning across `LW`, `MW`, full `SW`, `CB`, `OIRT`, `FM (64–108 MHz)`, and `VHF-TV (30–66 MHz)` with simulated analog TV static snow.
- **1,000-Channel Memory Bank (`CH-0001` – `CH-1000`):**
  - `CH-0001` – `CH-0500`: Preloaded real-world LW/MW/SW/utility frequencies from the **EIBI** database (SW/MW/LW only, no FM).
  - `CH-0501` – `CH-1000`: 500 empty user slots stored in ESP32-S3 NVS flash (short click to load, long hold to overwrite/save current frequency and mode).
- **Anti-Radar / RF Peak Detector (`RDR`):** High-speed field-strength delta meter with **`0.1 dB` resolution** (`-0.1 dB` to `+35.0 dB`), `PEAK` hold indicator, and one-click reset.
- **Full SI4732 Front-End & IF Control:**
  - Hardware Attenuator & IF Gain modes: `AUTO`, `MAX+90`, `ATT-6`, `ATT-12`, `ATT-18`, `ATT-26`.
  - Antenna Impedance Matching selector: `AUTO`, `50R-SW`, `75R-FM`, `HiZ-10k`.
  - Full IF filter bandwidth selection + `20.0M` span mode and live `1s RSSI LOG` chart.
- **FM RDS Decoder (`PS` + `RT`)** & **`About & Experimental Lab`:** Built-in QR operator card and live toggles for `Turbo DX Gain`, `Raw FM Audio (0-DeEmphasis)`, `Force FM Stereo Blend`, and `E-Ink Ghosting Trails`.

---

## Quick Flashing (Pre-built Binary)

1. Download **`ATS-Mini-EInk-FULL-0x0.bin`** from the **[Releases](../../releases)** page.
2. Open **[ESP Web Tool (espressif.github.io/esptool-js)](https://github.io "ESP Web Tool")** in Chrome or Edge.
3. Connect your **ATS-Mini V4** via USB-C and click **Connect**.
4. Set flash address to **`0x0`**, select **`ATS-Mini-EInk-FULL-0x0.bin`**, and click **Program**.
