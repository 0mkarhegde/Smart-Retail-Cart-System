Component List

| No. | Component | Quantity |
|---|---|---|
| 1 | ESP32 Dev Board | 1 |
| 2 | RFID Reader RC522 with tags / cards | 1 reader, tags as needed |
| 3 | Load Cell (5 kg) | 1 |
| 4 | HX711 Load Cell Amplifier | 1 |
| 5 | LCD 16 x 2 with I2C backpack | 1 |
| 6 | Push Buttons (Add / Remove) | As used |
| 7 | Power Bank / 5V Supply | 1 |
| 8 | Connecting wires and breadboard / PCB | As needed |

Update the quantities to match what you actually used.

---

## 6. Circuit Connections

### Power

| From | To |
|---|---|
| VIN | 5V Supply |
| GND | GND |

### LCD 16x2 (I2C)

| LCD Pin | ESP32 Pin |
|---|---|
| VCC | VIN |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

### RC522 RFID Reader (SPI)

| RC522 Pin | ESP32 Pin |
|---|---|
| 3.3V | 3V3 |
| SDA (SS) | GPIO15 |
| RST | GPIO2 |
| MOSI | GPIO23 |
| MISO | GPIO19 |
| SCK | GPIO18 |

The RC522 GND pin is not listed in the poster table. Connect it to ESP32 GND.

### HX711 Load Cell Amplifier

| HX711 Pin | ESP32 Pin |
|---|---|
| VCC | VIN |
| GND | GND |
| DT | GPIO33 |
| SCK | GPIO25 |

Load cell wires to HX711: E+ (Red), E- (Black), A- (White), A+ (Green).

### Push Buttons

| Button | Connection |
|---|---|
| Remove Button | One side to GPIO26, other side to GND |
| Bill Button | One side to GPIO4, other side to GND |

### GSM Module (SIM800L) - shown in the circuit diagram

| GSM Pin | ESP32 Pin |
|---|---|
| VCC | 4V |
| GND | GND |
| TXD | RX2 (GPIO16) |
| RXD | TX2 (GPIO17) |