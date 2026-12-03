Project Overview

Smart Shopping Cart is an IoT-based automated shopping and billing system for retail stores. It uses an ESP32 microcontroller, an RC522 RFID reader and an HX711 load cell to identify products, verify their weight and keep the bill updated in real time. When shopping is finished, the itemized bill with a payment link is sent to the customer through a Telegram bot, so there is no cashier queue.

### Problem Statement

Manual billing in retail stores causes long checkout queues, billing errors and shoplifting. The aim of this project is to design and develop a smart checkout module for shopping carts using embedded microcontroller and sensing hardware. It automatically identifies and categorizes items added to the cart, checks the weight on the cart and keeps the bill updated in real time, which helps reduce shoplifting and improves in-store performance.

### Objectives

- Create a live item identification system that identifies items and calculates their cost in real time using RFID scanning.
- Design an anti-theft verification system using a load cell (HX711).
- Create an interactive LCD user interface that presents itemized receipts.
- Establish wireless communication between the cart unit and the central database.

### Key Features

- RFID-based product identification
- Weight verification (load cell and HX711)
- Real-time billing and total cost
- Digital bill on Telegram
- Secure payment (UPI / QR link)
- Auto reset for the next customer

### Methodology

The proposed approach is a real-time sensing system for retail carts with self-checkout and an anti-theft mechanism. It is based on an ESP32 microcontroller, an RFID scanning module (RC522) and an HX711 load cell weight sensor, supported by a centralized web server as the backend. The system detects, classifies, verifies and bills retail products in real time, without friction or loss of security for shoppers.

### Advantages

- Faster checkout
- Accurate billing
- Less manpower
- Cost effective

### Conclusion

The Smart Shopping Cart automates product identification, weight verification and Telegram billing using IoT, providing a fast, accurate and user-friendly shopping experience.

### Future Scope

- Integrate cloud-based inventory
- Add AI-based product recommendations
- Develop a mobile application
- Enable multi-cart management
- Deploy in real retail environments
