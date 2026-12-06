# OpenEMS Standalone UI Simulator

The **OpenEMS Standalone UI Simulator** is an interactive web-based panel for controlling and simulating energy management scenarios on top of OpenEMS Edge and OpenEMS Backend.

It communicates directly with OpenEMS via standard **WebSocket JSON-RPC 2.0** protocol.

---

## Features

- **Active Power Setpoint Controls ($P$)**: Live slider for charging/discharging (`-10 kW` to `+10 kW`).
- **Reactive Power Setpoint Controls ($Q$)**: Live slider for inductive/capacitive reactive power (`-5 kvar` to `+5 kvar`).
- **Simulated Household Grid Load**: Live slider (`0 W` to `15 kW`).
- **Simulated Solar PV Generation**: Live slider (`0 W` to `15 kW`).
- **Battery State of Charge (SoC)**: Live slider (`0%` to `100%`).
- **Simulation Presets**: One-click scenario triggers (Max Battery Charge, Peak Shaving Test, High Solar Peak, Off-Grid Simulation).
- **Real-Time Telemetry Monitor**: Displays live values for ESS Active/Reactive Power, SoC, Grid Power, and System State.
- **JSON-RPC Protocol Terminal**: Real-time log monitor of sent requests and received WebSocket telemetry.

---

## How to Run

### Option 1: Open Directly in Any Web Browser
Double-click `index.html` or open it directly in Google Chrome, Firefox, Safari, or Edge:

```bash
file:///path/to/openems/tools/ui-simulator/index.html
```

### Option 2: Serve via a Simple HTTP Server
If using Python:
```bash
cd tools/ui-simulator
python3 -m http.server 8090
```
Then navigate to `http://localhost:8090` in your browser.

---

## How to Connect to OpenEMS

1. Ensure **OpenEMS Edge** (or **Backend**) is running:
   ```bash
   java -jar build/openems-edge.jar
   ```
2. Open `tools/ui-simulator/index.html` in your browser.
3. In the top-right header, enter the WebSocket URL:
   - For **OpenEMS Edge**: `ws://localhost:8085` (default)
   - For **OpenEMS Backend**: `ws://localhost:8082`
4. Click **Connect**. The status badge will turn green (`Connected`).
5. Move the setpoint sliders or click preset buttons to simulate active and reactive power setpoints live!
