# Files
## 1. ui.py
### Objective
- Provide interface for user to interact with programs.
- Alert users to detected anomalies and provide advice on how to handle them.
- Manage programs automatically so user doesn't have to.

## 2. PacketCapture.py

## 3. Preprocessor.py
### Objective
- Preprocess raw data from port 5001 and extract meaningful data. Then send data to port 5002.
- Keep track of SSIDs and their associated BSSIDs. If a SSID is mapped to a new BSSID, save it and alert port 5002.

## 4. AnomalyDetector.py

## 5. ESP32_ap.ino
### Objective
- Make ESP32 act as AP.