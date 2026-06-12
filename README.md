# 🚦 AI-Powered Smart Traffic Management System

An adaptive, intelligent traffic signal optimization platform that leverages **YOLOv8 Computer Vision** and **Fuzzy Logic Control** to minimize intersection congestion. The system dynamically adjusts traffic signal timings in real-time based on live vehicle queue densities, cumulative wait times, and prioritized emergency vehicle preemption.

---

## 🌟 Key Features

*   **📷 YOLOv8 Real-Time Visual Detection:** Processes video feeds to count and categorize vehicles (Cars, Motorcycles, Buses, and Trucks) across four quadrants (North, South, East, West).
*   **🚨 Intelligent Emergency Preemption:** Automatically detects approaching ambulances (via YOLOv8 and red-ratio pixel density triggers), initiating a safe 2-second transition delay followed by a guaranteed 10-second priority green window.
*   **🧠 Fuzzy Logic Signal Controller:** Employs Mamdani fuzzy inference rules mapping current lane densities and wait times to compute optimized green light durations (30s to 120s).
*   **📊 Interactive Streamlit Dashboard:** A live web dashboard updating at 0.2-second intervals that displays:
    *   **Interactive Radar Charts** representing directional queue density.
    *   **Live Lane Timelines** with color-coded signal cards (Green/Red) and wait timers.
    *   **Analytics Charts** detailing average intersection wait times and historical lane densities.
    *   **UI Theme Toggle** for seamless switching between Dark Mode and Light Mode.
*   **🛠️ Hybrid Simulation & Live Mode:** Supports both a mock physics-based traffic generator (sequential lane clearing/queuing) and live webcam/video processing.

---

## 📂 Project Structure

```directory
Traffic signal/
├── controller/
│   └── fuzzy_controller.py      # Fuzzy logic inference engine
├── dashboard/
│   └── dashboard.py             # Streamlit interactive web frontend
├── vision/
│   ├── detector.py              # YOLOv8 vehicle detection & fallback simulator
│   └── yolov8n.pt               # YOLOv8 neural network weights
├── main.py                      # Core orchestration & state-machine loop
├── requirements.txt             # Python project dependencies
├── HOW_TO_DEPLOY.md             # Guide to Streamlit Cloud hosting
└── testing_validation_report.md  # Detailed verification scenarios
