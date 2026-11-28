# Scroll Encoder Signal Integrity Diagnostic Tool

A lightweight Python tool designed to analyze the signal integrity and directional stability of mechanical/optical mouse scroll wheel encoders. By capturing low-level OS scroll events, the script plots the actual displacement trajectory and calculates the error rate caused by mechanical wear, contact bounce, or signal chatter.

## Features
- **Event-Triggered Data Acquisition:** Automatically starts recording upon detecting the first scroll event, followed by a fixed 5-second sampling window.
- **Signal Integrity Metrics:** Computes the total **Anomaly Count** and outputs an exact **Anomaly Percentage**.
- **Visualization:** Generates a clean, laboratory-style trajectory plot using Matplotlib, optimized for dark-mode documentation.

## How It Works
This script detects every scroll event that deviates from the expected direction and classifies it as an anomaly. These irregularities appear as upward deviations in the otherwise downward trajectory.

## Libraries & Installation

Download `mouse_scroll_diagnostics.py` and ensure you have Python 3.x installed. Then, install the required packages:

```bash
pip install matplotlib pynput
```

## Usage

1. Run the script:
   ```bash
   python mouse_scroll_diagnostics.py
   ```
2. Wait for the `Scroll DOWN to start the test...` prompt in the terminal.
3. Begin scrolling **DOWN** continuously and at a steady pace.
4. The measurement automatically starts upon detecting the first scroll event and continues for 5 seconds.
5. Once the measurement is complete, a diagnostic chart is automatically generated.

## Sample Output

![Scroll encoder test output](./assets/encoder_test.png)
*Example above shows a failing scroll encoder with a **27.3% anomaly rate** (36 inverse ticks out of 132 total inputs), clearly visible as upward "sawtooth" spikes along the downward trajectory. A lower anomaly percentage indicates greater directional consistency during the test.*