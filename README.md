# AD8302 RF/IF Gain & Phase Detector Suite

A compact RF measurement suite featuring lightweight C++ starter code and three KiCad PCB hardware revisions (`Version_1.0`, `Version_2.0`, and `Version_3.0`) for the Analog Devices AD8302 broadband RF/IF gain and phase detector (LF to 2.7 GHz). Small in size, deliberate in design, and ready for seamless integration into vector network analyzers (VNAs), SWR meters, and RF test benches.

## Hardware Versions & How to Use Them

All KiCad project files are organized under `hardware/` across three distinct revisions tailored to different interfacing and filtering needs:

### `hardware/Version_1.0` — Analog Devices Reference Evaluation Design (Full Breakout)
- **Hardware Setup:** Follows the standard Analog Devices evaluation board topology with a 7-pin header (Conn_01x07) exposing all analog measurement, reference, and setpoint pins (MSET, PSET, VMAG, VPHS, VREF, VCC, GND) alongside dual coaxial RF inputs (INPA, INPB).
- **Use Case:** General-purpose RF evaluation supporting open-loop measurement, closed-loop controller mode, or level/phase comparator operation via external jumpering or DAC control on MSET/PSET.

### `hardware/Version_2.0` — Dedicated Gain & Phase Measurement Board (47 kHz Filtered Analog Output)
- **Hardware Setup:** Pre-configured in gain and phase measurement mode (MSET tied to VMAG, PSET tied to VPHS) with filter capacitors on pins 8 (PFLT) and 14 (MFLT) to limit output bandwidth to 47 kHz, routed to a compact 4-pin analog header (Conn_01x04).
- **Use Case:** Low-noise direct connection to a microcontroller's internal ADC (such as ESP32, STM32, or Arduino) for clean, alias-free magnitude and phase measurements without external feedback wiring.

### `hardware/Version_3.0` — SPI Digital Measurement Board with On-Board MCP3202 12-Bit ADC
- **Hardware Setup:** Combines the 47 kHz bandwidth-limited gain & phase measurement configuration with an on-board Microchip MCP3202 12-bit, 2-channel SPI ADC (CH0 and CH1 sampling VMAG and VPHS), exposed over a 6-pin SPI header (Conn_01x06).
- **Use Case:** High-precision, noise-immune digital readout over SPI (CS, CLK, DIN, DOUT, VCC, GND) — eliminating long analog jumper wires and avoiding the non-linearity of built-in microcontroller ADCs.

## Starter Code by Version

### 1. Version 1.0 Starter Code — Evaluation Board (Measurement & Controller Mode)

Use this sketch with Version 1.0 (Conn_01x07). Tie MSET to VMAG and PSET to VPHS for standard measurement, or drive MSET/PSET via DAC for closed-loop setpoint control:

```cpp
#include <Arduino.h>

const int VMAG_PIN = A0;
const int VPHS_PIN = A1;
const int VREF_PIN = A2; // 1.8V precision reference on 7-pin header

const float ADC_VREF = 3.3;
const float ADC_MAX = 4095.0; // Use 1023.0 for 10-bit ADCs

void setup() {
  Serial.begin(115200);
}

void loop() {
  float vMag = (analogRead(VMAG_PIN) / ADC_MAX) * ADC_VREF;
  float vPhs = (analogRead(VPHS_PIN) / ADC_MAX) * ADC_VREF;
  float vRef = (analogRead(VREF_PIN) / ADC_MAX) * ADC_VREF;

  float midpoint = vRef * 0.5;                // 0.9 V nominal
  float gainDb = (vMag - midpoint) / 0.030;   // ~30 mV/dB (-30 dB to +30 dB)
  float phaseDeg = (vRef - vPhs) / 0.010;     // ~10 mV/deg (0° to 180°)

  Serial.print("Gain (dB): ");
  Serial.print(gainDb, 2);
  Serial.print(" | Phase (deg): ");
  Serial.println(phaseDeg, 1);

  delay(100);
}
```

### 2. Version 2.0 Starter Code — 47 kHz Filtered Analog Measurement (Conn_01x04)

Use this sketch with Version 2.0, where MSET/PSET are already configured for measurement mode and output bandwidth is filtered to 47 kHz on the 4-pin header (VCC, GND, VMAG, VPHS):

```cpp
#include <Arduino.h>

const int VMAG_PIN = A0;
const int VPHS_PIN = A1;

const float ADC_VREF = 3.3;
const float ADC_MAX = 4095.0;
const float AD8302_VREF = 1.80; // Internal 1.8V reference

void setup() {
  Serial.begin(115200);
}

void loop() {
  float vMag = (analogRead(VMAG_PIN) / ADC_MAX) * ADC_VREF;
  float vPhs = (analogRead(VPHS_PIN) / ADC_MAX) * ADC_VREF;

  float gainDb = (vMag - (AD8302_VREF * 0.5)) / 0.030; // ~30 mV/dB
  float phaseDeg = (AD8302_VREF - vPhs) / 0.010;       // ~10 mV/deg

  Serial.print("Gain (dB): ");
  Serial.print(gainDb, 2);
  Serial.print(" | Phase (deg): ");
  Serial.println(phaseDeg, 1);

  delay(50);
}
```

### 3. Version 3.0 Starter Code — On-Board MCP3202 12-Bit SPI ADC (Conn_01x06)

Use this sketch with Version 3.0 to read CH0 and CH1 directly from the on-board MCP3202 over SPI (CS, SCK, MOSI, MISO, VDD, GND):

```cpp
#include <Arduino.h>
#include <SPI.h>

const int CS_PIN = 5;
const float MCP_VREF = 3.3;       // Match your board VDD/VREF (3.3V or 5.0V)
const float AD8302_VREF = 1.80;

uint16_t readMCP3202(uint8_t channel) {
  digitalWrite(CS_PIN, LOW);
  SPI.transfer(0x01);                                     // Start bit
  uint8_t highByte = SPI.transfer(0xA0 | (channel << 6)); // Single-ended + channel select
  uint8_t lowByte = SPI.transfer(0x00);
  digitalWrite(CS_PIN, HIGH);

  return ((highByte & 0x0F) << 8) | lowByte;
}

void setup() {
  Serial.begin(115200);
  pinMode(CS_PIN, OUTPUT);
  digitalWrite(CS_PIN, HIGH);
  SPI.begin();
  SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
}

void loop() {
  float vCh0 = (readMCP3202(0) / 4095.0) * MCP_VREF;
  float vCh1 = (readMCP3202(1) / 4095.0) * MCP_VREF;

  // Note: Swap vCh0 / vCh1 if VMAG is wired to CH1 and VPHS to CH0 on your layout
  float gainDb = (vCh0 - (AD8302_VREF * 0.5)) / 0.030;
  float phaseDeg = (AD8302_VREF - vCh1) / 0.010;

  Serial.print("SPI Gain (dB): ");
  Serial.print(gainDb, 2);
  Serial.print(" | SPI Phase (deg): ");
  Serial.println(phaseDeg, 1);

  delay(50);
}
```

## Hardware Design Files (KiCad)

Complete KiCad 10.0 schematics, PCB layouts, project files, and design rules are organized by revision inside `hardware/`:

| Directory | Contents | Description |
| :--- | :--- | :--- |
| `hardware/Version_1.0/` | `Version_1.0.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_dru` | Analog Devices reference evaluation board layout with Conn_01x07 |
| `hardware/Version_2.0/` | `Version_2.0.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_dru` | Measurement mode with 47 kHz bandwidth capacitors on pins 8 & 14 and Conn_01x04 |
| `hardware/Version_3.0/` | `Version_3.0.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_dru` | 47 kHz measurement mode + on-board MCP3202 12-bit SPI ADC with Conn_01x06 |

> **Note:** Custom KiCad footprints and symbols used across these revisions are maintained in the companion [KiCAD_Footprints_and_Symbols](https://github.com/EObianom/KiCAD_Footprints_and_Symbols) repository.

## License

Free to use, modify, and distribute in both open-source and commercial applications under the MIT License.
