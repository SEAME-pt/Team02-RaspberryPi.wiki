# Welcome to the *RaspberryPi* Wiki! 🖥️

The **RaspberryPi module** implements the instrument cluster and human-machine interface (HMI). It communicates with the vehicle control system to display critical driving information in real time.

---

## Documentation Pages

* [**[UI Overview](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – General layout of the dashboard.
* [**[Communication Layer](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Zenoh messaging and data received from JetsonNano.
* [**[Display Features](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Speedometer, warning lights, lane indicators, etc.
* [**[System Setup](https://chatgpt.com/c/689f0881-c0ac-8325-a5c9-20bb8c9a48b2#)**](#) – Installation guide, dependencies, and configuration.

---

## Technical Highlights

* **Language / Frameworks**: C++ with Qt/QML.
* **Platform**: Raspberry Pi 4, optimized for real-time updates.
* **UI Features**:

  * Speed and RPM indicators.
  * Lane position and alerts.
  * Traffic light / sign notifications.

---

## Repo Structure

```
RaspberryPi/
├── src/                # UI logic
├── qml/                # Qt/QML interface files
├── comms/              # Zenoh client, message parsing
└── assets/             # Icons, images, UI resources
```
