# Files
## 1. ui.py
### Objective
- Provide interface for user to interact with programs.
- Alert users to detected anomalies and provide advice on how to handle them.
- Manage programs automatically so user doesn't have to.

## 2. PacketCapture.py
### Objective
- This module captures real-time TCP/UDP traffic using pyshark, simultaneously extracting Wi-Fi context (RSSI, BSSID) via OS commands (netsh / nmcli). 
- It resolves Windows asyncio compatibility issues and streams processed data packet-by-packet via UDP socket (Port 5001). 
- The script features CLI argument support for flexible configuration and serializes network metrics into JSON for immediate downstream analysis.
## 3. Preprocessor.py
### Objective
- Preprocess raw data from port 5001 and extract meaningful data. Then send data to port 5002.
- Keep track of SSIDs and their associated BSSIDs. If a SSID is mapped to a new BSSID, save it and alert port 5002.

## 4. AnomalyDetector.py
### Objective
- Receive preprocessed network data from port 5002 and perform real-time anomaly detection.
- Automatically learn baseline behavior of the surrounding Wi-Fi environment during an initial learning phase.
- Detect potential Evil Twin APs by applying a rule-based anomaly scoring model.
- Send detection results (NORMAL / SUSPICIOUS / HIGH RISK) to port 5003, where the UI module alerts the user.

- 1. 실행 초기에 정상 Wi-Fi 데이터를 수집해 기준선(baseline)을 학습.
- 2. Preprocessor가 보내주는 패킷의 RSSI·RTT·BSSID 변화를 점수화하여 이상 여부를 판단.
- 3. 결과(Normal / Suspicious / High)를 UI로 전송해 사용자에게 알림
## 5. ESP32_ap.ino
### Objective
- Make ESP32 act as AP.