System Architecture

### Block View

    RFID Card (User Login)
            |
            v
    +-------------------------------+
    |  ESP32 Dev Board (Controller) |
    +-------------------------------+
      ^        ^        ^        ^
      |        |        |        |
    RC522    HX711    LCD 16x2  Push Buttons
    RFID     + Load   (I2C)     (Add / Remove / Bill)
    Reader   Cell
      |
      v
    Telegram Bot API (Digital Bill + Payment Link)

### Layers

| Layer | Component | Role |
|---|---|---|
| Sensing | RC522 RFID reader | Reads product and user RFID tags |
| Sensing | Load cell (5 kg) + HX711 | Measures weight added to the cart |
| Processing | ESP32 Dev Board | Runs the logic, compares weight, calculates the bill |
| User Interface | LCD 16x2 (I2C) and push buttons | Shows items, total and messages, accepts Remove and Bill input |
| Communication | Telegram Bot API | Delivers the digital bill and payment link |
| Power | Power bank / 5V supply | Powers the cart unit |

---
