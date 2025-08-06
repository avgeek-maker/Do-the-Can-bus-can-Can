# BMW E53 X5 Instrument Cluster CAN Simulation Project

## VIN/Cluster Details
- **VIN:** WBAFB32030LN85381
- **Cluster Part Number:** 62.11-6 923 053

---

## CAN Cluster Basics

- **BMW E53 X5 cluster supports lamp and gauge control via CAN bus.**
- **CAN messages override hardwired warning sensor inputs** (if present).

### **Cluster Lamp Control Table**
| Lamp                | CAN ID | Byte | Bit  | OFF Value | ON Value | Notes                    |
|---------------------|--------|------|------|-----------|----------|--------------------------|
| ABS                 | 0x1A6  | 1    | 6    | 0         | 1        | Usually byte 1, bit 6    |
| Traction (DSC/ASC)  | 0x1A6  | 1    | 7    | 0         | 1        | Usually byte 1, bit 7    |
| Brake (red/orange)  | 0x1A6  | varies| varies| 0       | 1        | Confirm for your cluster  |

### **Speedometer Simulation**
| Function      | CAN ID | Byte(s) | Scaling     | Example Value   | Notes                        |
|---------------|--------|---------|-------------|-----------------|------------------------------|
| Speedometer   | 0x1F0  | 1-2     | km/h x 10   | 03 E8 = 100 km/h| Must send ignition & RPM CAN  |
| Ignition      | 0x130  | varies  | status byte |                 | Key position 2/3             |
| Engine RPM    | 0x0AA  | 1-2     | rpm         | 05 DC = 1500 rpm| Nonzero value required        |

---

## Example Arduino Scripts

### 1. Speed Only (50 km/h)
```cpp
#include <SPI.h>
#include <mcp_can.h>
MCP_CAN CAN(10);
void setup() {
  Serial.begin(115200);
  while (CAN_OK != CAN.begin(CAN_500KBPS)) { delay(100); }
}
void loop() {
  byte speedFrame[8] = {0x01, 0xF4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00};
  CAN.sendMsgBuf(0x1F0, 0, 8, speedFrame);
  delay(20);
}
```

### 2. Full Simulation (Ignition ON, RPM, Speed)
```cpp
#include <SPI.h>
#include <mcp_can.h>
MCP_CAN CAN(10);
void setup() {
  Serial.begin(115200);
  while (CAN_OK != CAN.begin(CAN_500KBPS)) { delay(100); }
}
void loop() {
  byte ignFrame[8] = {0x01, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00};
  CAN.sendMsgBuf(0x130, 0, 8, ignFrame);
  byte rpmFrame[8] = {0x00, 0x05, 0xDC, 0x00, 0x00, 0x00, 0x00, 0x00};
  CAN.sendMsgBuf(0x0AA, 0, 8, rpmFrame);
  byte speedFrame[8] = {0x01, 0xF4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00};
  CAN.sendMsgBuf(0x1F0, 0, 8, speedFrame);
  delay(20);
}
```

### 3. ABS & Traction Lamps OFF
```cpp
#include <SPI.h>
#include <mcp_can.h>
MCP_CAN CAN(10);
void setup() {
  Serial.begin(115200);
  while (CAN_OK != CAN.begin(CAN_500KBPS)) { delay(100); }
}
void loop() {
  byte dscStatusFrame[8] = {0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00};
  CAN.sendMsgBuf(0x1A6, 0, 8, dscStatusFrame);
  delay(20);
}
```

---

## Key Principles

- **Wiring the cluster for lamps OFF (pull-down/pull-up) allows CAN messages to override and turn lamps ON as desired.**
- **For full simulation, ignition ON and engine RPM messages are needed for speedometer and some lamps.**
- **If session is restarted, paste this file or your scripts back in for Copilot context.**

---

## Next Steps

- Wire MCP2515 CAN shield to cluster CAN H/L.
- Use 120Ω termination resistor if bench testing.
- Flash Arduino with chosen script.
- Add more lamps/gauges by updating CAN frame values.

---

## Copilot Continuity Tips

- **Save this file in your repo for future reference.**
- **Paste any previous code, wiring, or notes into chat if starting a new session.**
- **Ask Copilot for further scripts, pinouts, or troubleshooting as needed.**

---

*Project last updated: 2025-08-06*