# 📂 Project Files & Objectives

## 1. ui.py
### Objective
- **Process Management**: Automatically launch and manage subprocesses (Capture, Preprocessor, Detector) to ensure seamless system operation using `subprocess`.
- **User Interaction**: Provide a CLI-based interface for the user to monitor network status and interact with the system.
- **Alert System**: Receive final detection results from **Port 5003** and provide immediate security advice based on the risk level (NORMAL / SUSPICIOUS / HIGH).

## 2. PacketCapture.py
### Objective
- **Traffic Sniffing**: Capture real-time TCP/UDP traffic using `pyshark` and extract key network metrics.
- **Context Extraction**: Retrieve Wi-Fi metadata (RSSI, BSSID, SSID) via OS-native commands (`nmcli` for Linux / `netsh` for Windows).
- **Data Streaming**: Serialize network info into JSON format and stream it packet-by-packet via UDP socket to **Port 5001**.

## 3. Preprocessor.py (extract.py)
### Objective
- **Feature Engineering**: Filter raw data from **Port 5001** and extract meaningful features such as RSSI, RTT, and Protocol for analysis.
- **BSSID Tracking**: Compare the current BSSID against a local database (`SSID.json`). If a new BSSID is detected for a known SSID, it triggers the `new_BSSID` flag.
- **Data Standardization**: Refine data into a format suitable for the detection engine and forward it to **Port 5002**.

## 4. AnomalyDetector.py
### Objective
- **Baseline Calibration**: Automatically learn the statistical baseline (mean, std) of the surrounding Wi-Fi environment during the initial 10-second learning phase.
- **Hybrid Detection**:
    - **Rule-based Scoring**: Assign penalty scores to packets showing sudden RSSI jumps, RTT delays, or BSSID changes.
    - **ML-based Analysis**: Utilize an `Isolation Forest` model to detect statistical outliers that deviate from the learned baseline.
- **Risk Classification**: Aggregate scores to determine the threat level and forward results to **Port 5003** for UI display.

## 5. SVM.py / CreateTrainingData.py (Trainer)
### Objective
- **Training Data Generation**: `CreateTrainingData.py` captures traffic and labels it (`is_attack: 0 or 1`) based on specific malicious BSSIDs to build a supervised learning dataset.
- **Model Optimization**: `SVM.py` trains a **Support Vector Machine** model using the labeled data to identify the optimal hyperplane for classifying "Normal" vs "Evil Twin" traffic patterns.

## 6. ESP32_ap.ino
### Objective
- **Attack Simulation**: Configure an ESP32 microcontroller to act as a Rogue Access Point (Evil Twin).
- **Research Tool**: Used to simulate real-world attack scenarios for testing the system's detection capabilities.