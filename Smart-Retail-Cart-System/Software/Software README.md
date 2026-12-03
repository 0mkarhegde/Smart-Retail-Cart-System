 Software README

### Technologies Used

- Arduino IDE (programming)
- ESP32 (IoT controller)
- MFRC522 RFID (product scan)
- HX711 and load cell (weight measurement)
- Telegram Bot API (digital billing)

### Libraries

Install these from the Arduino IDE Library Manager. Confirm the list against your code.

- MFRC522
- HX711
- LiquidCrystal_I2C
- WiFi and HTTPClient (included with the ESP32 board package)

### Setup

1. Install the Arduino IDE.
2. Add ESP32 board support (Boards Manager, search for "esp32").
3. Install the libraries listed above.
4. Create a Telegram bot with BotFather and copy the bot token.
5. Get your Telegram chat ID.
6. In the code, set your WiFi name and password, the Telegram bot token and chat ID, and the payment (UPI / QR) link. Never upload real tokens or passwords to GitHub.
7. Calibrate the load cell with a known weight and set the calibration factor.
8. Register RFID tag IDs with product name, price and expected weight, and register the user login cards.
9. Select the ESP32 board and COM port, then upload the code.

### Usage

1. Power on the cart. The LCD shows "SCAN ID CARD TO LOGIN".
2. Scan your RFID card to log in.
3. Scan each product tag and place the product in the cart.
4. Use the Remove button to remove an item.
5. Press the Bill button to send the bill to Telegram.
6. The cart resets for the next customer.

### Project Structure

    SmartShoppingCart/
        src/               ESP32 Arduino source code
        docs/              Circuit diagram, poster and prototype photos
        README.md          Project documentation

Update this to match your actual folders.

### Limitations

- Bill delivery needs an internet connection for the Telegram Bot API.
- Weight check accuracy depends on load cell calibration (about 5 g tolerance in testing).
- Products with very similar weights are harder to tell apart by weight alone.
- Product prices and weights are stored in the code, so changing them needs a re-upload.

### Skills Demonstrated

IoT, Embedded Systems, ESP32, RFID, Sensor Interfacing, Load Cell Calibration, I2C and SPI, Telegram Bot API, API Integration, Arduino IDE, Hardware Prototyping, Git and GitHub

### Resume Bullet Points

- Developed an IoT-based smart shopping cart using ESP32, RC522 RFID and HX711 load cell for automatic product identification, weight verification and real-time billing.
- Interfaced sensors and an I2C LCD over SPI, I2C and GPIO, and calibrated the load cell to achieve weight verification within 5 g tolerance.
- Integrated the Telegram Bot API to deliver itemized digital bills with a payment link in 3 to 5 seconds.
- Tested the system for RFID accuracy, billing correctness and cart reset, with more than 99% identification accuracy.
