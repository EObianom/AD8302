# AD8302 RF/IF Gain & Phase Detector — Reference Designs

Reference schematics and starter code for the Analog Devices AD8302 broadband RF/IF gain and phase detector (LF to 2.7 GHz), in three versions that streamline the design from a full evaluation breakout to a digital SPI readout. Shared for adapting into your own designs — VNAs, SWR meters, RF test benches, and similar measurement front ends.

> **Status:** Reference schematics for adaptation into your own design. PCB layout for Version 3.0 is in progress; these are not yet fabrication-ready boards.

## The three versions

All KiCad projects live under `hardware/`.

### `hardware/Version_1.0` — Full breakout (evaluation style)
- Follows the Analog Devices evaluation board topology.
- 7-pin header exposing MSET, PSET, VMAG, VPHS, VREF, VCC and GND, plus dual coaxial RF inputs (INPA, INPB).
- For general-purpose evaluation: open-loop measurement, or controller/comparator operation by driving MSET/PSET externally.

### `hardware/Version_2.0` — Filtered analog output
- Pre-configured in measurement mode (MSET tied to VMAG, PSET tied to VPHS).
- Filter capacitors on MFLT/PFLT limit output bandwidth to ~47 kHz.
- 4-pin analog header (VCC, GND, VMAG, VPHS) for direct connection to a microcontroller ADC (ESP32, STM32, Arduino).

### `hardware/Version_3.0` — SPI digital output with on-board ADC
- Version 2.0 measurement configuration plus an on-board Microchip MCP3202 12-bit, 2-channel SPI ADC sampling VMAG and VPHS.
- 6-pin SPI header (CS, CLK, DIN, DOUT, VCC, GND).
- Digital readout avoids long analog runs and the non-linearity of built-in microcontroller ADCs.

## How the measurements work

- **Gain:** VMAG is centred at 0.9 V for 0 dB, scaling at 30 mV/dB over roughly −30 dB to +30 dB.
- **Phase:** VPHS is centred at 0.9 V for 90°, scaling at 10 mV/degree over 0° to 180° (unsigned — the AD8302 does not report phase sign).
- **Inputs:** INPA/INPB are AC-coupled and terminated in 50 Ω (52.3 Ω in these schematics); keep input levels within the AD8302's −60 to 0 dBm range.

## Starter code

Arduino/C++ sketches for each version are included below. They convert VMAG/VPHS readings to gain (dB) and phase (degrees) using the scaling above.

### Version 1.0 — analog readout (7-pin header)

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

### Version 2.0 — filtered analog readout (4-pin header)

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

### Version 3.0 — MCP3202 SPI readout (6-pin header)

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

## Design files

| Directory | Contents |
| :--- | :--- |
| `hardware/Version_1.0/` | KiCad schematic — full breakout, 7-pin header |
| `hardware/Version_2.0/` | KiCad schematic — 47 kHz filtered analog output, 4-pin header |
| `hardware/Version_3.0/` | KiCad schematic — MCP3202 SPI ADC, 6-pin header; layout in progress |

Custom KiCad symbols and footprints used in these designs are maintained in the companion [KiCAD_Footprints_and_Symbols](https://github.com/EObianom/KiCAD_Footprints_and_Symbols) repository.

## License

MIT — free to use, modify and distribute, including commercially.
