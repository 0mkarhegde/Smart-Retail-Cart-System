Working Principle

1. Start: the system powers on and the LCD shows "SCAN ID CARD TO LOGIN".
2. User login: the customer scans an RFID card.
3. Scan product: the customer scans the RFID tag of a product.
4. Verify weight: the HX711 load cell measures the weight added, and the system checks it against the expected product weight.
5. Update cart and bill: the item is added and the running total is shown on the LCD.
6. More items: if the customer continues shopping, steps 3 to 5 repeat.
7. Checkout: the customer presses the Bill button and the itemized bill is sent to Telegram with a payment link.
8. Reset: the cart resets automatically for the next customer.

### Working Flow

    Start
      |
    User Login (RFID Card)
      |
    Scan Product (RFID Tag)
      |
    Verify Weight (Load Cell)
      |
    Update Cart and Bill (on LCD)
      |
    More Items? --Yes--> back to Scan Product
      |
      No
      |
    Send Bill to Telegram (with Payment Link)
      |
    Reset Cart
      |
    End
