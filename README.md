# AETHER

Static web remote for an ESP32-controlled Voltas AC.

- `index.html` — internet remote over HiveMQ Cloud / secure WebSockets
- `ble.html` — local Web Bluetooth fallback
- `mqtt.min.js` — vendored MQTT.js browser bundle
- `.nojekyll` — publish files directly on GitHub Pages

No Wi-Fi password or ESP32 MQTT password belongs in this repository.
The web MQTT password is entered at runtime and stored only in the browser when requested.
