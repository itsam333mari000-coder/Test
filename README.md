# AudiBoost — Audi A5 B8 CDNC Stage 2 prototype

This is an **Android Studio source project**, not a compiled APK. It is an early prototype scaffold.

## Target vehicle
- 2010 Audi A5 B8
- 2.0 TFSI CDNC
- Stage 2 calibration

## Current prototype
- Audi-inspired dark/red dashboard layout
- Android Carista-oriented Bluetooth Classic SPP bonded-device picker and ELM327 initialisation
- Basic generic OBD-II polling for RPM (010C), speed (010D), coolant (0105), manifold absolute pressure (010B), and barometric pressure (0133)
- Turbo airflow indicator uses standard OBD-II MAF PID 0110: (256*A+B)/100 = g/s. This is a real air-mass-flow measurement and a useful indication of turbo/engine airflow response, but it is NOT boost pressure and must not be displayed in bar/PSI.
- Oil temperature, oil pressure, horsepower and torque are deliberately not fabricated

## Important hardware limitation
This project now targets the standard Carista OBD Reader Android ELM327-compatible Bluetooth connection using Bluetooth Classic SPP/RFCOMM and an ELM327 initialisation sequence. Carista states its OBD scanners are compatible with Android ELM327 apps. The app expects the adapter to be visible as a bonded Android Bluetooth device; if it is not, pair it in Android Bluetooth settings if the device offers pairing. This is a protocol-level target, not a completed physical-device validation. Confirm operation with the exact reader firmware and Android phone.

## Audi-specific development still required
1. Identify the exact ECU software/calibration ID and supported measuring values.
2. Implement a tested Audi/VAG enhanced-data transport (often requires manufacturer-specific diagnostics; generic OBD-II PIDs are insufficient).
3. Verify whether oil temperature is exposed by the ECU.
4. Do not claim live oil pressure unless a real ECU value or added pressure sensor is available.
5. Horsepower/torque require a documented estimate model and vehicle inputs, or an external dyno/measurement source. Stage 2 does not define a single output figure.
6. Add robust Bluetooth LE support, reconnection, adapter protocol negotiation, logging, unit preferences, and error handling.
7. Test safely while stationary first; do not operate the phone while driving.

## Android Auto
The standard Android Auto platform does not permit arbitrary live performance gauge dashboards as a supported driving app category. This project therefore does not declare Android Auto support. A phone dashboard is supported by design; a compatible aftermarket Android head unit can potentially run the full app locally, subject to its Android version and hardware.

## Build
1. Install Android Studio with Android SDK Platform 35 and a compatible JDK (17).
2. Open this folder as an existing Gradle project.
3. Let Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).

The generated debug APK will be under `app/build/outputs/apk/debug/` after a successful local build.

## Status
Prototype 0.2 (Carista ELM327 connection target). Not road-validated, not dyno-validated, and not suitable as a safety-critical engine protection instrument.


## Turbo gauge clarification
The supplied Carista screenshots show actual air mass (5 g/s at the captured idle snapshot), but do not show intake manifold pressure or barometric pressure. AudiBoost therefore uses measured MAF airflow as a turbo-response proxy, displayed in g/s. It must not be labelled boost pressure or converted to bar/PSI. Actual boost pressure requires a verified MAP/charge-pressure and ambient-pressure source.


## Cloud APK build
A GitHub Actions workflow is included at `.github/workflows/android-apk.yml`. It installs Gradle 8.9 and Android SDK tools in the cloud, so a Gradle wrapper is not required. After uploading the project to a GitHub repository, push to `main` or manually run **Build AudiBoost APK** from the Actions tab. Download the `AudiBoost-debug-apk` artifact from the completed workflow run.
