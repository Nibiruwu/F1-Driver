# Furycube F1 WebHID Configurator

A clean-room, single-file WebHID configurator for the **Furycube F1 / F1 Phantom** mouse (2.4G wireless `0x1D57:0xFA60` and wired USB `0x1D57:0x22C2`).
This driver was created because the official Web Driver does not have the 0ms debounce.

Access it at **https://nibiruwu.github.io/F1-Driver/**

## Features
- **Live Battery Percentage**: Displays real-time battery level and charging/full state via HID Input Report `0x03` (`usagePage 0x000A` / control interface).
- **Key Debounce Delay**: `0ms`, `2ms`, `4ms`–`20ms` with automatic read-back verification from the mouse.
- **Level 2 Sleep Time (Deep Sleep)**: `Disable` (configurable test byte defaulting to `0xFF`, plus `0xFE`, `0x00`, or any custom `0`–`255` byte), `1min`–`60min`, and `4h 15m (Max)` (`255` / `0xFF`, the 8-bit hardware max).
- **Level 1 Sleep Time**: `Disable` (configurable test byte defaulting to `0xFF`, plus `0xFE`, `0x00`, or any custom `0`–`255` byte in 15-second units), `15s`–`60min`, and `1h 3m 45s (Max)` (`255` / `0xFF`, the 8-bit hardware max).
- **Polling Rate**: `125Hz`, `250Hz`, `500Hz`, `1000Hz`.
- **DPI Settings**: 1–6 configurable DPI stages (`100`–`32,000` DPI, step 50), active stage selection, and quick presets (`400`–`3200`).
- **Sensor Parameters**: Line Straightening (Angle Snapping) and Ripple Correction.
- **Zero dependencies / zero proprietary assets**: single standalone `index.html`, MIT licensed.

## Host on GitHub Pages (Free HTTPS)
WebHID requires HTTPS (or `http://localhost`). To publish your own URL:
1. Create a new GitHub repository and push the contents of this folder (`index.html`, `README.md`, `LICENSE`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, and click **Save**.
4. Open your `https://<username>.github.io/<repo>/` URL in **Google Chrome** or **Microsoft Edge**.

## Run Locally
Because WebHID is restricted on `file://`, serve the folder over `localhost`:

```powershell
# Python 3
python -m http.server 8080

# or Node.js
npx serve .
```

Then open `http://localhost:8080` in Chrome or Edge and click **Connect Mouse**.

> Note: Connect via the **2.4G wireless receiver** or **USB cable** (Bluetooth mode is not exposed over WebHID).
