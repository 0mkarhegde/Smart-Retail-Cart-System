# Smart Retail Cart System - RFID and Load Cell Based Automated Billing

## Overview

Smart Retail Cart System is an IoT and embedded systems project that automates shopping and billing inside a retail store. Each product carries an RFID tag that is read by an RC522 module and added to the cart automatically. An HX711 load cell amplifier with a load cell verifies the weight of every item placed in the cart to detect wrong or removed items. When shopping is finished, the final itemized bill is sent directly to the customer through a Telegram bot, so no cashier queue or separate software dashboard is needed.

## Problem Statement

Manual billing in retail stores causes long checkout queues, billing errors and loss from theft. This project reduces waiting time and human error by identifying products automatically with RFID, cross-checking them by weight and delivering the bill instantly to the customer's phone.

## Key Features

- Automatic product identification using RFID tags (RC522 module)
- Weight verification of every item using an HX711 load cell amplifier
- Real-time cart total calculation
- Detection of weight mismatch caused by wrong or removed items
- Direct digital bill delivery through the Telegram Bot API
- No cashier needed and no separate web or software dashboard
- Low-cost hardware built from easily available components

## Hardware Components

- Microcontroller: [Arduino / ESP32 / Raspberry Pi - fill in your board]
- RFID reader: RC522 (MFRC522) module with RFID tags or cards
- Weight sensor: HX711 load cell amplifier with load cell
- Display: [LCD / OLED / none - fill in if used]
- Power supply and connecting wires

## Software and Tools

- Programming language: [C++ (Arduino IDE) / Python / MicroPython - fill in]
- Communication: Telegram Bot API (HTTP requests)
- Libraries: [MFRC522, HX711 and any others you used - fill in]
- Tools: Git, GitHub

## How It Works

1. The customer places a product in the cart.
2. The RC522 module reads the RFID tag and identifies the product.
3. The HX711 load cell measures the weight added to the cart.
4. The system compares the measured weight with the expected weight of that product.
5. If the weight matches, the item is added to the cart and the running total is updated.
6. If the weight does not match, the system flags a possible wrong or missing item.
7. At checkout, the final itemized bill is sent directly to the customer through a Telegram bot.

## System Workflow

    RFID tag scanned (RC522)
            |
            v
    Product identified from price list
            |
            v
    Weight measured (HX711 load cell)
            |
            v
    Weight matches expected value?
        |                     |
       Yes                    No
        |                     |
        v                     v
    Item added to cart     Mismatch flagged
        |
        v
    Checkout: bill sent to Telegram

## Setup and Installation

1. Connect the RC522 module and the HX711 load cell amplifier to the microcontroller as per your circuit diagram.
2. Install the required libraries in your development environment.
3. Create a Telegram bot with BotFather and copy the bot token.
4. Get your Telegram chat ID.
5. Add the bot token and chat ID to the configuration section of the code. Never upload real tokens to GitHub.
6. Calibrate the load cell using a known weight.
7. Register the RFID tag IDs with product names, prices and expected weights.
8. Upload the code to the microcontroller and power on the system.

## Usage

1. Power on the cart system.
2. Scan or place a tagged product in the cart.
3. Check that the item and the total are updated.
4. Complete checkout to receive the itemized bill on Telegram.

## Project Structure

    SmartCart/
        src/               Microcontroller source code
        docs/              Circuit diagram and project photos
        README.md          Project documentation

Update this section to match your actual folders and files.

## Limitations

- The Telegram bill delivery runs on the local setup and needs an internet connection.
- Weight verification accuracy depends on load cell calibration and tolerance settings.
- Products with very similar weights may be harder to tell apart by weight alone.
- There is no admin dashboard, so product prices are set in the code.

## Future Improvements

- Web or mobile dashboard for inventory and sales reports
- Online payment integration at checkout
- Cloud database for products and bills
- Mobile app for the customer
- Item removal detection with automatic bill update
- Multiple carts connected to a central server

## Skills Demonstrated

IoT, Embedded Systems, RFID, Sensor Interfacing, Load Cell Calibration, Telegram Bot API, API Integration, Hardware Prototyping, Git and GitHub

## Resume Bullet Points

- Developed an IoT-based smart retail cart using RC522 RFID and HX711 load cell sensors with [microcontroller] for automatic product detection and billing.
- Implemented weight verification to detect wrong or removed items and reduce billing errors and theft.
- Integrated the Telegram Bot API to send itemized digital bills directly to customers without a separate software dashboard.
- Calibrated the load cell and interfaced sensors over [SPI / I2C / GPIO] to achieve reliable real-time measurements.

## Team

[Add team member names and roles here]

## License

[Add a license if you plan to publish this, for example MIT]
